# 隐私政策 · 冒险行囊与 WowPocket

[English below](#privacy-policy--adventurers-pouch-and-wowpocket)

生效日期：2026-12-08

冒险行囊（Adventurer’s Pouch）是个人开发者 BaronCyrus 做的《魔兽世界：无限》非官方手机伴侣 App。它要配合电脑上的 WowPocket 和 WowPocket 装进游戏的插件一起用。这份政策写的是这三样东西会碰到哪些数据、数据放在哪里、怎么删掉。

冒险行囊不在 Google Play 上，安装包（APK）由作者直接发，有两个版本：直装版经你自己的 Google Drive 把角色数据传到手机，坚果云版经你自己的坚果云传。电脑上的 WowPocket 两种都能用，你选哪个就用哪个。iPhone 上只有坚果云版，也不在 App Store 上：安装包（ipa）由作者直接发，不带苹果的签名，你用自己的 Apple ID 签名后安装。

手机 App 和电脑端通过你自己的 Google Drive 或坚果云直接同步角色数据。数据保存在你的设备和你选的云盘上。网页版使用坚果云时，凭据和同步文件会经作者的美国服务器转发，详见[网页版隐私说明](https://baroncyrus.github.io/WowPocket/privacy.html)。冒险行囊没有广告或统计分析。

## 碰到哪些数据

**游戏角色的数据**：角色名、服务器名、游戏给角色的编号（GUID，用来在服务器改名以后认出同一个角色）、等级、种族、职业、装备、属性、金币、天赋、各阵营的声望、技能（专业、武器）的等级，货币、PvP 军衔，做过的任务和任务日志里的任务，以及装备的耐久和附魔。插件在游戏里读到这些，游戏把它们写进你电脑上的插件存档。WowPocket 把存档上传到你选的地方：
- Google Drive：放在一个隐藏的文件夹里。Google 叫它“应用数据文件夹”，只有这个应用能访问，你在云盘里看不到。
- 坚果云：放在 WowPocket 文件夹里，你在坚果云里看得见。

手机 App 再从那里下载到手机上，用来显示你的角色。插件只读游戏开放给插件的信息，游戏标成保密的数值不存也不传。

**拍卖行的价格**：你在拍卖行窗口上点插件的“记拍卖价格”按钮，或者别的插件做整场扫描时，插件把游戏给的整个拍卖行列表里每种物品的最低单价、中间价和在售数量记下来，连同服务器、阵营和记录时间，和角色的数据一起存进插件存档、照上面那样上传，手机在物品说明里显示。卖家和出价的人不记。

**谷歌账号的授权**（用 Google Drive 时）：你在谷歌自己的页面上登录、点同意，我们碰不到你的密码。申请的权限只有一项：读写上面说的那个隐藏文件夹。你云盘里的其他文件，冒险行囊和 WowPocket 都看不到。
- 电脑上：谷歌给的授权凭据和你登录的账号邮箱，存在你电脑上 WowPocket 的数据文件夹里，只有你本人的系统账号能读。存邮箱是为了在窗口里告诉你登录的是哪个账号。
- 手机上：授权由手机上的 Google Play 服务管理，App 自己不保存。

**坚果云的账号和应用密码**（用坚果云时）：应用密码是你在坚果云的“第三方应用管理”里自己生成的，不是你的登录密码。按坚果云的说法，应用密码能碰到你整个坚果云；WowPocket 只读写其中的 WowPocket 文件夹，手机 App 读它，只往里写幻化方案那一个文件，别的文件都不碰。
- 电脑上：坚果云账号和应用密码存在 WowPocket 数据文件夹里单独的一个文件里，只有你本人的系统账号能读。
- 手机上：存在 App 自己的存储里，别的 App 读不到，也不进手机的系统备份（见下面的“系统备份和换机”）；设置里只显示账号，不再显示应用密码。

**设置和天赋方案**：App 的语言、你在天赋模拟器里保存的方案，只存在手机上。

**幻化方案**：你在 App 幻化页保存的方案（哪个角色，每个部位换成哪种外观的编号，什么时候存的）存在手机上，同时写进你选的地方：Google Drive 里上面说的那个隐藏文件夹，或坚果云的 WowPocket 文件夹，文件叫 `wp-plans.json`。电脑上的 WowPocket 把它取下来，写进游戏里插件的文件夹；你在游戏的幻化师那里点插件的按钮，它才填进游戏的幻化窗口。

**任务朗读和亡灵显示骨头**（电脑上的 WowPocket 0.16.0 起，都是你自己打开才有）：
- 朗读任务：插件用游戏自带的朗读功能、你电脑系统自带的声音念任务和 NPC 对话，声音在你自己的电脑上合成和播放，不联网，我们不录也不存。WowPocket 读你电脑上的声音名单给你挑、试听，你选的声音名字和语速存在 WowPocket 的数据文件夹里，也写进游戏里插件的文件夹；插件把游戏列出的声音名单和上次朗读的情况记在你电脑上的插件存档里（`WowPocketDevice`），这部分不上传。
- 亡灵显示骨头（只对国服的游戏）：WowPocket 在游戏自己的设置文件 `WTF/Config.wtf` 里加一行 `SET overrideArchive "0"`，关掉开关就删掉这一行；它还读这个文件里的游戏地区和文字语言。这些都只在你的电脑上。

**系统备份和换机**：冒险行囊在手机上存的东西（设置、天赋和幻化方案、坚果云的账号和应用密码、角色数据、下载的游戏文件）都不进手机的系统备份：安卓上不进谷歌的备份，也不跟着系统的换机迁移到新手机；iPhone 上不进 iCloud 云备份。iPhone 系统给 App 的设置文件里只有 Unity 引擎自己生成的三个随机编号，会跟着备份，不含你的任何信息。手机厂商自己的备份和换机工具认不认安卓的这个设置，我们核实不了。0.33.1 以前的安卓版没有关掉系统备份，开着谷歌备份的手机上，谷歌那边可能还留着一份以前的。换手机以后在 App 里重新登录、同步一次，角色数据就回来了；天赋方案和幻化页存的方案要重新存。

**打赏**：打不打赏，App 的功能都一样。
- 坚果云版：用微信或支付宝扫作者的码，付款在微信或支付宝里完成，冒险行囊不经手。微信、支付宝会按它们自己的规矩告诉作者谁付了多少（比如微信昵称）。
- 直装版：可以点“在 Ko-fi 上打赏”，用手机浏览器打开作者的 Ko-fi 页面，付款在 Ko-fi 那里完成；也可以扫作者的微信、支付宝码，同上。冒险行囊不经手。

## 不做的事

- 手机 App、电脑端和游戏内插件均不把角色数据发给作者。
- 不出售、不出租、不分享你的数据。
- 不放广告，不做统计分析，不跟踪你在别的 App 或网站上的行为。
- 不拿你的数据训练任何人工智能模型。

## 从 Google API 拿到的数据

冒险行囊和 WowPocket 使用从 Google API 收到的信息、或把它转给其他应用时，遵守 [Google API 服务用户数据政策](https://developers.google.com/terms/api-services-user-data-policy)，包括其中的“有限使用”要求。我们只拿这些信息在你的设备上显示你自己的角色、把你在手机上存的幻化方案带到你电脑上的游戏里，不另作他用。

## 第三方

- **Google**：用 Google Drive 时，Google Drive 存你的角色数据，Google Play 服务负责授权。这些服务适用 [Google 隐私权政策](https://policies.google.com/privacy)。
- **坚果云**：用坚果云时，你的坚果云存你的角色数据，适用坚果云的隐私政策。
- **Apple**：iPhone 的安装包用你自己的 Apple ID 签名，在 Apple 和你选的签名工具那里完成，冒险行囊碰不到你的 Apple ID；这一步适用 Apple 和签名工具各自的隐私政策。
- **暴雪的下载服务器**：手机要画一个角色的 3D 人物和装备、木桩页上它的法术的光效时，冒险行囊从暴雪的下载服务器（坚果云版先从网易为暴雪运营的国服下载服务器）下载这个角色要的游戏文件，存在手机上，下次不再下载。请求里只有要哪个文件，没有你的角色、账号或任何个人信息；暴雪（或网易）会看到你的 IP 地址和下载了哪些文件，适用它们各自的隐私政策。
- **微信、支付宝**：坚果云版和直装版扫码的打赏在它们那里完成，适用它们各自的隐私政策。
- **Ko-fi**：直装版在 Ko-fi 上的打赏在那里完成，适用 Ko-fi 的隐私政策。
- **GitHub**：在 App 里点“在手机上打开下载页”或“隐私政策”，会用浏览器打开 GitHub 上的页面，那里适用 GitHub 的隐私声明。在 WowPocket 窗口里点“检查更新”，WowPocket 会连 GitHub（api.github.com 和它放下载文件的服务器）查最新的版本号，你点了更新才下载新版本的安装包；GitHub 会看到你的 IP 地址、WowPocket 的版本号和下载的是哪个系统的安装包，适用 GitHub 的隐私声明。不点就不连。手机 App（不经应用商店安装的安卓版和 iPhone 版）的设置里也有“检查更新”：点了，App 连 GitHub 的同一处查手机版的最新版本号；安卓版在你点了“下载”以后才下载新版本的安装包，下好交给系统的安装界面，由你在那里确认；iPhone 版只告诉你有没有新版本，不下载。GitHub 同样会看到你的 IP 地址、App 的版本号和下载的是哪一种安装包。不点就不连。
- **Discord**：在 App 设置里点“在 Discord 上反馈问题和建议”，或在 WowPocket 窗口里点“在 Discord 上反馈”，会用浏览器打开冒险行囊的 Discord 服务器（坚果云版没有）。冒险行囊和 WowPocket 自己不连 Discord。你在服务器里发的内容和你的 Discord 用户名由 Discord 保管，服务器里的人都看得到，适用 Discord 的隐私政策；我们只拿它来回答问题、改进 App。
- **QQ**：坚果云版的设置里和 WowPocket 窗口里写着冒险行囊的 QQ 群号，点了只是把群号复制到剪贴板，冒险行囊和 WowPocket 自己不连 QQ。你在群里发的内容和你的 QQ 资料由腾讯保管，群里的人都看得到，适用 QQ 的隐私政策；我们只拿它来回答问题、改进 App。

## 保留和删除

- **手机**：卸载 App，手机上的数据就全部删掉了。坚果云版还可以在设置的“坚果云”里点“不用坚果云了”，只删掉手机上的应用密码。
- **Google Drive**：打开网页版 Google Drive → 设置 → 管理应用 → 找到 WowPocket → 选项 → 删除隐藏的应用数据（角色数据和幻化方案都在里面）。
- **撤销谷歌授权**：在 [Google 账号的第三方关联](https://myaccount.google.com/connections) 里移除 WowPocket。撤销以后电脑和手机都取不到云盘里的数据了。
- **坚果云**：删掉坚果云里的 WowPocket 文件夹；只想删幻化方案的话，删其中的 `wp-plans.json`。要让应用密码失效，在坚果云的“第三方应用管理”里把它删掉。
- **电脑**：在 WowPocket 窗口里点“退出登录”或“断开坚果云”，保存的授权凭据或应用密码就删掉了。要删得一点不剩，删掉 WowPocket 的数据文件夹：Mac 上是 `~/Library/Application Support/WowPocket`，Windows 上是 `%APPDATA%\WowPocket`。
- **插件**：删掉游戏目录 `Interface/AddOns` 下的 `WowPocket` 文件夹。插件的存档是游戏 `WTF/Account/<你的账号>/SavedVariables` 下的 `WowPocket.lua`。亡灵显示骨头加的那一行，在 WowPocket 窗口里关掉开关就删掉了，也可以在游戏关着时自己从 `WTF/Config.wtf` 里删。

## 安全

和谷歌、坚果云、暴雪的下载服务器之间的通信全部走加密连接（HTTPS）。谷歌那边申请的权限只够碰那一个隐藏文件夹；坚果云的应用密码按坚果云的说法能碰整个坚果云，所以我们只在你自己的设备上存它，用完可以随时作废。授权凭据和应用密码只存在你自己的设备上，不进系统备份。

## 儿童

冒险行囊不面向 13 岁以下的儿童。

## 修改

这份政策改了的话，新版本会放在这个页面上，并更新顶部的生效日期。

## 联系

codiee.zane@gmail.com

## 与暴雪无关

冒险行囊和 WowPocket 是非官方工具，与暴雪娱乐无关，也没有得到暴雪娱乐的认可。《魔兽世界》是暴雪娱乐的商标。

---

# Privacy policy · Adventurer’s Pouch and WowPocket

Effective: 8 December 2026

Adventurer’s Pouch is an unofficial companion app for World of Warcraft: Infinite, made by an individual developer, BaronCyrus. It works with WowPocket on your computer and the addon WowPocket installs in the game. This policy says what data these three touch, where that data is kept and how to delete it.

Adventurer’s Pouch is not on Google Play: its author hands out the APK directly, in two versions. The international version carries your character data to the phone through your own Google Drive; the version for China carries it through your own Jianguoyun (坚果云). WowPocket on your computer works with either; you pick one. On the iPhone there is the version for China alone, and it is not on the App Store either: its author hands out the ipa directly, without Apple’s signature, and you sign it with your own Apple ID to install it.

The mobile app and desktop sync app exchange character data directly through your own Google Drive or Jianguoyun. The data stays on your devices and in your chosen drive. When you use Jianguoyun in the web version, the author’s US server forwards credentials and sync documents. See the [website privacy notice](https://baroncyrus.github.io/WowPocket/privacy.html). The companion has no ads or analytics.

## What data they touch

**Your game characters**: character name, realm, the number the game gives the character (its GUID, to know the same character again after a realm is renamed), level, race, class, equipment, stats, gold, talents, reputations and the ranks of skills (professions, weapons), currencies, PvP rank, the quests done and those in the quest log, plus the durability and enchantments of your gear. The addon reads these in the game, and the game writes them to the addon’s saved file on your computer. WowPocket uploads that file to the place you picked:
- Google Drive: a hidden folder. Google calls it the app data folder: only this app can reach it, and it does not show in your Drive.
- Jianguoyun: the WowPocket folder, which you see among your files there.

The phone app then downloads the file to your phone to show you your characters. The addon reads only what the game gives addons, and it neither keeps nor sends values the game marks as secret.

**Auction prices**: when you click the addon’s “Record prices” button at the auction house, or another addon scans the whole auction house, the addon notes each item’s lowest price a unit, its middle price and how many are on sale in the list the game gives, with the realm, the side and when, and keeps them with your characters’ data in its saved file, uploaded as above; the phone app shows them in item descriptions. Who sells or bids is not noted.

**Your Google sign-in** (with Google Drive): you sign in and agree on Google’s own pages, so we never see your password. Only one permission is requested: to read and write that hidden folder. Adventurer’s Pouch and WowPocket cannot see any other file in your Drive.
- On your computer: Google’s sign-in token and your account’s email address are kept in WowPocket’s data folder on your computer, readable only by your own user account. The email address is kept so the window can show which account you are signed in with.
- On your phone: the sign-in is managed by Google Play services on the phone, and the app keeps none of it.

**Your Jianguoyun account and app password** (with Jianguoyun): the app password is one you make yourself under Third-party App Management in Jianguoyun; it is not your login password. As Jianguoyun puts it, an app password reaches your whole Jianguoyun; WowPocket reads and writes only its WowPocket folder there, and the phone app reads it and writes only the one file of transmog outfits into it.
- On your computer: the account and app password are kept in a file of their own in WowPocket’s data folder, readable only by your own user account.
- On your phone: they are kept in the app’s own storage, which other apps cannot read and the phone’s backups leave out (see “Backups and moving to a new phone” below); the settings show the account but never the app password again.

**Settings and talent plans**: the app’s language and the plans you save in the talent simulator are kept only on your phone.

**Transmog outfits**: the outfits you save on the app’s Transmog page (which character, the appearance number for each slot, when it was saved) are kept on your phone and written to the place you picked as well: the hidden folder of your Google Drive described above, or the WowPocket folder of your Jianguoyun, in a file named `wp-plans.json`. WowPocket on your computer fetches it and writes it into the addon’s folder in the game; only when you press the addon’s button at a transmogrifier does it fill the outfit into the game’s transmog window.

**Quest narration and undead bones** (WowPocket 0.16.0 and later on your computer; only when you turn them on):
- Quest narration: the addon reads quest and NPC text aloud with the game’s own text to speech, in one of your computer’s own voices. The speech is made and played on your computer, nothing goes online, and we neither record nor keep it. WowPocket reads the list of your computer’s voices for you to pick and listen to; the name of the voice you pick and the speed are kept in WowPocket’s data folder and written into the addon’s folder in the game. The addon notes the voices the game lists and how its last reading went in its saved file on your computer (`WowPocketDevice`); this part is not uploaded.
- Undead show their bones (games of the China region only): WowPocket adds the line `SET overrideArchive "0"` to the game’s own settings file, `WTF/Config.wtf`, and takes it out when you turn the switch off; it also reads the game’s region and text language from that file. All of this stays on your computer.

**Backups and moving to a new phone**: nothing Adventurer’s Pouch keeps on your phone (settings, talent plans and transmog outfits, the Jianguoyun account and app password, character data, downloaded game files) goes into the phone’s backups: on Android, not into Google’s backup, nor across in the system’s transfer to a new phone; on an iPhone, not into iCloud Backup. The settings file the iPhone keeps for the app holds only three random numbers Unity’s engine makes for itself, which are backed up and hold nothing of you. Whether phone makers’ own backup and transfer tools honour this setting on Android, we cannot verify. Versions of the Android app before 0.33.1 left backup on, so on a phone with Google’s backup on, Google may still hold an earlier backup. On a new phone, sign in again in the app and sync once, and your character data is back; talent plans and the outfits saved on the Transmog page have to be saved again.

**Tips**: the app works the same whether or not you tip.
- Version for China: you scan the author’s code with WeChat or Alipay, and the payment is made in WeChat or Alipay, never through the app. WeChat and Alipay tell the author who paid how much (a WeChat nickname, say) under their own rules.
- International version: you can tap “Tip on Ko-fi” to open the author’s Ko-fi page in your phone’s browser and pay there, or scan the author’s WeChat or Alipay code as above; the app never handles the payment.

## What they never do

- Send character data from the mobile app, desktop app or in-game addon to the author.
- Sell, rent or share your data.
- Show ads, run analytics, or track what you do in other apps or on other websites.
- Use your data to train any AI model.

## Data from Google APIs

Adventurer’s Pouch’s and WowPocket’s use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. That information is used only to show you your own characters on your own devices and to carry the transmog outfits you save on your phone to the game on your computer.

## Third parties

- **Google**: with Google Drive, Google Drive keeps your character data and Google Play services handles the sign-in. The [Google Privacy Policy](https://policies.google.com/privacy) applies to these services.
- **Jianguoyun**: with Jianguoyun, your Jianguoyun keeps your character data, and Jianguoyun’s privacy policy applies.
- **Apple**: the iPhone package is signed with your own Apple ID, through Apple and the signing tool you choose; Adventurer’s Pouch never sees your Apple ID, and Apple’s and the signing tool’s own privacy policies apply to that step.
- **Blizzard’s download servers**: to draw a character’s 3D figure and gear, and the effects of its spells on the dummy page, the phone app downloads the game files that character needs from Blizzard’s download servers (the version for China first from the download server NetEase runs for Blizzard in China) and keeps them on the phone, so they are not downloaded again. A request names only the file it asks for, with nothing of your characters, your accounts or you; Blizzard (or NetEase) sees your IP address and which files were downloaded, and their own privacy policies apply.
- **WeChat, Alipay**: tips scanned in the version for China or the international version are made in them, and their own privacy policies apply.
- **Ko-fi**: tips on Ko-fi from the international version are made there, and Ko-fi’s privacy policy applies.
- **GitHub**: “Open the download page” or “Privacy policy” in the app opens a page on GitHub in your browser, where GitHub’s privacy statement applies. “Check for updates” in the WowPocket window has WowPocket ask GitHub (api.github.com and the servers its downloads come from) for the latest version, and download the new version’s package only when you choose to update; GitHub sees your IP address, the WowPocket version and which system’s package is downloaded, and GitHub’s privacy statement applies. Nothing is asked unless you press it. The phone app (the Android app installed from its package rather than from a store, and the iPhone app) has “Check for updates” in its settings too: when you tap it, the app asks the same place at GitHub for the phone app’s latest version; the Android app downloads the new version’s package only after you tap “Download”, and hands it to the system’s installer, where you confirm; the iPhone app only tells you whether there is a newer version and downloads nothing. GitHub likewise sees your IP address, the app’s version and which kind of package is downloaded. Nothing is asked unless you tap it.
- **Discord**: “Send feedback on Discord” in the app’s settings, or “Feedback on Discord” in the WowPocket window, opens the Adventurer’s Pouch Discord server in your browser (not in the version for China). Adventurer’s Pouch and WowPocket do not connect to Discord themselves. What you post there and your Discord username are kept by Discord and seen by the people on the server, and Discord’s privacy policy applies; we use them only to answer you and improve the app.
- **QQ**: the settings of the version for China and the WowPocket window show the Adventurer’s Pouch QQ group’s number; tapping it only copies the number to your clipboard, and Adventurer’s Pouch and WowPocket do not connect to QQ themselves. What you post in the group and your QQ profile are kept by Tencent and seen by the people in the group, and QQ’s privacy policy applies; we use them only to answer you and improve the app.

## Keeping and deleting

- **Phone**: uninstalling the app deletes everything it kept on your phone. In the version for China, “Stop using Jianguoyun” under Jianguoyun in the settings deletes just the app password on the phone.
- **Google Drive**: in Google Drive on the web, open Settings → Manage apps → WowPocket → Options → Delete hidden app data (your character data and your transmog outfits are both in it).
- **Withdrawing Google access**: remove WowPocket under [your Google Account’s third-party connections](https://myaccount.google.com/connections). After that, neither your computer nor your phone can reach the data in your Drive.
- **Jianguoyun**: delete the WowPocket folder in your Jianguoyun; to delete just the transmog outfits, delete `wp-plans.json` in it. To make an app password stop working, delete it under Third-party App Management in Jianguoyun.
- **Computer**: Sign out or Disconnect Jianguoyun in the WowPocket window deletes the kept sign-in token or app password. To delete everything, delete WowPocket’s data folder: `~/Library/Application Support/WowPocket` on a Mac, `%APPDATA%\WowPocket` on Windows.
- **Addon**: delete the `WowPocket` folder under `Interface/AddOns` in your game folder. Its saved file is `WowPocket.lua` under `WTF/Account/<your account>/SavedVariables` in the game folder. The line added for the undead’s bones goes when you turn the switch off in WowPocket’s window; you can also delete it from `WTF/Config.wtf` yourself while the game is closed.

## Security

All traffic with Google, Jianguoyun and Blizzard’s download servers goes over encrypted connections (HTTPS). The Google permission requested reaches that one hidden folder and nothing else; a Jianguoyun app password reaches your whole Jianguoyun, as Jianguoyun puts it, so it is kept only on your own devices and can be revoked at any time. Sign-in tokens and app passwords are kept only on your own devices, out of their backups.

## Children

Adventurer’s Pouch is not directed at children under 13.

## Changes

If this policy changes, the new version goes on this page with a new effective date at the top.

## Contact

codiee.zane@gmail.com

## Not affiliated with Blizzard

Adventurer’s Pouch and WowPocket are unofficial tools, not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment.
