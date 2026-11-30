# 第 6 章 pi-tui：终端中的组件、布局与差分渲染

> 本章对应 `packages/tui/`。这一包不依赖浏览器 DOM，也不使用 React；它把界面归约为“若干行带 ANSI 控制序列的字符串”，再由两种渲染器写入终端。

## 6.1 先建立正确的终端模型

终端不是像素画布，而是一个按“行 × 列”排列的字符网格。应用向 stdout 写入普通文本和不可见的**转义序列（escape sequence）**，终端解析这些字节来移动光标、改颜色或切换屏幕模式。初学者只需先记住四类常见序列的作用：

- **SGR（颜色与字体样式）**：例如 `\x1b[32m` 把后续文字变绿，`\x1b[0m` 重置样式。如果不重置，颜色会一路“污染”到后面的行。
- **OSC 8（终端超链接）**：用 `\x1b]8;;https://...\x07文字\x1b]8;;\x07` 把一段终端文字变成可点击链接；同样需要在行尾闭合，避免链接延续到下一行。
- **CSI 2026（同步输出，Synchronized Output）**：在帧开头写 `\x1b[?2026h`，写完所有行变更后再写 `\x1b[?2026l`。终端收到开始标记后会先在后台缓冲，收到结束标记才一次性把整帧刷新到屏幕，避免用户看到闪烁或“半帧撕裂”。
- **主屏（main screen）与备用屏（alternate screen）**：主屏保留终端原本的滚屏历史；备用屏是 `vim`、`less` 使用的全屏独立画布，退出后自动恢复主屏。

`pi-tui` 直接管理组件、焦点、布局与终端字节输出，从而能精确控制流式文本刷新、中文输入法硬件光标、浮层叠加以及不同终端的协议差异。

## 6.2 最小组件契约

组件的核心输出是 `render(width): string[]`：数组中的每个元素对应终端的一行。

```ts
interface Component {
  render(width: number): string[];
  handleInput?(data: string): void;
  handleMouse?(event: TuiMouseEvent): TuiMouseEventResult | undefined;
  wantsKeyRelease?: boolean;
  invalidate(): void;
}
```

几个约束比接口本身更重要：

1. 每行的**可见宽度**不能超过 `width`。ANSI 序列本身不占列宽，中文、组合字符和宽字符也不能简单用 `string.length` 计算，而应使用 `visibleWidth()`。
2. 样式不能假定跨行延续。TUI 会在每行末尾补 SGR 与 OSC 8 重置。
3. `handleInput` 接收的是终端输入序列，不是浏览器式 `KeyboardEvent`；`handleMouse` 接收的是归一化后的单元格坐标事件（`TuiMouseEvent`）。
4. `invalidate` 用来清理组件自身的渲染缓存；它不是“立即重绘”，重绘仍由 TUI 调度。

这是一种**即时模式输出**：组件在每帧被询问“当前应显示什么”，而不是维护 DOM 节点。

## 6.3 两种渲染器

`TUI` 是共享接口，具体实现有两种：

- `TuiMainScreen` 在主屏中渲染，保留终端滚屏历史。
- `TuiAltScreen` 使用固定高度的备用屏，由应用拥有滚动和视口。

二者共享组件、焦点、浮层和输入 API，但布局能力不同。备用屏可通过 `setLayoutRoot()` 使用固定视口布局；主屏仍由终端拥有滚屏历史。

coding-agent 上层通过一个 TUI 代理切换实现，因此“同一进程绝对不能切换渲染器”并不准确。正确边界是：业务代码应依赖 `TUI` 接口；只有需要视口布局时，才用 `isViewportTUI()` 检查能力。

```ts
if (isViewportTUI(tui)) {
  tui.setLayoutRoot(new VStack([
    {
      component: new ScrollView(transcript, {
        follow: "end",
        primary: true,
        overscroll: "chain",
      }),
      basis: 0,
      grow: 1,
      minSize: 1,
    },
    { component: editor, basis: "auto", shrink: 1 },
  ]));
}
```

`basis` 是初始主轴尺寸，`grow` 决定剩余空间如何分配，`shrink` 决定空间不足时如何收缩。这些名称来自 Flexbox，但这里只实现终端布局所需的子集。

## 6.4 一帧如何产生

一次渲染请求大致经过下面几层：

```mermaid
flowchart LR
  A["requestRender()"] --> B["组件 render(width)"]
  B --> C["布局与浮层合成"]
  C --> D["得到当前行数组"]
  D --> E["和上一帧比较"]
  E --> F["生成光标移动与行更新"]
  F --> G["CSI 2026 同步写入终端"]
```

`TuiMainScreen` 以终端当前光标为基础，尽量只更新变化区域；`TuiAltScreen` 针对固定高度视口更新行。二者在写入终端时都会把单帧内容包裹在同步输出序列中：

