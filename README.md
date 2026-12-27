# 真理 Istina · Shield V02 修正版 1（Steam 测试版）

![真理 Istina 在《死亡细胞》中的游戏内实机预览](docs/preview.jpg)

> **下载：** [Istina-Shield-V02-Fix1-Steam.zip](https://github.com/Trut2110/Deadcell-Istina/releases/tag/shield-v02-fix1-steam-test)（GitHub Releases 附件）  
> **ZIP SHA-256：** `86A3B7C2724BF4A360895EE19501B5FE5C2B43E1ED7B865C6AFCAB23E273FFBB`

> **Steam 创意工坊：** [Arknights Istina/明日方舟 真理 外观替换 Avatar replace](https://steamcommunity.com/sharedfiles/filedetails/?id=3861633213) —— 订阅后直接在游戏 Mod 菜单勾选启用。

基于 V16.1，适配 15 种盾牌。修正前线盾等盾牌遮住真理脸部和发梢的问题。突击盾沿用单人动作。修正版已通过离线检查，尚待游戏内复测。

![盾牌适配对比：上排为 V16.1 旧版，下排为 V02 原版复刻](docs/shield-preview.png)

升级时请退出游戏，先备份原槽位，再用解压出的 res.pak 替换同名文件。无需叠加旧版。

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

## 停用与恢复

重新开局时取消勾选 Dummy Mod V2。要恢复原槽位，请退出游戏后还原备份的整个文件夹。

本 Mod 为非官方同人作品，与 Motion Twin / Evil Empire / 鹰角网络 / 悠星网络无关。请使用正版《死亡细胞》。

声明：本项目大部分工作由GPT完成，辅以Minimax M4

## 文件校验

- 下载的 ZIP：`Istina-Shield-V02-Fix1-Steam.zip`，32,919,930 字节，SHA-256：`86A3B7C2724BF4A360895EE19501B5FE5C2B43E1ED7B865C6AFCAB23E273FFBB`
- ZIP 内的 `res.pak`：35,600,202 字节，SHA-256：`15A292E0E0D692E7384FACF16273ED0648461C3D59A760ABFE08BC76003E756D`

在 PowerShell 中校验 ZIP：`Get-FileHash .\Istina-Shield-V02-Fix1-Steam.zip -Algorithm SHA256`，确认输出与上面的 ZIP 值一致。