# 圣诞树祝福页 · 可填名版

一个纯静态的 3D 粒子圣诞树祝福单页。打开后称呼处为空白（「致 ＿＿＿：」），收到的人**点击即可填上自己的名字**，浏览器标签页标题同步变成「致某某 · 圣诞节快乐」——一条链接就能发给所有人，每个人填自己的名字。

无需构建、无框架依赖。Three.js r160 与辉光后期模块已全部本地化，部署后不依赖 jsdelivr 等境外 CDN（书法字体走国内镜像 fonts.loli.net，离线时自动回退系统行楷/楷体）。

> **背景音乐**：本站同款曲目为 **《All I Want for Christmas Is You》- Mariah Carey**。仓库出于版权考虑不附带音频文件，页面会自动回退内置合成音乐；想用同款或自己的音乐，请自行下载后放入 `vendor/audio/`（详见下文「自定义」）。

## 在线效果

- 粒子圣诞树：9 条螺旋下垂树枝 + 内部体积填充 + 枝尖积雪 + 外层霜雪，约 8000 粒子构成真实树形
- 装饰：双层金色螺旋彩带、高光挂球、脉冲星芒树顶星、地面起伏雪堆、月亮与星空
- 双层雪花（远层细密慢飘 + 近层大朵快落）
- 后期：UnrealBloom 辉光 + ACES 色调映射 + 暗角
- 烟花：单击/轻点绽放，开场自动三发，此后每 6.5 秒一发（页面隐藏时暂停）
- 背景音乐：同款曲目《All I Want for Christmas Is You》- Mariah Carey（自行放置 `vendor/audio/music.mp3 / .ogg / .wav`，找到即循环播放）；都没有时回退内置八音盒版《Jingle Bells》（WebAudio 实时合成，零音频文件）。进入页面自动尝试播放，被浏览器拦截则首次点击后播放，左下角可开关
- 右下角署名「制作 · zhaogb」

## 交互

- 拖动旋转（俯仰 ±35°/45°）、鼠标悬停视差
- 缩放：滚轮 / 双指捏合 / 右下角 ＋－ 按钮（范围 12–38）
- 空闲 2.6 秒自动恢复缓转

## 填写与修改称呼

1. **点击页面上的「＿＿＿」**直接输入名字，失焦保存（存浏览器 localStorage，下次打开自动恢复），标签页标题实时跟随
2. **链接参数**（分享推荐）：`https://你的域名/?to=名字`，打开即预填
3. 名字留空时标题只显示「圣诞节快乐」

## 本地运行

项目使用 ES Modules，**直接双击 index.html 会被浏览器的 CORS 策略拦截**（看不到树），请任选其一：

```bash
# Python
python -m http.server 8080
# 或 Node
npx serve .
```

然后访问 `http://localhost:8080`。部署到 GitHub Pages / Vercel 等线上环境后无此限制。

## 部署方式（任选其一）

### GitHub Pages（推荐，与仓库同源）

仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，保存即可得到  
`https://<用户名>.github.io/<仓库名>/`。

命令行方式：

```bash
git init && git add -A && git commit -m "christmas tree"
gh repo create <仓库名> --public --source=. --push
gh api repos/{owner}/<仓库名>/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

### Vercel

```bash
npm i -g vercel && vercel --prod
```

或推送 GitHub 后在 vercel.com 导入仓库，`vercel.json` 已就位。

### Netlify

```bash
npm i -g netlify-cli && netlify deploy --prod --dir .
```

或官网拖拽上传整个文件夹，`netlify.toml` 已就位。

### 任意静态服务器

整个文件夹放进站点根目录即可（Nginx / 对象存储 / 宝塔），无服务端要求。

## 项目结构

```
├── index.html                  # 主页面（全部样式与逻辑）
├── vendor/
│   ├── three.module.js         # Three.js r160 本地副本
│   ├── postprocessing/         # 辉光后期模块（UnrealBloom 等）
│   ├── shaders/                # 后期所需 shader
│   ├── fonts/                  # 预留本地字体目录
│   └── audio/                  # 可选：music.mp3 / .ogg / .wav（见下方说明）
├── vercel.json                 # Vercel 部署配置
├── netlify.toml                # Netlify 部署配置
├── LICENSE
└── README.md
```

## 自定义

- **背景音乐**：页面自动查找 `vendor/audio/music.mp3`（或 `.ogg` / `.wav`），找到即循环播放，无需改代码。仓库默认不带音频，可自行准备：
  - 用自己的音乐：命名为 `music.mp3` 放入 `vendor/audio/` 即可
  - 想用作者同款：曲目为 **《All I Want for Christmas Is You》- Mariah Carey**，请自行搜索下载（该录音受版权保护，请仅作个人使用，勿再分发）
  - 什么都不放：自动回退内置八音盒版《Jingle Bells》（WebAudio 合成），功能完整
- **副标题文案**：改 `index.html` 中 `class="sub"` 一行
- **署名**：改 `index.html` 中 `id="credit"` 的文字
- **默认主题色 / 粒子密度**：搜索 `TREE_H`、`BRANCHES` 等常量按注释调整

## 版权说明

- 代码部分：MIT License，见 [LICENSE](./LICENSE)
- 仓库默认**不包含**任何音频文件（`.gitignore` 已排除 `vendor/audio/music.*`）；无音频时页面自动使用内置合成音乐，功能完整
- 字体：马善政楷书（Ma Shan Zheng）、Great Vibes 均为 SIL OFL 开源字体，经 fonts.loli.net 镜像加载

## 致谢

- [Three.js](https://threejs.org/) r160
- Google Fonts 开源字体项目
