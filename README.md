# WeChat Dark for Orca

[English](#english) · [简体中文](#简体中文)

An unofficial dark app theme and terminal theme bundle for [Orca](https://github.com/stablyai/orca), inspired by WeChat's dark mode.

| | |
| --- | --- |
| Version | 1.0.0 |
| Requires | Orca 1.4.318 or later |
| Contributes | App theme `WeChat Dark`, terminal theme `WeChat Dark Terminal` |
| License | MIT |

---

## English

### What you get

- **One dark baseline everywhere.** The app theme and the terminal theme share the same `#1e1e1e` canvas, so the chat pane, the editor and the terminal read as one surface instead of three.
- **WeChat-green accents.** The primary accent is `#3eb575` and your own chat messages sit in a WeChat-green bubble (`#1e5a3a`).
- **Readable inside the bubble.** Tables, fenced code, inline code and text selection were tuned for the green bubble rather than for a plain grey one.
- **Content only.** The plugin ships theme files and nothing else: no code runs, and it installs without an approval prompt.

### Screenshots

![Orca in the WeChat Dark theme: a green user bubble with a table and a code block beside a matching dark terminal pane](assets/cover.png)

![A green user bubble holding a Markdown table and a fenced code block, each on its own opaque dark surface with a distinct table header](assets/bubble-table-code.png)

![An agent reply where the selection highlight runs continuously across three inline code spans on two lines](assets/inline-code-selection.png)

![Text selected inside the green user bubble, shown with a high-contrast selection colour and white text](assets/bubble-selection.png)

### Upstream native chat enhancements (Orca ≥ 1.4.318)

Two fixes landed in Orca 1.4.318 after being reported and prototyped from this theme. WeChat Dark 1.0 requires that version so the bubble always renders the fixed behaviour.

| What changed | Upstream | Origin |
| --- | --- | --- |
| Markdown tables and fenced code blocks inside your own messages get their own opaque dark surface instead of showing the bubble tint, and the table header is a separate layer | [stablyai/orca#76274](https://github.com/stablyai/orca/pull/76274) | [stablyai/orca#70963](https://github.com/stablyai/orca/pull/70963) · issue [stablyai/orca#70962](https://github.com/stablyai/orca/issues/70962) |
| Dragging a selection across inline code no longer leaves gaps: the highlight runs continuously through the code spans, on wrapped lines too | [stablyai/orca#76275](https://github.com/stablyai/orca/pull/76275) | [stablyai/orca#71059](https://github.com/stablyai/orca/pull/71059) · issue [stablyai/orca#71054](https://github.com/stablyai/orca/issues/71054) |

WeChat Dark 1.0 adds the matching colours for those fixes:

| Token | Value | Used for |
| --- | --- | --- |
| `--chat-inline-code` | `#34413a` | Table header inside the bubble, inline code surface |
| `--chat-inline-code-border` | `#3b4a42` | Softer inline code ring, now that the text sits flush against it |
| `--chat-selection` | `#2f6f50` | Text selection inside the green bubble, with `#ffffff` foreground |

### Install

1. In Orca, open **Settings → Plugins**.
2. Add the community catalog once: **Add marketplace**, URL `https://github.com/stablyai/orca-community-plugins.git`, ref `main`.
3. Search for **WeChat Dark** and choose **Install**.
4. Pick **WeChat Dark** as the app theme and **WeChat Dark Terminal** as the terminal theme.

Orca 1.4.318 or later is required. On older versions the plugin is listed but will not install.

### Notes

- This is an unofficial theme. It is inspired by WeChat's dark mode and is not affiliated with, endorsed by, or sponsored by Tencent or WeChat.
- The screenshots are high-fidelity renders of Orca 1.4.318 with this theme's real colour values and demo content only; they contain no personal data.
- The theme is dark only; there is no light variant.

### License

MIT. See [LICENSE](LICENSE).

---

## 简体中文

### 你会得到什么

- **全局统一的深色基调。** 界面主题与终端主题共用同一块 `#1e1e1e` 画布，聊天面板、编辑器与终端看起来是一个整体，而不是三种深浅。
- **微信绿点缀。** 主色为 `#3eb575`，自己发出的消息落在微信绿气泡（`#1e5a3a`）里。
- **气泡内依然清晰。** 表格、围栏代码块、行内代码与文字选区都针对绿色气泡单独调过，而不是只按灰色气泡调。
- **纯内容插件。** 只包含主题文件，不运行任何代码，安装时无需授权确认。

### 截图

![Orca 应用 WeChat Dark 主题：绿色用户气泡里的表格与代码块，右侧是同一深色基调的终端面板](assets/cover.png)

![绿色用户气泡内的 Markdown 表格与围栏代码块：各自拥有不透明深色底，表头分层清晰](assets/bubble-table-code.png)

![助手回复中，选区高亮连续跨过三个行内代码并延伸到第二行](assets/inline-code-selection.png)

![在绿色用户气泡内选中文字：高对比选区底色配白字](assets/bubble-selection.png)

### 上游原生聊天体验改进（Orca ≥ 1.4.318）

以下两处修复由本主题的问题反馈与原型推动，已在 Orca 1.4.318 合并。WeChat Dark 1.0 要求该版本及以上，以保证气泡始终按修复后的方式渲染。

| 改进内容 | 上游 PR | 来源 |
| --- | --- | --- |
| 自己消息里的 Markdown 表格与围栏代码块拥有独立的不透明深色底，不再被气泡染色；表头单独分层 | [stablyai/orca#76274](https://github.com/stablyai/orca/pull/76274) | [stablyai/orca#70963](https://github.com/stablyai/orca/pull/70963) · issue [stablyai/orca#70962](https://github.com/stablyai/orca/issues/70962) |
| 拖选文字经过行内代码时不再出现断口，高亮连续跨过代码片段，换行处同样连续 | [stablyai/orca#76275](https://github.com/stablyai/orca/pull/76275) | [stablyai/orca#71059](https://github.com/stablyai/orca/pull/71059) · issue [stablyai/orca#71054](https://github.com/stablyai/orca/issues/71054) |

WeChat Dark 1.0 为这两处修复配上了对应色值：

| 变量 | 取值 | 用途 |
| --- | --- | --- |
| `--chat-inline-code` | `#34413a` | 气泡内表头、行内代码底色 |
| `--chat-inline-code-border` | `#3b4a42` | 更柔和的行内代码内描边（文字已紧贴描边） |
| `--chat-selection` | `#2f6f50` | 绿色气泡内的文字选区，前景为 `#ffffff` |

### 安装

1. 在 Orca 中打开 **Settings → Plugins**。
2. 首次使用先添加社区目录：**Add marketplace**，URL `https://github.com/stablyai/orca-community-plugins.git`，ref `main`。
3. 搜索 **WeChat Dark** 并点击 **Install**。
4. 将界面主题设为 **WeChat Dark**，终端主题设为 **WeChat Dark Terminal**。

需要 Orca 1.4.318 及以上版本；更早的版本会列出该插件但无法安装。

### 说明

- 本主题为非官方作品，灵感来自微信深色模式，与腾讯、微信无隶属、认可或赞助关系。
- 截图为 Orca 1.4.318 搭配本主题真实色值的高保真渲染，仅包含演示内容，不含任何个人数据。
- 主题只有深色版本，没有浅色变体。

### 许可

MIT，见 [LICENSE](LICENSE)。
