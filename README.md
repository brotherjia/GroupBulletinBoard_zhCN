# Group Bulletin Board 集合石 - NB汉化版 V1.0

这是适用于《魔兽世界》3.3.5 / 3.3.5a 客户端的 GroupBulletinBoard 简体中文汉化版。

GroupBulletinBoard 是一个用于整理世界频道、寻求组队频道中 LFG/LFM 信息的“集合石”类插件。插件会自动识别地下城、团队副本、战场和常见组队关键词，并把聊天频道里的组队请求整理到独立窗口中，方便快速密语、查询 `/who` 或邀请玩家。

## 汉化内容

- 新增简体中文 `zhCN` 本地化。
- 汉化插件设置、按钮、提示、状态栏和关于页面。
- 汉化旧世、燃烧的远征、巫妖王之怒地下城与团队副本名称。
- 补充国服/简体环境常见副本简称、职业简称和组队关键词。
- 主窗口标题标识调整为 `NB汉化版 V1.0`。
- 保留原版插件目录，汉化版在独立目录中生成。

## 目录说明

- `GroupBulletinBoard/`：原始插件目录，未做汉化改动。
- `GroupBulletinBoard_zhCN/`：简体中文汉化版插件目录。
- `GroupBulletinBoard_zhCN.zip`：汉化版插件压缩包。

## 安装方式

1. 将 `GroupBulletinBoard_zhCN` 文件夹复制到游戏目录：

   ```text
   World of Warcraft/Interface/AddOns/
   ```

2. 确认插件目录中存在：

   ```text
   GroupBulletinBoard_zhCN/GroupBulletinBoard_zhCN.toc
   ```

3. 启动游戏，在角色选择界面的插件列表中启用 `Group Bulletin Board 集合石`。

4. 进入游戏后可使用 `/gbb` 打开主窗口或设置界面。

## 常用操作

- 左键点击请求：密语玩家。
- `Shift + 左键`：查询 `/who`。
- `Ctrl + 左键`：邀请玩家。
- 右键点击列表或地下城标题：打开快捷菜单。
- `/gbb reset`：重置主窗口位置。
- `/gbb config`：打开设置。

## 说明

本项目仅对插件做本地化与中文关键词适配，不改变原插件的核心机制。聊天消息原文仍按游戏频道内容显示，插件根据本地词库识别和归类组队信息。

## 鸣谢

- WotLK 3.3.5a port: fondlez
- TBC 2.4.3 backport: Obszczymucha aka. Ohhaimark
- Classic TBC addon: Vysci
- Original addon: Group Bulletin Board
