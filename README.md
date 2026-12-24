<div align="center">

# 猫猫头音乐 · 小程序

猫猫头音乐的微信小程序客户端，目前以首页和歌单详情的界面为主。

![微信小程序](https://img.shields.io/badge/微信小程序-基础库%202.22.1-07C160?logo=wechat&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)


</div>

> [!NOTE]
> 这是 2022 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| [CatHat-Music-BackEnd](https://github.com/GnaixEuy/CatHat-Music-BackEnd) | 后端：Spring Boot 接口服务 |
| [CatHat-Music-FrontEnd-admin](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-admin) | 管理端：Vue 3 + Quasar 后台 |
| **CatHat-Music-FrontEnd-mp**（本仓库） | 小程序：微信小程序客户端 |
| [CatHat-Music-FrontEnd-APP](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-APP) | APP：Flutter 客户端 |

## 功能

| 页面 | 路径 | 状态 |
| --- | --- | --- |
| 首页 | `pages/index` | 界面已完成，展示推荐音乐人、歌单、专辑和电台，内容是写死的示例数据 |
| 歌单详情 | `pages/playlist/detail` | 从后端读取歌单名称、描述和歌曲列表 |
| 登录 | `pages/login` | 界面已完成，登录接口没有对接好 |
| 搜索 | `pages/search` | 空白页 |
| 音乐库 | `pages/lib` | 空白页 |

播放功能没有实现。

## 技术栈

微信小程序原生框架、TypeScript、Sass、[Vant Weapp](https://github.com/youzan/vant-weapp)

## 运行项目

1. 克隆项目

   ```bash
   git clone https://github.com/GnaixEuy/CatHat-Music-FrontEnd-mp.git
   ```

2. 用[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)导入项目目录，AppID 换成自己的或使用测试号。Vant Weapp 的构建结果已经提交到仓库，不需要再构建 npm

3. 查看歌单详情需要先启动[后端](https://github.com/GnaixEuy/CatHat-Music-BackEnd)，并让它运行在 8080 端口。后端地址写在 `miniprogram/api/request.ts` 的 `baseUrl`；项目配置已关闭合法域名校验，可以直接访问本机

只看首页不需要后端。

## 项目结构

```text
miniprogram
├── api              # 请求封装、登录和歌单接口
├── components       # 歌单卡片、音乐人卡片、歌曲列表、导航栏、按钮等组件
├── icons / images   # 图标和图片
├── miniprogram_npm  # Vant Weapp 构建结果
├── pages            # 页面
├── style            # 主题和变量
└── utils            # 登录令牌存取
```

## 已知问题

- 登录请求的是 `/login`，后端实际提供的是 `/tokens`，所以无法登录
- 点击任意歌单都会打开 ID 为 `1` 的歌单，后端没有这个歌单时页面没有内容
- 歌曲列表的专辑、歌手和封面是写死的，只有歌名来自后端