```text
\x1b[?2026h   <-- 告诉终端“开始缓冲，暂不刷新画面”
... 光标移动与变化行内容 ...
\x1b[?2026l   <-- 告诉终端“整帧写入完成，一次性呈现”
```

为了防止超大输出（例如一次性展开几万行工具日志）拼出超过 V8 单字符串上限的大字符串，`TuiMainScreen` 内部使用 **`BoundedTerminalWriter`** 按 1 MiB 分块流式写出，并在切分边界主动避开 UTF-16 代理对（surrogate pair）中间位置，避免把多字节字符劈成乱码。

这里的“差分”是最终终端行之间的差异，不是 React 风格的虚拟 DOM diff。布局几何会按请求帧重新计算，有状态组件仍可保留自己的内容缓存。

## 6.5 光标、输入法与焦点

很多终端 UI 只用反色背景画一个“假光标”，但系统的真实硬件光标还停留在屏幕最底端。输入英文时看不出问题，一旦切换到中文/日文输入法（IME），候选词弹窗就会跟着硬件光标飞到屏幕底部，而不是出现在你正在打字的位置。

`pi-tui` 的解法是让可聚焦组件在输出字符串中插入零宽的 `CURSOR_MARKER`：

```text
组件 render() 输出:   "> 你好" + CURSOR_MARKER + "世界"
TUI 扫描并剥离标记:   发现标记位于第 12 行第 6 列 -> 屏幕只画 "> 你好世界"
写入帧尾时移动光标:   把终端硬件光标定位到 (row=12, col=6) -> 中文输入法候选框紧贴此处弹出
```

组件实现示例：

```ts
class SearchInput implements Component, Focusable {
  focused = false;

  render(width: number): string[] {
    const marker = this.focused ? CURSOR_MARKER : "";
    return [`> ${beforeCursor}${marker}${atCursor}${afterCursor}`];
  }
}
```

内置 `Editor` 和 `Input` 已实现这套协议。容器若包裹输入组件，需要把自身收到的焦点状态传给子组件。

## 6.6 输入不是一个按键一个事件

stdin 提供原始字节流：一个 escape 序列可能被拆成多个 chunk，多次按键也可能合并在同一个 chunk。`StdinBuffer` 负责在这两种情况下恢复可处理的输入单元。

针对常见终端输入痛点，`pi-tui` 处理了以下协议：

- **Bracketed Paste（括号粘贴）**：终端在粘贴文本前后包裹起止标记（`\x1b[200~` 与 `\x1b[201~`）。没有它时，粘贴一段带换行的代码会被误判成连续按了很多次回车提交；启用后编辑器能识别整段粘贴并折叠成 `[paste #1 +N lines]`。
- **Kitty keyboard protocol**：传统终端无法区分 `Ctrl+I` 与 `Tab`，也无法感知 `Shift+Enter` 或松手事件（key release）。Kitty 协议把键码、修饰键和按下/重复/释放状态编码进清晰的 CSI-u 序列。
- **modifyOtherKeys 回退**：终端不支持 Kitty 协议时回退到 xterm 兼容方案，并处理 Apple Terminal 的原生修饰键差异。

默认键位集中在 `TUI_KEYBINDINGS`（`packages/tui/src/keybindings.ts`）和产品层扩展的 `KEYBINDINGS`（`packages/coding-agent/src/core/keybindings.ts`，通过 TypeScript declaration merging 扩展 `Keybindings` 接口）。新增快捷键应先注册到这些可配置表，避免在业务代码里硬编码 `matchesKey(data, "ctrl+x")`。

```mermaid
flowchart TD
  A["stdin 字节流"] --> B["StdinBuffer 分组"]
  B --> C["键盘协议与粘贴识别"]
  C --> D["全局输入监听器"]
  D --> E{"捕获型浮层存在？"}
  E -- "是" --> F["浮层 handleInput"]
  E -- "否" --> G["当前焦点组件 handleInput"]
```

## 6.7 浮层、布局引擎与扩展能力

### 浮层与布局引擎（`layout.ts`）

`showOverlay(component, options)` 把对话框、菜单或补全列表画在已有内容之上。选项可描述宽度、高度、锚点、偏移、边距、响应式可见性以及是否捕获输入。返回的 handle 可隐藏、恢复、聚焦或释放焦点。捕获型浮层还进入焦点回退链：关闭或释放顶层浮层后，TUI 会恢复到合适的可见浮层或原组件。

备用屏的固定视口布局由 `packages/tui/src/layout.ts` 与 `layout-node.ts` 驱动，采用类似 Flexbox 的单轴测量/分配模型，常用容器包括：

- `VStack`：纵向按 `basis` / `grow` / `shrink` / `minSize` 分配空间。
- `HStack`：横向分配空间。
- `ScrollView`：管理视口滚动、滚动条与自动跟随底部（`follow: "end"`）。
- `Container`、`Box`：组合子组件并提供边框与内边距。

