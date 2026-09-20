# 《织忆》毕业设计网页

单页静态网站，用来展示本科毕业设计《织忆——数字记忆语境下的具身交互装置设计》。

## 怎么打开

双击 `index.html` 即可在浏览器中查看（无需服务器、无需安装任何依赖）。
发布到网上时，把整个「织忆毕业设计网页」文件夹上传即可，入口文件是 `index.html`。

## 文件结构

```
织忆毕业设计网页/
├── index.html                 网页本体（含样式与交互脚本，单文件）
├── assets/                    图片素材（已压缩为网页用尺寸）
│   ├── banner.jpg             展陈吊旗设计（首页右侧竖图）
│   ├── hero.jpg               数字相册生成效果（首页背景底图）
│   ├── diagram-multisensory.jpg  多感官触发记忆唤醒的映射机制（论文图 3-2／3-3）
│   ├── materials-1.jpg        数字记忆素材收集（论文图 4-1）
│   ├── materials-2.jpg        数字记忆素材收集（论文图 4-2）
│   ├── visual-draft.jpg       数字相册底图设计稿（图 4-3）
│   ├── visual-generated.jpg   数字相册生成效果（图 4-4）
│   ├── visual-glitch.jpg      记忆画面故障效果（图 4-5）
│   ├── visual-repaired.jpg    记忆画面恢复效果（图 4-6）
│   ├── structure-sketch.jpg   装置结构草图（图 4-7）
│   ├── module-childhood.jpg   童年情境——拼贴重构（图 4-8）
│   ├── module-elders.jpg      长辈关怀——缺失补全（图 4-9）
│   ├── module-ritual.jpg      仪式瞬间——凝滞唤醒（图 4-10）
│   ├── fabric-1/2/3.jpg       三块触摸交互模块实物（图 4-11）
│   ├── installation-effect.jpg 装置效果展示（图 4-12）
│   ├── exhibition.jpg         展览现场效果展示（图 4-13）
│   ├── site-photo.jpg         作品现场照片（论文封面照片）
│   └── video/
│       ├── weaving-memories.mp4  项目演示视频（5 分 53 秒）
│       └── poster.jpg            视频封面帧
└── README.md
```

`assets/installation.jpg` 是 `exhibition.jpg` 的同一张图（导出时的备用副本），页面未引用，可以自行删除。

## 内容来源

- 文字：本科毕业设计（论文）《织忆——数字记忆语境下的具身交互装置设计》（作者：焦奕菲，指导教师：廖晔，中南大学建筑与艺术学院，2026）摘要、第二章、第三章调研、第四章设计实践与第五章结论。
- 图片：上述论文中标注「作者自绘」「作者毕设」的图版，以及毕业设计展的展陈吊旗设计稿。
- 视频：`织忆：触摸治愈数字废墟.mp4`（项目演示片）。
- 调研数据：论文第三章，50 份有效问卷 + 5 位用户的半结构化访谈（82% 曾丢失生活照片与日常视频，46% 丢失过亲密联系人的聊天与语音）。

## 想改内容时

- 文字：直接编辑 `index.html`，各章节都用注释标了序号（`<!-- 01 项目概览 -->` 这种）。
- 换图：把新图片放进 `assets/`，替换同名文件即可，页面尺寸会自动适配。
- 换视频：替换 `assets/video/weaving-memories.mp4`，并把 `assets/video/poster.jpg` 换成新的封面帧。
- 配色：`index.html` 顶部 `:root` 里的变量控制主色，现在用的是作品界面的荧光绿 `--green`、电讯蓝 `--cyan`、洋红 `--magenta`、紫 `--violet`，以及深色底 `--deep`；`--grad` 是全站统一的渐变。

## 视觉与动效说明

- 背景是一张固定在视口上的连续画布（深色底 + 三团缓慢漂移的荧光色光晕 + 网格与噪点），全站各板块共用，所以滚动时颜色不会断层。
- 卡片、图表、图片框、导航栏都用毛玻璃（backdrop-filter 模糊 + 高光描边）。
- 滚动时：顶部渐变进度条、模块逐段淡入上浮、数据从 0 增长到 82%／46%／3。
- 首页：标题渐变发光、吊旗卡片跟随鼠标轻微转动、关键词跑马灯、滚动提示脉冲。
- 图片点击可放大查看（灯箱，Esc 关闭）。
- 若系统开启"减少动态效果"，以上动画会自动关闭。

## 发布提示

若要挂到 GitHub Pages，把本文件夹里的文件推到仓库根目录，在仓库 Settings → Pages 里选择分支与根目录即可；视频约 34 MB，属于单文件 100 MB 限制以内。

### 让 PPT 里的链接真正可打开（重要）

PPT 第二页页脚写了两个网址：

- 个人作品集：`https://spacecarftfei0509-tech.github.io/jiaoyifei/`（已发布的旧站）
- 毕业设计网页：`https://spacecarftfei0509-tech.github.io/zhiyi/`（**本页**，需要先发布才能打开）

要让第二个链接在任何电脑上都能打开，按下面三步发布一次即可（全程在浏览器里完成，不用命令行）：

1. 登录 GitHub，新建一个仓库，名字填 `zhiyi`，可见性选 **Public**，点 Create repository。
2. 在新仓库页面点 **uploading an existing file**，把本文件夹里的 `index.html`、`README.md` 和整个 `assets` 文件夹一起拖进去，点 Commit changes（视频较大，上传需要一点时间）。
3. 打开仓库的 **Settings → Pages**，Source 选 `Deploy from a branch`，Branch 选 `main` + `/ (root)`，保存。等 1–2 分钟，网址 `https://spacecarftfei0509-tech.github.io/zhiyi/` 就能访问了。

如果你把仓库名改成了别的（比如 `weaving-memories`），告诉我一声，我把 PPT 里的链接同步改掉即可。
