# 真理 Istina · 术式格挡 02、书页感知 V5 与药瓶修复（Steam 测试版）

![真理 Istina 在《死亡细胞》中的游戏内实机预览](docs/preview.jpg)

> **下载：** [Istina-Arts02-ScryingV5.zip](https://github.com/Trut2110/Deadcell-Istina/releases/download/arts02-scrying-v5-flask-steam-test/Istina-Arts02-ScryingV5.zip)（手动安装）  
> **ZIP SHA-256：** `53424C18BFF0DA55B6E6F03B7A54114C0EA369D1F8BC5894C34C6D1D66294B8F`

> **Steam 创意工坊：** [Arknights Istina/明日方舟 真理 外观替换 Avatar replace](https://steamcommunity.com/sharedfiles/filedetails/?id=3861633306) —— 订阅后直接在游戏 Mod 菜单勾选启用。

工坊订阅和手动安装任选一种。请勿同时启用真理工坊版和装有真理的 Dummy Mod V2。

## 本次更新

- **术式格挡 02**　使用寒冰盾、雷盾或力场盾时，书影在真理身前浮现。长按时书本保持静止，收招时化作光点。
- **书页感知 V5**　沿用飞头按键。真理保留头部，站直施法，悬浮的书本持续翻页。起手特效移至书页上方，远端飞行物仍是原版形态。部分技能和剧情共用人物动作，也可能显示悬书。
- **药瓶修复**　喝药和补药时手中会显示药瓶，仰头时瓶口随手腕转动。共更新 71 帧。

保留 15 面盾牌适配、大剑握持修正和受击语音。突击盾沿用单人动作。已通过离线逐帧校验和官方工具解包检查，新增动作尚待实机复测。

![盾牌适配对比：上排为 V16.1 旧版，下排为 V02 原版复刻](docs/shield-preview.png)

## 受击语音「戳一下」

- 本包在 Shield V02 Fix1 的基础上，合并了受击语音「戳一下」：覆盖玩家非死亡受击时播放的人声资源 `sfx/hero/hero_dmg1.wav`，由原版约 1.63 秒的受击语音换成本素材约 0.545 秒的「戳一下」。
- 语音部分只覆盖这一条人声资源。死亡、眩晕、落地音效以及打击/血液/元素反馈音效仍沿用原版。
- 这是玩家英雄行共用的资源：除真理外，使用 Beheaded / Richter 英雄行的其他外观受到攻击时也会播放同一语音，并非只对真理皮肤生效。
- 受击语音已合并在本包的 `res.pak` 中，不需要另外加载独立音效包；也不要同时启用会覆盖 `sfx/hero/hero_dmg1.wav` 的其他 Mod。

## 手动安装（仅限 GitHub 下载版）

升级时请退出游戏，先备份原槽位，再用解压出的 res.pak 替换同名文件。无需叠加旧版。

适用环境为 Windows Steam 版《死亡细胞》v35。首次安装需订阅 [Dummy Mod V2](https://steamcommunity.com/sharedfiles/filedetails/?id=2661514293)，等待 Steam 下载完成。已订阅的玩家可以直接安装。无需 Blender 或 Python。

**只替换创意工坊目录里的 res.pak。请勿覆盖游戏本体 steamapps/common/Dead Cells/res.pak。**

### 安装步骤

1. 完全退出游戏。在 Steam 库中右键《死亡细胞》，选择「管理 → 浏览本地文件」。从 Dead Cells 文件夹向上返回两层，进入 steamapps。
2. 打开 workshop/content/588650/2661514293，确认里面有 settings.json 和 res.pak。找不到时请检查订阅、下载状态和 Steam 库位置。
3. 将整个 2661514293 文件夹复制到工坊目录外备份。此槽位一次只能装一个替换包。
4. 若槽位中有 Dummy Mod 的示例关卡脚本 Scripts/Struct/main.hx 或 main2.hx，请把示例 Scripts 文件夹移到备份位置，避免反复进入「已修改关卡」。保留 settings.json 和预览图。
5. 将发行包中的 res.pak 复制到 2661514293 文件夹，替换同名文件。最终路径应为 steamapps/workshop/content/588650/2661514293/res.pak。

### 启用

1. 在游戏主菜单「选项」中打开 Mod 界面（Enable the mod interface）。
2. 老存档可以使用。若想保留正在进行的对局，先复制存档到空槽位并切换到副本。重新开始一局，在模组选单中勾选 Dummy Mod V2。直接继续旧对局可能跳过选单。
3. 首次测试只开启这一项，使用默认囚犯装束。进入被囚者的牢房后查看角色外观。若头部出现火焰，检查存档当前装备的头部外观。

### 停用与恢复

重新开局时取消勾选 Dummy Mod V2。要恢复原槽位，请退出游戏后还原备份的整个文件夹。

本 Mod 为非官方同人作品，与 Motion Twin / Evil Empire / 鹰角网络 / 悠星网络无关。请使用正版《死亡细胞》。

声明：本项目大部分工作由GPT完成，辅以Minimax M4

## 文件校验

- 下载的 ZIP：`Istina-Arts02-ScryingV5.zip`，33,180,805 字节，SHA-256：`53424C18BFF0DA55B6E6F03B7A54114C0EA369D1F8BC5894C34C6D1D66294B8F`
- ZIP 内的 `res.pak`：36,198,065 字节，SHA-256：`DA657F5423769962C5DDFFC19D0F6555CB302BF1171E6B9EBBA9ED227DE37604`

在 PowerShell 中校验 ZIP：`Get-FileHash .\Istina-Arts02-ScryingV5.zip -Algorithm SHA256`，确认输出与上面的 ZIP 值一致。