### 鼠标事件系统（`MouseRegion` 与 `dispatchMouseEvent`）

在备用屏和交互组件中，`pi-tui` 把终端鼠标字节解码为统一的 `TuiMouseEvent`（包含 `press`、`release`、`move`、`drag`、`click`、`wheel`，以及相对于组件左上角的 `x`/`y` 和屏幕绝对坐标 `screenX`/`screenY`）。

- 容器组件使用 `dispatchMouseEvent()` 将事件转发给命中的子组件并保留坐标变换；
- `MouseRegion` 可用来把普通展示组件快速包裹成可点击/可滚轮响应区域；
- 返回 `{ capture: true }` 可在拖拽期间锁定后续 `drag`/`release` 事件，返回 `{ focus: true }` 可同时切换键盘焦点。

### 终端图片渲染（`terminal-image.ts`）

`packages/tui/src/terminal-image.ts` 自动探测终端能力，支持 **Kitty Graphics Protocol**（`encodeKitty`、按 image ID 管理与清理）与 **iTerm2 Inline Images**（`encodeITerm2`），并计算图片占用行数（`calculateImageRows`）；在不支持图形协议的终端上自动退化为 `imageFallback` 文本提示。

### 备用屏全文搜索（`alt-screen-search.ts`）

在备用屏模式下，`alt-screen-search.ts` 提供类似终端分页器的屏内搜索：它剥离 ANSI 转义序列构建带行列映射的搜索语料（`SearchCorpus`），定位匹配高亮区间（`AltScreenSearchSegment`），并与 `tui.altScreen.search` / `searchNext` / `searchPrevious` / `searchClose` 键位联动。

## 6.8 最小可运行程序

```ts
import {
  Editor,
  ProcessTerminal,
  Text,
  TuiMainScreen,
  matchesKey,
  type EditorTheme,
  type TUI,
} from "@earendil-works/pi-tui";

const terminal = new ProcessTerminal();
const tui: TUI = new TuiMainScreen(terminal);

const identity = (text: string) => text;
const editorTheme: EditorTheme = {
  borderColor: identity,
  selectList: {
    selectedPrefix: identity,
    selectedText: identity,
    description: identity,
    scrollInfo: identity,
    noMatch: identity,
  },
};

tui.addChild(new Text("Type a message:"));
const editor = new Editor(tui, editorTheme);
editor.onSubmit = (text) => tui.addChild(new Text(`> ${text}`));
tui.addChild(editor);
tui.setFocus(editor);

tui.addInputListener((data) => {
  if (matchesKey(data, "ctrl+c")) {
    tui.stop();
    return { consume: true };
  }
  return undefined;
});

tui.start();
```

`editorTheme` 由调用方显式构造并传入，用于定制边框和补全下拉列表的着色函数。

## 6.9 阅读源码的顺序

1. `packages/tui/src/tui.ts`：公共契约、鼠标分发和基础调度。
2. `tui-main-screen.ts`、`tui-alt-screen.ts`：两种渲染器与 `BoundedTerminalWriter`。
3. `layout.ts`、`layout-node.ts`、`alt-screen-search.ts`：视口布局与备用屏搜索。
4. `stdin-buffer.ts`、`keys.ts`、`keybindings.ts`：输入协议与 `TUI_KEYBINDINGS`。
5. `terminal-image.ts`、`components/editor.ts`：图片协议与复杂交互组件。

本章最重要的边界是：组件只产出受宽度约束的行；渲染器负责把这些行可靠地映射到终端。

## 6.10 本章小结与阅读打卡

**本章要点**
- `pi-tui` 采用即时模式行渲染：组件通过 `render(width): string[]` 输出受可见宽度约束的文本行，由渲染器做行级差分并以 CSI 2026 同步写出。
- `TuiMainScreen`（保留滚屏历史）与 `TuiAltScreen`（固定视口布局）共享组件、焦点、浮层和鼠标契约，大帧写出由 `BoundedTerminalWriter` 分块保护。
- 零宽 `CURSOR_MARKER` 保证中文输入法候选框跟随光标，`StdinBuffer` 负责重组字节流并兼容 Bracketed Paste 与 Kitty 键盘协议。

**源码阅读打卡**
- `packages/tui/src/tui.ts`：查看 `Component`、`Focusable`、`TUI` 公共契约以及输入/鼠标分发主干。
- `packages/tui/src/tui-main-screen.ts`：跟踪行级差分计算、`CURSOR_MARKER` 定位与 CSI 2026 同步刷新的具体实现。

**下一章预告**：下一章《第 7 章 pi-coding-agent：产品层如何完成装配》将把前面三层基础设施串起来，拆解 `pi` CLI 启动时如何组织 Runtime、Session、Services 与扩展宿主。
