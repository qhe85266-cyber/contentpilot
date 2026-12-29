# ContentPilot · Content Creation Workspace

[简体中文](README.md) · English · [日本語](README_JA.md)

Turn one product photo into a Xiaohongshu post, a 15-second Douyin storyboard and a Bilibili outline. Compare covers on the canvas, check the mobile layout and save a draft for scheduling.

**[Explore the cold brew tea case study](demo/contentpilot-tea/README.md)** · [Run locally](#run-locally) · [Model setup in Chinese](本地使用说明.md) · [MIT license](LICENSE)

![Drafts for the cold brew tea campaign, with a cover, copy and tags for each channel](demo/contentpilot-tea/发布排版草稿箱.png)

## Try the example

The [case study](demo/contentpilot-tea/README.md) includes the original Chinese prompt, copy for three platforms, two generated images and a sample calendar. You can browse it without installing the app or connecting a model.

1. Copy the Xiaohongshu title, body and tags from the [sample copy](demo/contentpilot-tea/AI%20策划原稿.md).
2. Use the [window scene](demo/contentpilot-tea/生成图/02-窗边场景.png) as the cover and the [studio shot](demo/contentpilot-tea/生成图/01-电商主图.png) to show the bottle in detail.
3. In the local layout editor, choose a Xiaohongshu image post. Paste the text, upload both images, check the phone preview and save the draft.
4. Open the drafts tab in the publishing calendar. The 10 entries in the example are local records. No posts went live.

## Run locally

On macOS, install Python 3, Node.js and Docker Desktop with Compose v2. The first run downloads images, builds the web and backend services and creates local settings in `.local-run/`.

```sh
git clone https://github.com/qhe85266-cyber/contentpilot.git
cd contentpilot
./启动本地版.command --start
```

Open the [workspace](http://localhost:8080/zh-CN) or the [layout editor](http://localhost:8080/zh-CN/ai-social?tab=publisher). Check services with `./启动本地版.command --status` or stop them with `./启动本地版.command --stop`. Stopping retains local data.

The local launcher signs you in as an administrator. Use it only on a trusted computer. Generating new content requires a configured CLI or API. The provider processes the text and images you send and may charge for use. Publishing requires a linked platform account.

## Screenshots

| Step | Screens |
| --- | --- |
| Write for each channel and export to Word, PDF, HTML, CSV or Markdown | [Planner](showcase/images/planner.webp) · [Export](showcase/images/chat-export.webp) |
| Generate images and compare lighting, backgrounds and angles | [Studio](showcase/images/workspace.webp) · [Canvas](showcase/images/canvas.webp) · [Variations](showcase/images/remix.webp) |
| Preview, save drafts and plan the week | [Layout editor](showcase/images/layout-workshop.webp) · [Calendar](demo/contentpilot-tea/发布排期周历.png) |
| Choose models by task and manage creative tools | [Models](showcase/images/models-hub.webp) · [Skills](showcase/images/skills-catalog.webp) |

## Code and credits

- [Next.js frontend](project/aitoearn-web) · [NestJS backend](project/aitoearn-backend) · [Local model bridge](scripts/local-bridge.mjs)
- Run `node --test scripts/local-bridge.test.mjs` from the repository root. Mock CLIs let you check model selection, media options and local HTTP authentication without provider accounts.
- ContentPilot builds on [PostPilot](https://github.com/hxy940219220-collab/postpilot) and [AiToEarn](https://github.com/yikart/AiToEarn). This repository includes local startup configuration, canvas image references, model selection and the cold brew tea example. See [LICENSE](LICENSE) for the original copyright and terms.
