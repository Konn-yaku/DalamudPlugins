# Konn-yaku Dalamud 插件库

这是 **Konn-yaku** 维护的 Dalamud 自定义插件仓库索引，只发布个人维护、修改或重新实现的构建，不是原作者或上游的官方仓库。

## 在 Dalamud 中使用

在游戏内打开 `/xlsettings` →「实验性」→「自定义插件仓库」，添加并启用以下地址：

```text
https://raw.githubusercontent.com/Konn-yaku/DalamudPlugins/main/pluginmaster.json
```

保存后输入 `/xlplugins` 打开或刷新插件安装器，搜索 **POV+ Enhanced**、**XIV Combo Expanded** 或 **I-Ching-GL Fix** 即可安装。

如果 `raw.githubusercontent.com` 临时不可用（例如 GitHub 返回 503），可以在自定义插件仓库中改用内容相同的 jsDelivr 镜像地址：

```text
https://cdn.jsdelivr.net/gh/Konn-yaku/DalamudPlugins@main/pluginmaster.json
```

索引文件为 [pluginmaster.json](pluginmaster.json)。它只保存插件元数据和下载地址；实际安装包存放在各插件的 GitHub Release 中。

## 收录的插件

| 插件 | 内部名称 | 当前版本 | 本库提供的内容 | 源码 |
| --- | --- | --- | --- | --- |
| POV+ Enhanced | `PovPlus` | `1.8.9.2` | 登录后自动进入越肩（每次登录只判定一次）；战斗镜头映射到原生 `1.50～20.00 m` 并支持战斗滚轮缩放；越肩左键自由观察松开后保持当前朝向 | [Konn-yaku/POVPlus](https://github.com/Konn-yaku/POVPlus/tree/feature/initial-setup) |
| XIV Combo Expanded | `XIVComboExpanded` | `2.0.6.3` | 所有自用分支的整合版：五职业低等级技能回退，以及黑魔法师 6 层星极火／灵极冰时 AoE 连招使用 Flare Star | [Konn-yaku/XIVComboExpanded](https://github.com/Konn-yaku/XIVComboExpanded/tree/integration/local) |
| I-Ching-GL Fix | `I-Ching-GL-Fix` | `0.1.3.1` | 独立最小重写，**只包含**技能距离与移动读条：技能距离配置 `0–3` 按值生效、超过 3 封顶为 `+3`；移动读条在可调窗口内暂停位置包，并在可调安全值（默认 `0.4` 秒）到达时提前恢复原生发包；设置跨重启保存 | [Konn-yaku/I-Ching-GL](https://github.com/Konn-yaku/I-Ching-GL) |

## 安装注意事项

- POV+ Enhanced 与 XIV Combo Expanded 沿用上游的 `InternalName`。请不要同时启用上游同名插件和本库版本，也不要同时保留旧的自定义仓库入口或 Dev 版，否则可能重复加载或来源冲突。
- **I-Ching-GL Fix 是独立重新实现的最小插件，不是原 I-Ching-GL 的完整版本。** 它只包含技能距离和移动读条，不包含原插件的其他功能（其他战斗/移动辅助、钓鱼动画、雷达透视、包体管理等）。它的 `InternalName` 为 `I-Ching-GL-Fix`，但**不能与原 I-Ching-GL 同时启用**，否则可能重复安装同一个原生 Hook。使用前请在 Dalamud 中禁用原 I-Ching-GL；不要用本库安装包覆盖已安装的原版 DLL。
- POV+ Enhanced 与 XIV Combo Expanded 的版本号沿用上游版本号，但安装包是本仓库的个人修改构建。I-Ching-GL Fix 则是本库独立重新实现的版本（当前 `0.1.3.1`），不是原插件的版本号。后续如重新发布，请以本索引中的 `AssemblyVersion`、`DownloadLinkUpdate` 和各 Release 附件为准。
- POV+ Enhanced 的原始作者与增强分支署名、AGPL-3.0-or-later 许可见 [上游仓库](https://github.com/pascalial98-hue/POVPlus) 和源码中的 `LICENSE.md`、`NOTICE.md`。
- XIV Combo Expanded 基于 [MKhayle/XIVComboExpanded](https://github.com/MKhayle/XIVComboExpanded) 的公开 fork，沿用 GPL-3.0 许可与原作者署名。
- I-Ching-GL Fix 的源码、构建脚本和编译产物是独立编写的实现，按 [Konn-yaku/I-Ching-GL](https://github.com/Konn-yaku/I-Ching-GL) 根目录的 MIT 许可提供。该仓库中的原插件反编译摘录、第三方参考材料和安装包不包含在 I-Ching-GL Fix 中。

## 当前下载地址

- POV+ Enhanced：[PovPlus-Enhanced-1.8.9.2-konn.3.zip](https://github.com/Konn-yaku/POVPlus/releases/download/v1.8.9.2-konn.3/PovPlus-Enhanced-1.8.9.2-konn.3.zip)
- XIV Combo Expanded：[XIVComboExpanded-2.0.6.3.zip](https://github.com/Konn-yaku/XIVComboExpanded/releases/download/v2.0.6.3-konn/XIVComboExpanded-2.0.6.3.zip)
- I-Ching-GL Fix：[I-Ching-GL-Fix-0.1.3.1.zip](https://github.com/Konn-yaku/I-Ching-GL/releases/download/v0.1.3.1/I-Ching-GL-Fix-0.1.3.1.zip)
