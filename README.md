# 真理 Istina · 死亡细胞 V16.1

![真理 Istina 在《死亡细胞》中的游戏内实机预览](docs/preview.jpg)

> **下载：** [Istina-V16.1-Steam.zip](https://github.com/Trut2110/Deadcell-Istina/releases/tag/v16.1-steam-test)（GitHub Releases 附件）  
> **ZIP SHA-256：** `6E0F0BA4CD65812B36387BCEB21B4A8DE2ACED5B0E1298608EF018D9411D96C9`

适用环境为 Windows Steam 版《死亡细胞》v35。首次安装需订阅 [Dummy Mod V2](https://steamcommunity.com/sharedfiles/filedetails/?id=2661514293)，等待 Steam 下载完成。已订阅的玩家可以直接安装。无需 Blender 或 Python。

**只替换创意工坊目录里的 res.pak。请勿覆盖游戏本体 steamapps/common/Dead Cells/res.pak。**

## 安装

1. 完全退出游戏。在 Steam 库中右键《死亡细胞》，选择「管理 → 浏览本地文件」。从 Dead Cells 文件夹向上返回两层，进入 steamapps。
2. 打开 workshop/content/588650/2661514293，确认里面有 settings.json 和 res.pak。找不到时请检查订阅、下载状态和 Steam 库位置。
3. 将整个 2661514293 文件夹复制到工坊目录外备份。此槽位一次只能装一个替换包。
4. 若槽位中有 Dummy Mod 的示例关卡脚本 Scripts/Struct/main.hx 或 main2.hx，请把示例 Scripts 文件夹移到备份位置，避免反复进入「已修改关卡」。保留 settings.json 和预览图。
5. 将发行包中的 res.pak 复制到 2661514293 文件夹，替换同名文件。最终路径应为 steamapps/workshop/content/588650/2661514293/res.pak。

## 启用

1. 在游戏主菜单「选项」中打开 Mod 界面（Enable the mod interface）。
2. 老存档可以使用。若想保留正在进行的对局，先复制存档到空槽位并切换到副本。重新开始一局，在模组选单中勾选 Dummy Mod V2。直接继续旧对局可能跳过选单。
3. 首次测试只开启这一项，使用默认囚犯装束。进入被囚者的牢房后查看角色外观。若头部出现火焰，检查存档当前装备的头部外观。

## 版本说明

V16.1 在 V16 基础上微调大剑第一击的手腕与握持：`atkBroadSwordA` 第 08–14 帧前臂/手腕上移 1–3 px，并让近侧手掌压住握柄；与 V16 相比仅这 7 帧不同，其余 10,227 帧完全一致。V16.1 包含真理角色、动态大衣与麻花辫、进门收手动作和实体武器适配。部分投掷动作仍为空手，少数双手武器可能有握持偏差。此版本不含 V17 伙伴协防。

## 卸载与恢复

重新开局时取消勾选该模组即可停用。需要恢复原槽位时，在游戏关闭后移出替换包，将备份的文件和示例脚本放回原位置。Steam 更新工坊项目后若外观恢复默认，请重新检查槽位中的文件。

## 文件校验

- 下载的 ZIP：`Istina-V16.1-Steam.zip`，32,644,358 字节，SHA-256：`6E0F0BA4CD65812B36387BCEB21B4A8DE2ACED5B0E1298608EF018D9411D96C9`
- ZIP 内的 `res.pak`：35,325,410 字节，SHA-256：`1ECAC4E5572F2414AAB5E862C0BFE7EB4A6059BE359F524B0101D99DF469C792`

在 PowerShell 中校验 ZIP：`Get-FileHash .\Istina-V16.1-Steam.zip -Algorithm SHA256`，确认输出与上面的 ZIP 值一致。

声明：本项目大部分工作由GPT完成，辅以Minimax M4

本 Mod 为非官方同人作品，与 Motion Twin / Evil Empire 无关。请使用正版《死亡细胞》。