# 杂食鲸鱼 · 视频源码

一个程序员频道里每一期视频的源码。**视频本身不放这里**，放 [Releases](https://github.com/DHY0627/videos/releases)。

这里放的是「能重建出那期视频的全部代码」。

Ep01 是纯原生 HTML + CSS + JavaScript，没有框架、没有构建工具、没有 npm 依赖，
双击 `index.html` 就能看。

从 Ep02 开始换了路线：画面不再手写 HTML，改用 [DrawAI](https://github.com/DHY0627/drawai-canvas)
画布上的镜头卡生成 React 场景（Remotion 风格），再逐帧渲染。源码在各期对应的项目仓库里，
这里只留成片和每期的说明。

---

## 每一期

| 期号 | 标题 | 时长 | 源码 | 成片 |
| --- | --- | --- | --- | --- |
| Ep01 | 账号自我介绍 | 2:00 | [Ep01_杂食鲸鱼](Ep01_杂食鲸鱼/) | [下载](https://github.com/DHY0627/videos/releases/download/ep01/Ep01_1080p60.mp4) |
| Ep02 | 8 个字符，写出一个能编译自己的编译器 | 2:27 | [brainfuck-compiler](https://github.com/DHY0627/brainfuck-compiler) | [下载](https://github.com/DHY0627/videos/releases/download/ep02/Ep02_brainfuck_1080p30.mp4) |
| Ep03 | 让 AI 写乐谱 | 1:51 | [dsh-musicai](https://github.com/DHY0627/dsh-musicai) | [下载](https://github.com/DHY0627/videos/releases/download/ep03/Ep03_musicai_1080p30.mp4) |

每一期的封面、简介、评论区资料卡都附在对应 Release 的 Assets 里。

---

## 为什么用网页做视频

画面全部由 `requestAnimationFrame` 里的 JavaScript 逐帧计算，而不是用剪辑软件摆关键帧。

这样做的好处是：**视频变成了一段可以 `git diff` 的代码**。改一句台词、改一个颜色、
改一个场景顺序，都能被版本管理、被审查、被别人复现。想做第二期时，
直接复制上一期的目录，换掉 `script.md` 和场景渲染函数就行。

代价是动画不能用 CSS `@keyframes`（逐帧渲染时会被虚拟时钟打断），
所有补间都得手写在 JS 里。这一点在选择这条路线时就已经接受。

---

## 目录结构

```
.
├── Ep01_杂食鲸鱼/              某一期的完整源码
│   ├── index.html              入口（双击即可播放）
│   ├── css/style.css           全部样式与配色变量
│   ├── js/
│   │   ├── timeline.js         时长与字幕的唯一真源
│   │   ├── scenes.js           六个场景的逐帧渲染器
│   │   └── outro.js            公用结尾组件（本期的副本）
│   ├── subtitles/subtitles.json  硬字幕数据
│   ├── script.md               分镜脚本（先写它，再写代码）
│   └── README.md               本期的详细说明
└── resource/
    └── outro/                  公用结尾组件母版
        ├── outro.js
        └── outro-preview.html  单独预览页
```

`resource/outro/outro.js` 是母版，各期目录里的 `js/outro.js` 是副本。
这么做是因为逐帧渲染工具会把页面所在目录当作站点根，不允许用 `../` 引用外部文件。

---

## 怎么跑

**看**：双击 `Ep01_杂食鲸鱼/index.html`。会自动播放，空格暂停，`R` 重播，
`?t=42.5` 跳到指定秒，`?once=1` 只播一次。

**改**：

1. 先改 `script.md` 的分镜表，把时长算出来（规则见那一期 README）；
2. 再同步 `js/timeline.js`、`subtitles/subtitles.json`、`index.html` 的 `data-cf-duration`；
3. 最后才改 `js/scenes.js`。

顺序不能反。先把时长锁死再写动画，否则每改一句台词都要重排全片。

---

## 导出成片

用任意一个「注入虚拟时钟 + 逐帧截图 + FFmpeg 编码」的工具都行，
本项目用的是 Chromaframe。关键点只有三个：

1. 页面会检测 `window.__cf`，存在时**不自动播放**，交给宿主逐帧拨时间；
2. 所有动画都在 rAF 里读 `performance.now()` 写行内 style，`seek(t)` 是纯函数；
3. 渲染时**把日志重定向到文件**，不要接管道——日志量大时管道会阻塞子进程。

具体命令与三个踩过的坑写在 [Ep01 的 README](Ep01_杂食鲸鱼/README.md) 里。

---

## 素材与版权

仓库里**不含**任何音频、字体、图片素材。每一期的 README 里列了它需要哪些文件、
放了什么位置、各自是什么用途。想完整重建成片，需要自己准备对应的素材。

成片视频在 [Releases](https://github.com/DHY0627/videos/releases) 下载。
