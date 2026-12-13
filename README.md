# LegadoHOS

一个基于 HarmonyOS 的 AI 阅读器。

## 开发环境

首次克隆后必须先补齐项目级构建配置，否则 DevEco Studio 会把工程目录当成普通文件夹，提示「不是 HarmonyOS 项目」：

```bash
cp build-profile.example.json5 build-profile.json5
```

`build-profile.json5` 被 `.gitignore` 排除（它携带机器本地签名材料），不会随仓库分发。复制完成后再用 DevEco Studio 打开工程，并在 **Project Structure → Signing Configs** 勾选 **Automatically generate signature** 生成本机签名。

跨平台环境变量、构建命令等细节见[跨平台开发说明](doc/cross-platform-development.md)。

## 使用方法

请参见[用户手册](doc/manual.md)。
