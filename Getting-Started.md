# 运行指南

## 选择工程

| 版本 | 编辑器 | 渲染管线 | 场景 |
| --- | --- | --- | --- |
| 主分支团结基线 | Tuanjie 1.10.0 / 2022.3.62t12 | URP 14.0.3 | `Assets/Scenes/SampleScene.scene` |
| Unity 开发分支 | Unity 2022.3.62f3c1 | URP 14.0.12 | `Assets/Scenes/SampleScene.unity` |

请使用对应分支要求的编辑器。不要直接用另一个引擎覆盖原工程，也不要为了打开工程随意升级包版本。

## 打开 Unity 开发版

```bash
git clone --branch codex/unity-progress-2026-10-25 https://github.com/Zeek114514/78Sunyan-X-91Andy6.git
```

1. 在 Unity Hub 中添加克隆后的工程根目录，使用 Unity 2022.3.62f3c1 打开。
2. 等待资源导入和 Package Manager 恢复依赖，先处理 Console 中的编译错误。
3. 打开 `Assets/Scenes/SampleScene.unity`，点击 Play。
4. 观看开场，按界面提示进入教程；完成训练后，在出口按 E 进入原开放世界。

场景在编辑模式看起来很空是正常现象。不要为了找回世界而手动复制一套地形；`VoxelBootstrap` 会在运行时创建流程和世界内容。

## 首次启动与当前限制

登录依次包含公司 Logo、游戏 Logo、内容提示、云海柱廊和开门转场。窗口失焦、资源预热或没有实际画面重绘时，过场会等待，避免加载卡顿直接跳过动画。

当前仍有完整登录验证在启动阶段超时的记录。若无法进入游戏，记录停留阶段和 Console 错误并提交反馈；暂时不要把它认定为已修复的稳定版本。

## 资源与存档

- `Library`、`Temp`、构建输出和本机配置不随仓库分发，首次导入需要重新生成。
- 本地测试角色的受限模型未上传。缺少模型时不显示该测试角色，不需要为了启动项目下载她。
- PlayerPrefs 位于工程源码目录之外。克隆项目不等于迁移旧存档，也不要为了排错随意清空进度。
- 依赖版本以 `Packages/manifest.json` 和锁文件为准。

返回 [首页](Home) · 下一页 [操作与教程](Controls-and-Tutorial)
