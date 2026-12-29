# ContentPilot · 内容创作工作台

简体中文 · [English](README_EN.md) · [日本語](README_JA.md)

用一张商品图准备多平台内容。你可以把同一份创意改写成小红书图文、抖音分镜和 B 站提纲，在画布上比较封面，再用手机预览检查排版，把定稿存入草稿箱。

**[查看冷萃茶瓶案例](demo/contentpilot-tea/README.md)** · [本机启动](#本机启动) · [模型接入说明](本地使用说明.md) · [MIT 许可](LICENSE)

![冷萃茶瓶的排版草稿箱，按平台展示主图、标题、正文和话题](demo/contentpilot-tea/发布排版草稿箱.png)

## 试做一篇图文

[冷萃茶瓶案例](demo/contentpilot-tea/README.md) 收录了本地生成的三平台文案、两版封面和排期截图。直接浏览这些文件无需安装软件，也无需模型账号。

1. 打开[策划原稿](demo/contentpilot-tea/AI%20策划原稿.md)，取出小红书标题、正文和话题。
2. 将[窗边图](demo/contentpilot-tea/生成图/02-窗边场景.png)放在第一张，用[棚拍图](demo/contentpilot-tea/生成图/01-电商主图.png)展示瓶身细节。
3. 在本机工作台的「排版工坊」选小红书图文，填入文案、上传两张图，核对手机预览后点击「存入草稿箱」。
4. 打开「发布排期 → 排版草稿箱」检查结果。案例里的 10 条日历记录均为本地演示数据，没有向社交平台发帖。

## 本机启动

适用于 macOS。请先安装 Python 3、Node.js 和支持 Compose v2 的 Docker Desktop。首次启动会下载镜像、构建前端和后端，并在 `.local-run/` 生成本机配置。

```sh
git clone https://github.com/qhe85266-cyber/contentpilot.git
cd contentpilot
./启动本地版.command --start
```

打开 [工作台](http://localhost:8080/zh-CN) 或直接进入[排版工坊](http://localhost:8080/zh-CN/ai-social?tab=publisher)。用 `./启动本地版.command --status` 检查服务，`./启动本地版.command --stop` 停止服务并保留数据。

本地版自动登录管理员，仅适合在可信的本机环境使用。重新生成文案或图片需要在「模型接入」配置相应的 CLI 或 API，可能产生费用。发送给模型的参考图和文字会交由所选服务处理。实际发布还需授权目标平台账号。

## 功能与界面

| 工作环节 | 可完成的操作 | 界面截图 |
| --- | --- | --- |
| 内容策划 | 按不同平台写标题、正文与分镜，导出 Word、PDF、HTML、CSV 或 Markdown | [策划台](showcase/images/planner.webp) · [导出](showcase/images/chat-export.webp) |
| 视觉创作 | 生成商品图，用画布对比参考图，调整光线、背景或镜头 | [工作台](showcase/images/workspace.webp) · [画布](showcase/images/canvas.webp) · [改图](showcase/images/remix.webp) |
| 排版与排期 | 检查封面裁切与正文显示，保存草稿并从日历查看安排 | [排版工坊](showcase/images/layout-workshop.webp) · [周历](demo/contentpilot-tea/发布排期周历.png) |
| 模型和技能 | 为对话、策划、图片和视频选择模型，管理创作技能 | [模型接入](showcase/images/models-hub.webp) · [技能管理](showcase/images/skills-catalog.webp) |

## 代码与来源

- [Next.js 前端](project/aitoearn-web) · [NestJS 后端](project/aitoearn-backend) · [本机模型桥接](scripts/local-bridge.mjs)
- 在仓库根目录运行 `node --test scripts/local-bridge.test.mjs`。测试使用模拟 CLI，覆盖模型选择、媒体参数和本机接口鉴权，无需登录模型账号。
- ContentPilot 基于 [PostPilot](https://github.com/hxy940219220-collab/postpilot) 和 [AiToEarn](https://github.com/yikart/AiToEarn) 继续开发。本仓库包含本机启动配置、画布参考图与模型选择，以及冷萃茶瓶案例。原项目许可和版权声明见 [LICENSE](LICENSE)。
