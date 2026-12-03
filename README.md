# SharpDungeon

[![CI](https://github.com/XBearH/SharpDungeon/actions/workflows/ci.yml/badge.svg)](https://github.com/XBearH/SharpDungeon/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

一个用 **纯 C# / .NET** 编写的终端 Roguelike 地牢游戏，项目目标是在脱离游戏引擎的环境下系统学习 C# 语言与 .NET 工程实践。

> A terminal Roguelike dungeon crawler written in pure C# / .NET, built as a hands-on journey through the C# language and modern .NET.

## 为什么要做这个项目

- 从 Unity 转向**语言本身**：OOP、接口、泛型、LINQ、事件、record、可空类型、异常、async。
- 每一步都有**可见的成果**，持续可玩的增量开发。
- 覆盖完整工程链路：`dotnet` CLI、xUnit 测试、GitHub Actions CI、Release。

## 功能路线

- [ ] 控制台地图渲染与玩家移动
- [ ] 实体系统（Player / Monster）、碰撞
- [ ] 随机房间生成与回合制战斗
- [ ] 物品、背包与拾取事件
- [ ] 简单追踪 AI 与视野
- [ ] JSON 存读档
- [ ] 单元测试与持续集成
- [ ] `v1.0` 发布

## 环境要求

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- VS Code + `C# Dev Kit` 扩展（可选，也可纯 CLI）

## 构建与运行

```bash
dotnet restore
dotnet build
dotnet run --project src/SharpDungeon
dotnet test
```

## 项目结构

```
SharpDungeon/
├─ src/SharpDungeon/          # 主程序
├─ tests/SharpDungeon.Tests/  # xUnit 测试
└─ .github/workflows/ci.yml   # CI
```

## 开发进度

见 [Projects](https://github.com/XBearH/SharpDungeon/projects) 看板与 Issues。

## License

[MIT](./LICENSE)
