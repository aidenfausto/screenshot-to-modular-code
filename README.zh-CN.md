# Screenshot to Modular Code

![Screenshot to Modular Code 宣传图](assets/screenshot-to-modular-code-banner.png)

一份用于把 UI 截图或设计稿转成代码的 Codex skill。它不会让 agent 直接生成一个巨大的整页组件，而是先提取结构化 UI 信息，再按模块逐步实现。

## 它解决什么问题

常见 screenshot-to-code 流程会直接从图片跳到整页代码，结果通常是：布局脆弱、像素硬编码、设计 token 重复、组件不可复用、后续维护困难。

这个 skill 强制更稳的顺序：先分析 UI，提取可见设计系统，再拆分模块，最后分批生成代码。

## 适合谁

适合使用 Codex、Claude Code、Cursor 或类似 coding agent，从截图、产品原型、设计参考图实现 UI 的开发者。

如果你希望 agent 做到这些事，这份 skill 会比较合适：

- 编码前先提取布局、配色、字体、间距和交互暗示
- 优先复用当前项目技术栈和设计系统
- 把页面拆成 header、sidebar、content、cards、table 等模块
- 避免生成一个巨大的单文件页面
- 图片低清、裁剪或遮挡时明确标注不确定项

## 它会约束什么

- 只有在无法判断时才询问目标技术栈
- 写代码前必须输出结构化 UI Spec
- 估算 HEX 色值、字体层级、间距规律和组件顺序
- 遇到不可读区域标记 `[unreadable]`，不静默乱猜
- 现有项目优先复用已有 tokens 和组件
- 按模块分批生成代码
- 未明确要求时，不生成测试、Storybook、依赖、路由或接口调用

## Skill 预览

```text
Core rule: do not generate the whole page in one shot unless the user explicitly asks or the page is trivial. First extract a UI spec, then implement by modules.
```

完整 skill 见：[SKILL.md](SKILL.md)

## 快速使用

安装到 Codex skills 目录后重启 Codex。

```bash
mkdir -p ~/.codex/skills/screenshot-to-modular-code
curl -L https://raw.githubusercontent.com/aidenfausto/screenshot-to-modular-code/main/SKILL.md \
  -o ~/.codex/skills/screenshot-to-modular-code/SKILL.md
```

然后上传 UI 截图或设计稿，让 agent 按这个 skill 实现。

示例：

```text
参考这张截图。先提取 UI Spec，再在当前 Vue 项目里按模块实现。
```

## License

MIT。见 [LICENSE.md](LICENSE.md)。
