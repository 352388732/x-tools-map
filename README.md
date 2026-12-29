# X 工具索引

41 个与 X（Twitter）直接相关的运营工具逐条实测的导航站：账号体检、选题热点、写帖排期、视频下载与监测，一页收好。

**在线访问：<https://352388732.github.io/x-tools-map/>**

## 这是什么

这不是把链接堆在一起的收藏夹。每一条都写清楚用途、完整地址和验证状态，并且逐条核对过与 X 的相关性；前两个项目置顶，其余按真实工作流分成五类：

| 分类 | 数量 | 里面有什么 |
|---|---:|---|
| 先装这两个 | 2 | Follow-back Hunter、x-agent-reader |
| 账号体检与数据 | 15 | 榜单、粉丝分析、取关检测、限流检测、官方后台 |
| 选题热点与互动圈 | 8 | 趋势、爆款、互动圈、X 工作台、高级搜索 |
| 写帖排期与增长 | 6 | Typefully、Hypefury、Tweet Hunter、SuperX、EasyX、X Pro |
| 下载与监测 | 10 | X 视频下载、文章导出、XVM、推楼1号数据门户 |

## 怎么用

- 按 `/` 直接聚焦搜索框，输入工具名、用途或域名
- 点分类标签筛选，点「置顶」回到最前面两个
- 卡片右上角的「实测」表示做过功能验证，「需登录」表示要账号或付费档
- 右上角 GitHub 按钮回到本仓库

## 验证与相关性审计

- 48 条候选链接在 2026-12-29 逐条打开验证，筛出 41 条与 X 直接相关、可用的工具
- 11 项做过真实功能测试：Follow-back Hunter 生成 100 个候选、x-agent-reader 安装并读取帖子、TwitterXZ / ssstwitter / SaveTWT / XDown / GreenVideo 解析公开视频、GifNom 载入剪辑器、Xtracticle 导出文章、XAudit 与 BanScope 跑账号审计
- 需要登录或付费的页面已标注，没有把「能打开」说成「能直接用」
- 相关性剔除 7 条：NewsNow（综合热榜）、GitLike（GitHub 项目雷达）、Circleboom（泛社媒管理）、Threads 下载器（明确不解析 X）、好文集（AI 文章聚合）、网赚日进千刀（博客）、FeedSieve（RSS 过滤）
- 未收录：Twitsave（连续两条公开视频解析失败）、fixupx（跳回原帖，没有嵌入页）、Cobalt（人机验证拦住，未能实测）、x-twitter-downloader 与 youxx（连接被关闭）、BlackMagic（页面写明停止服务）

## 设计与技术

- 单文件页面，没有前端框架和构建依赖
- 视觉来自 Claude Design System 的暖纸张、陶土色与衬线排版
- 手感来自 motion-web 的弹簧曲线、卡片倾斜与筛选反馈
- 支持深色模式、键盘搜索、320 / 390 / 768 多端适配和 `prefers-reduced-motion`

## 部署方式

本仓库通过 GitHub Actions 部署到 GitHub Pages：`main` 分支的 `.github/workflows/deploy.yml` 会拉取镜像源码仓库 [siweimidu/x-tools-map](https://github.com/siweimidu/x-tools-map)，用其中的静态站点生成 Pages 制品。页面数据源、模板和构建脚本都在镜像仓库里，本仓库保留部署工作流和中文说明。

## License

代码以 MIT 协议开源，详见 [LICENSE](LICENSE)。
