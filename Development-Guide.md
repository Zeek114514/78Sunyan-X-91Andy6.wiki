# 开发指南

## 入口与运行时流程

```text
SampleScene.unity
  └─ VoxelBootstrap
      └─ TitleScreen / LoginSanctuary
          └─ VoxelTutorial
              └─ OpenWorld + 玩家 + 世界系统
```

世界主要在运行时生成。编辑模式的场景层级不是完整世界清单；退出 Play 后生成对象消失通常属于正常现象。

## 代码地图

| 入口/目录 | 用途 |
| --- | --- |
| `Assets/Scripts/VoxelBootstrap.cs` | 启动和世界系统装配 |
| `TitleScreen.cs`、`LoginSanctuary.cs`、`LoginSequenceSettings.cs` | 开场、登录场景与参数 |
| `VoxelTutorial.cs` | 教程地图、步骤和出口 |
| `OpenWorld.cs` | 开放世界地形与基础环境 |
| `VoxelPlayer.cs`、`VoxelCombat.cs`、`VoxelStats.cs` | 控制、战斗与数值 |
| `VoxelHud.cs`、`VoxelPanels.cs`、`WorldMap.cs` | HUD、面板输入阻断和地图 |
| `VoxelCharacterData.cs`、`VoxelCharacterSheet.cs`、`VoxelCharacterScreen.cs` | 角色资料、状态与界面 |
| `MondstadtTown.cs`、`LiyueHarborCity.cs` 等 | 地区生成与建筑 |
| `LocalRemielle.cs`、`RemielleMotion.cs` | 可选本地角色展示和动作试验 |
| `Assets/Resources/Shaders` | 地形、建筑、水面与登录着色器 |
| `Assets/Editor` | 导入器、自检及编辑器工具 |

[浏览 Unity 分支代码](https://github.com/Zeek114514/78Sunyan-X-91Andy6/tree/codex/unity-progress-2026-10-25/Assets/Scripts)

## 工程约定

- 固定编辑器与 URP 版本，先看 `ProjectVersion.txt` 和包清单。
- 保留资源 `.meta` 与 GUID；重命名或移动资源时一起处理。
- 不以清空原工程、删除存档或升级引擎作为常规修复手段。
- 小步修改，先核对差异；分别报告编译、导入、Play 和构建结果。
- 不提交 `Library`、用户设置、登录信息、聊天记录、受限下载模型或构建产物。

## Unity 内的助手面板

菜单 **VoxelDemo → Codex 聊天** 可打开编辑器面板。它通过本机 Codex App Server 连接，不需要把登录密钥写入工程。

面板会话与桌面聊天相互独立；记录存于被忽略的 `Library` 目录。任务期间可能暂缓脚本重载，结束后需要检查 Console，再重新进入 Play 验证最新结果。

连接与图片自检会实际使用服务额度，不是离线检测。完整说明见 [仓库内的面板文档](https://github.com/Zeek114514/78Sunyan-X-91Andy6/tree/codex/unity-progress-2026-10-25/Docs)。

## 验证原则

编译通过不能证明模型正确、转场跑通或桥梁可走；着色器导入无错误不能证明整图性能达标。当前验证边界见 [进度页](Progress-and-Known-Issues)。
