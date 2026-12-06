# StoryCraft 完整源码导出与 Netlify 迁移说明

导出日期：2026-12-06
源码提交：6fd1eb5441c0423fabbfa66ffc94feacba7d5db3

本 ZIP 包含仓库中全部受版本控制的源码、静态资源、依赖锁文件、测试和配置。未包含 Git 历史、node_modules、运行时密钥、浏览器内保存的绘本或构建产物。原始代码未改动；线上网站未改动。

## 重要：这不是可直接拖入 Netlify Drop 的静态部署包

目前项目使用 Vinext + Cloudflare Workers。直接运行现有 build 会生成 Cloudflare Worker，并非 Netlify Functions。不能仅设置发布目录就获得完整功能。

## Netlify 迁移范围

1. 前端入口是 studio/index.html，静态文件在 public/。可复制 HTML 为发布目录中的 index.html，并复制 public/ 内容到同一目录；这只能展示前端，不能完成 AI 生成。
2. 将 app/api/story/route.ts、app/api/image/route.ts 和 app/api/status/route.ts 改写为 Netlify Functions，复用 server/generation.mjs 中的 handleStory、handleImage、handleStatus。Cloudflare 的 env 导入需改用服务端环境变量。
3. 当前 server/generation.mjs 信任 Sites 平台注入的 oai-authenticated-user-id。Netlify 不提供此身份认证。必须接入真实的服务端认证，并删除/覆盖外部传入的同名头；不可简单放开校验或信任访客自行填写的身份头。
4. 在 Netlify 服务端设置 ARK_API_KEY、TEXT_MODEL、DOUBAO_IMAGE_MODEL，可选 TEXT_API_KEY、IMAGE_SIZE。参考 .env.example；实际密钥不在导出包中。不得把密钥写入 public/ 或前端代码。
5. 配置 /api/story、/api/image、/api/status 的函数路由。不要把源代码目录作为公开发布目录。
6. 图片生成的原实现最多等待 240 秒并返回 Base64 大图片；迁移时核对 Netlify 当前套餐的函数时限和响应大小限制，必要时改为异步任务与对象存储下载地址。
7. 通过 Git 导入或 Netlify CLI 部署含服务端函数的适配版本。仅拖拽静态目录不能替代上述迁移。

## 源码位置

- studio/index.html：页面结构
- public/app.js、public/style.css：前端交互与样式
- server/generation.mjs：故事/图片生成逻辑
- app/api/：现有服务端路由
- tests/generation.test.mjs：生成逻辑测试（使用模拟服务，不产生模型费用）
- package.json、package-lock.json：原项目依赖与命令
- .openai/hosting.json：原 Sites 部署声明

测试命令：node --test tests/generation.test.mjs

官方 Netlify 参考：
- https://docs.netlify.com/build/functions/get-started/
- https://docs.netlify.com/build/functions/configuration/
- https://docs.netlify.com/build/configure-builds/file-based-configuration/

本次仅完成源码导出和迁移检查，未执行 Netlify 适配或线上部署。
