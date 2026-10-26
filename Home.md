# 78Sunyan X 91Andy6 · 项目百科

> Sunyan's adventure, to find his favorite Andy.
>
> 孙琰的冒险，从寻找 Andy 开始。

这是一个从体素实验逐步演变而来的个人开放世界 Demo。世界、城镇、怪物、宝箱和 NPC 主要由 C# 在运行时生成，视觉方向参考明亮、柔和的卡通冒险游戏。

这里记录如何打开项目、怎样探索世界，以及正在开发和仍需验证的内容。它是一份持续更新的开发手册，并非正式发售游戏的完成度承诺。

## 从这里开始

| 你想了解什么 | 去哪里 |
| --- | --- |
| 下载哪个版本，如何启动 | [运行指南](Getting-Started) |
| 按键和新手教程 | [操作与教程](Controls-and-Tutorial) |
| 地区、战斗、探索和 NPC | [世界与玩法](World-and-Gameplay) |
| 代码入口、目录和编辑器工具 | [开发指南](Development-Guide) |
| 已完成什么、有什么问题 | [进度与已知问题](Progress-and-Known-Issues) |
| 素材来源和本地测试角色 | [资源与许可](Assets-and-Licenses) |

## 先选对版本

- **主分支 `main`**：目前仍是团结引擎基线，运行方式以该分支 README 为准。
- **Unity 开发分支 `codex/unity-progress-2026-10-25`**：Unity 2022.3.62f3c1、URP 14.0.12；包含新登录、新手教程、场景美术和界面迭代。
- **[PR #1](https://github.com/Zeek114514/78Sunyan-X-91Andy6/pull/1)**：Unity 副本的同步请求，尚未合并。本百科的新流程说明主要对应 Unity 开发分支。

## 开发重点

先跑稳「开场 → 教程 → 原世界」全流程，再回归地图、桥梁、宝箱和角色表现。当前仍有登录启动超时及本地角色验证基准问题，详见 [已知问题](Progress-and-Known-Issues)。

[项目源码](https://github.com/Zeek114514/78Sunyan-X-91Andy6) · [Unity 开发分支](https://github.com/Zeek114514/78Sunyan-X-91Andy6/tree/codex/unity-progress-2026-10-25) · [反馈问题](https://github.com/Zeek114514/78Sunyan-X-91Andy6/issues)

最后核对：2026-10-26。之后若分支或验证状态改变，请以仓库最新提交和报告为准。
