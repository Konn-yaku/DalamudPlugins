# Konn-yaku Dalamud 插件库

这是 **Konn-yaku** 维护的 Dalamud 自定义插件仓库索引，只发布个人修改的构建，不是原作者或上游的官方仓库。

## 在 Dalamud 中使用

在游戏内打开 `/xlsettings` →「实验性」→「自定义插件仓库」，添加并启用以下地址：

```text
https://raw.githubusercontent.com/Konn-yaku/DalamudPlugins/main/pluginmaster.json
```

保存后输入 `/xlplugins` 打开或刷新插件安装器，搜索 **POV+ Enhanced** 或 **XIV Combo Expanded** 即可安装。

索引文件为 [pluginmaster.json](pluginmaster.json)。它只保存插件元数据和下载地址；实际安装包存放在各插件的 GitHub Release 中。

## 收录的插件

| 插件 | 内部名称 | 当前版本 | 本库提供的内容 | 源码 |
| --- | --- | --- | --- | --- |
| POV+ Enhanced | `PovPlus` | `1.8.9.2` | 登录后自动进入越肩（每次登录只判定一次）；战斗镜头映射到原生 `1.50～20.00 m` 并支持战斗滚轮缩放；越肩左键自由观察松开后保持当前朝向 | [Konn-yaku/POVPlus](https://github.com/Konn-yaku/POVPlus/tree/feature/initial-setup) |
| XIV Combo Expanded | `XIVComboExpanded` | `2.0.6.3` | 所有自用分支的整合版：五职业低等级技能回退，以及黑魔法师 6 层星极火／灵极冰时 AoE 连招使用 Flare Star | [Konn-yaku/XIVComboExpanded](https://github.com/Konn-yaku/XIVComboExpanded/tree/integration/local) |

## 安装注意事项

- 两个插件沿用上游的 `InternalName`。请不要同时启用上游同名插件和本库版本，也不要同时保留旧的自定义仓库入口或 Dev 版，否则可能重复加载或来源冲突。
- 本库的版本号沿用上游版本号，但安装包是本仓库的个人修改构建。后续如重新发布，请以本索引中的 `AssemblyVersion`、`DownloadLinkUpdate` 和各 Release 附件为准。
- POV+ Enhanced 的原始作者与增强分支署名、AGPL-3.0-or-later 许可见 [上游仓库](https://github.com/pascalial98-hue/POVPlus) 和源码中的 `LICENSE.md`、`NOTICE.md`。
- XIV Combo Expanded 基于 [MKhayle/XIVComboExpanded](https://github.com/MKhayle/XIVComboExpanded) 的公开 fork，沿用 GPL-3.0 许可与原作者署名。

## 当前下载地址

- POV+ Enhanced：[PovPlus-Enhanced-1.8.9.2-konn.3.zip](https://github.com/Konn-yaku/POVPlus/releases/download/v1.8.9.2-konn.3/PovPlus-Enhanced-1.8.9.2-konn.3.zip)
- XIV Combo Expanded：[XIVComboExpanded-2.0.6.3.zip](https://github.com/Konn-yaku/XIVComboExpanded/releases/download/v2.0.6.3-konn/XIVComboExpanded-2.0.6.3.zip)
