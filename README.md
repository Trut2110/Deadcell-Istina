# 真理 · Istina ｜ Dead Cells V13 动作测试版

![真理 Istina 在《死亡细胞》中的游戏内实机预览](docs/preview.jpg)

> **下载：** [Istina-V13-Steam-Test.zip](https://github.com/Trut2110/Deadcell-Istina/releases/tag/v13-steam-test)（GitHub Releases 附件）  
> **SHA-256：** `FC04F2C23CFF1A6EC746218F0630483B93767B0267E423E199348A2E25DE627D`

适用环境为 Windows 版 Steam《死亡细胞》v35。压缩包包含本说明和一个外观补丁 `res.pak`。初次安装需要订阅一次 Dummy Mod V2，已订阅的玩家可从第 2 步开始。无需 Blender、Python 或额外加载器。

**只替换创意工坊的文件。请保留游戏本体 `steamapps\common\Dead Cells\res.pak`。这个补丁只包含少量资源，覆盖本体会导致游戏无法正常启动。**

## 安装

1. 在 Steam 登录，订阅 [Dummy Mod V2（2661514293）](https://steamcommunity.com/sharedfiles/filedetails/?id=2661514293)，等待下载完成。这个项目提供游戏能识别的本地测试槽位。
2. 完全退出游戏。用 Steam 库中《死亡细胞》的「管理 → 浏览本地文件」定位游戏所在的 Steam 库。从 Dead Cells 文件夹向上两级到 `steamapps`，依次打开 `workshop\content\588650\2661514293`。找不到时检查 Steam 下载队列和其它库。请确认里面已有 Dummy Mod V2 的 `settings.json` 和 `res.pak`。
3. 把整个 `2661514293` 文件夹复制到工坊目录外备份，尤其是已使用这个槽位安装其他 Mod 的玩家。此安装方式一次只容纳一个替换包。
4. 如果里面有示例脚本 `Scripts\Struct\main.hx` 或 `main2.hx`，把示例 `Scripts` 文件夹移到备份位置。它们会改变关卡路线，可能让你反复进入「已修改关卡」。保留工坊的 `settings.json` 和预览图。
5. 解压 ZIP，只复制其中的 `res.pak`，覆盖 `2661514293` 里的同名文件。检查路径末尾为 `588650\2661514293\res.pak`，避免多套一层目录。

## 进入游戏

1. 从 Steam 启动游戏，在「选项」中开启 Mod 界面。菜单名称随语言可能显示为「启用模组界面」或「Enable the mod interface」。
2. 如果想保留正在进行的一局，先在存档菜单将原槽位复制到空槽位，再切换到副本。重开会结束当前槽位的这局游戏。此项目实测可沿用老存档的永久解锁。
3. 从「游戏」选择普通模式，重新开始一局，在 Mod 选择界面勾选 **Dummy Mod V2**。首次测试只开这一项，换回默认囚徒服装。看到浅发、熊耳、棕色大衣的真理，且可进入被囚者的牢房，即为加载成功。

## 版本范围

- V13 改了普通和快速竖中指动作，以及转身进门时双手藏在大衣内的姿势。保留 V12 的眼睛、熊耳和疾跑大衣。
- 使用默认角色图集的多套服装共用真理外观。独立角色图集和修改同一图集或 data.cdb 的其他 Mod 可能影响显示。
- 当前可见的盾牌为临时版。部分近战和远程攻击仍会空手，原版武器外观尚未补齐。拳套、魔法、发型的下一轮设计尚未合入。
- 本包已做离线图集及完整性检查。V13 还需要实际游戏测试。

## 恢复与排查

- Steam 更新或重新订阅后，测试槽可能被还原。退出游戏后重新检查第 4、5 步。
- 遇到「已修改关卡」循环，检查示例脚本和其它关卡 Mod，移出脚本后再开新一局。
- 停用时在新一局取消勾选 Dummy Mod V2。需要恢复原项目时退出游戏，将备份还原至原工坊目录。没有备份且无需保留其他自定义内容时，可取消订阅再重新订阅 Dummy Mod V2。
- 若误覆盖游戏本体，在 Steam 库中对《死亡细胞》执行「属性 → 已安装文件 → 验证游戏文件的完整性」。

---

## 下载与校验

- 发布页：<https://github.com/Trut2110/Deadcell-Istina/releases/tag/v13-steam-test>
- 文件名：`Istina-V13-Steam-Test.zip`
- SHA-256：`FC04F2C23CFF1A6EC746218F0630483B93767B0267E423E199348A2E25DE627D`

在 PowerShell 中校验：`Get-FileHash .\Istina-V13-Steam-Test.zip -Algorithm SHA256`，确认输出与上面的值一致。

声明：本项目大部分工作由GPT完成，辅以Minimax M4

本 Mod 为非官方同人作品，与 Motion Twin / Evil Empire 无关。请使用正版《死亡细胞》。
