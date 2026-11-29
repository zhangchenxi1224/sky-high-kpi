# Don't Collapse, MY GPA!

校园像素风单命无尽堆叠游戏。在倒计时内松开摇摆的吊钩，把课业、科研、竞赛、志愿与实践叠成一座大学天际线；面对诱惑砖，选择接住它的收益与代价，或直接跳过。

**[立即试玩 · 公开免登录](https://sky-high-kpi-merged-20261127.nevilleatkinson25.chatgpt.site/)** · **[构建与试玩包](https://github.com/zhangchenxi1224/sky-high-kpi/actions/workflows/ci.yml?query=branch%3Amain)** · **[当前规则与配比](docs/balance-experiment-20261128.md)** · **[验收记录](ACCEPTANCE.md)**

支持手机竖屏与电脑横屏。React 管理界面，Canvas 绘制游戏，TypeScript 状态机处理规则；纯前端运行，无后端、账号系统或追踪脚本。

## 当前版本

当前规则版本为 **2026.11.9**，**配比 B 与六种诱惑效果已正式启用**。README 更新于 2026-11-30。

- 开局开放全部五维类别，前 8 个目标层最多连续出现两块课业砖；后期提高 GPA 来源占比。
- 诱惑分为增益、交换、技巧挑战和减益，接取前显示效果；出现后至少间隔 3 投，跳过同样触发冷却。
- 基础 DDL 为 6 秒；吊车摆速与摆幅随高度增长，诱惑不再回退高度难度。保留上一轮摆速 +8%、摆幅 +6% 的调整。
- 金色英文艺术字首页、黄色像素溶解转场、两行五维 HUD、框外纵排 Buff、右上倾斜 COMBO，以及建筑后方的弹幕。
- 保留楼体摇晃、黄蓝漫画结算卡、20 种人格称号、4 种社交属性与会记住本地表现的小鸟。
- 新版成绩独立排名，旧成绩归档保留，人格图鉴继承已有解锁。

## 试玩与操作

打开[公开试玩链接](https://sky-high-kpi-merged-20261127.nevilleatkinson25.chatgpt.site/)，点击「开始游戏」。不需要登录 ChatGPT 或 GitHub。

| 操作 | 手机 / 鼠标 | 键盘 |
| --- | --- | --- |
| 松钩下落 | 点击游戏画面或「点击松钩」 | `Space` |
| 跳过当前诱惑砖 | 点击「跳过诱惑」 | `S` |
| 暂停 / 继续 | 右上角「暂停」或暂停菜单 | `Esc` |
| 查看五维账本、玩法、成绩榜与校园设置 | 右上角「校区」 | — |

切到后台会自动暂停，返回后手动继续。音乐和特效每次打开页面默认开启；若浏览器拦截有声自动播放，首次点击页面或开始游戏后播放。背景音乐循环播放，暂停及切后台时停止，继续游戏时续播。

## 玩法规则

每投基础操作时间为 **6 秒**，倒计时结束会自动松钩；夜宵补给只将下一投延长到 **7 秒**。落空一次即结束，没有强制毕业终点。

判定按砖块中心与下层中心的水平偏移计算：

| 判定 | 偏移占砖宽 | 结果 |
| --- | --- | --- |
| PERFECT | 普通砖 ≤ 6%；志愿砖 ≤ 12% | 完美落稳，增加连击 |
| SUCCESS | 超出完美范围、但 ≤ 50% | 普通落稳，连击清零 |
| MISS | > 50% | 本局结束 |

课业 PERFECT 增加 2 级连击，其他砖增加 1 级。完美落稳时，正向 KPI 收益倍率为 `1 + min(combo, 10) × 0.1`，最高 ×2；先增加本次连击，再计算奖励。砖块保持完整宽度与真实落点，完美吸附最多修正 2 个世界单位。

```text
综测 = round(楼层 × 10 + GPA × 100 + 科研 × 30
             + 竞赛 × 15 + 志愿时长 × 5 + 实践 × 20)
```

GPA 范围为 0～4。科研、竞赛与实践使用原始属性值计分，志愿按小时计分。

### 砖块与状态

下表为基础收益，正向 KPI 再按适用的连击与实践加成结算；诱惑的技巧奖励另按下一节规则处理。

| 类别 | 收益与效果 |
| --- | --- |
| 课业 | GPA +0.20 / +0.23 / +0.26；PERFECT 共增加 2 级连击 |
| 科研 | 基础科研 +1 / +2 / +3；普通落稳拿 70%，完美拿全额；下一投摆速 +12% |
| 竞赛 | 竞赛 +4 / +6；落点偏移超过砖宽 25% 时，下一投摆幅 +15% |
| 志愿 | 志愿 +2h / +4h；完美窗口扩大至 12% |
| 实践 | 实践 +1 / +2 / +3；随后两块落稳砖的正向 KPI 收益 +25% |
| 冰美式 | 未来 5 秒摆速 −45%，暂停时冻结计时 |
| 邪修秘籍 | GPA +0.10；随后三投摆幅 −30% |
| 体测 | 第 4 个目标层起固定 4%；竞赛与志愿合计 ≥ 30 则达标，否则随后 1～3 投摆速与摆幅 +15%；无额外 KPI 奖励 |
| 诱惑 | 6 种不同效果，接取前可预览，均可免费跳过 |

按“投”生效的状态在重新挂砖时消耗，跳过也计为一投；实践加成按落稳砖消耗，跳过不消耗。Buff / Debuff 始终位于左上五维栏下方，纵向排列，无状态时隐藏。

### 六种诱惑

“内部权重”指 GPA ≥ 0.30 时，已经抽到诱惑之后的类型占比，**不是全部砖块的出现率**。

| 类型 | 内部权重 | 接住后的效果 |
| --- | ---: | --- |
| 爱你老己 | 25% | 下一投摆幅 −15%，无额外扣分 |
| 夜宵补给 | 15% | 下一投 DDL +1 秒，变为 7 秒，无额外扣分 |
| 先看两集红果 | 20% | 本投 GPA −0.10，换取下一投摆速 −20% |
| 三角洲跑刀 | 15% | PERFECT：实践 +2；普通 SUCCESS：GPA −0.10 |
| 赢一把王者就睡 | 15% | PERFECT：竞赛 +3；普通 SUCCESS：下一投摆速 +15% |
| 康神开播了 | 10% | 下一投摆幅 +15%；正常落稳仍增加楼层 |

所有诱惑 MISS 均正常结束本局。跑刀的实践 +2、王者的竞赛 +3 是固定奖励，不乘连击或实践加成。同型临时状态不叠加强度；合并其他状态后，摆速限制为当前高度基础值的 **55%～135%**，摆幅为 **70%～135%**，高度难度继续增长。

### 出砖配比 B

这里的楼层是**即将放置的目标层**：界面 0F 时抽第 1 层。下表为普通压力、GPA ≥ 0.30，且未触发诱惑冷却或开局课业保护时的基础概率。

| 类别 | 第 1～3 层 | 第 8 层 | 第 20 层 | 第 35 层及以后 |
| --- | ---: | ---: | ---: | ---: |
| 课业 / GPA | 40% | 38% | 40% | 38% |
| 科研 | 12% | 12% | 14% | 15% |
| 竞赛 | 10% | 10% | 11% | 13% |
| 志愿 | 22% | 17% | 12% | 10% |
| 实践 | 16% | 12% | 10% | 10% |
| 冰美式 | 0% | 4% | 4% | 4% |
| 邪修秘籍 | 0% | 2% | 3% | 3% |
| 诱惑 | 0% | 1% | 2% | 3% |
| 体测 | 0% | 4% | 4% | 4% |
| **合计** | **100%** | **100%** | **100%** | **100%** |

锚点之间平滑插值，第 4 个目标层起预留体测的固定 4%。第 35 层起，课业与秘籍合计基础概率为 **41%**；随机抽取不保证固定间隔出现 GPA 砖。

- **开局防重复**：前 8 个目标层连续抽到两块课业后，下一块暂时排除课业，将份额分给其他正向类别；第 9 层起解除。
- **诱惑防连出**：出现后至少间隔 3 投，接受与跳过均触发冷却。高压时诱惑概率乘 1.5，最高 4.5%。
- **低 GPA 保护**：GPA < 0.30 时不出现红果与跑刀，两者原有份额归还正向类别，其他诱惑不增权；例如高层普通压力下，诱惑概率从 3% 降至 1.95%。体测仍为 4%。

公式与参数见 [rules.ts](src/game/rules.ts)、[temptations.ts](src/game/temptations.ts)。设计过程与历史抽样结果见[配比 B 文档](docs/balance-experiment-20261128.md)；其中真人 A/B 试验尚未执行，抽样结果不等于玩家胜率。

## 画面、结算与小鸟

- **首页**：沿用校园天际线、施工地基与小鸟，英文像素艺术字配金色开始按钮；不显示 BEST 行或功能标签。开始时播放 800ms 黄色像素溶解；关闭特效或使用系统减少动态设置时缩短为 160ms。
- **局内**：两行 HUD 保留学士帽与四维图标，手机竖屏压缩状态栏与操作区。金色吊臂随摆动旋转并连接屏幕边缘，楼体保留搭偏后的回弹与余晃。弹幕绘制在建筑后方。
- **连击**：右上天空倾斜显示 COMBO，480ms 爆发后保留 42% 半透明驻留；再次 PERFECT 原位累加，普通落稳或落空时碎裂退场。×4 升级火花，×7 进入 FEVER。
- **结算**：保留黄蓝漫画成绩卡，展示真实塔形、五维雷达图、称号、社交属性、二维码与小鸟，可导出 1080×1080 PNG。
- **陪伴**：首页小鸟默认安静；结算后选择「回首页喂小鸟」打开对话。结算短句根据本地人格解锁、破纪录、接近纪录或本局表现生成，每条最多 10 字，结算画面与导出图片使用同一条台词。

局内字体使用本地像素字体子集，构建前检查源码文案覆盖，避免「跳过诱惑」等文字缺字。音乐、字体和图片均包含在离线包内。

## 本地成绩与存档

所有成绩和小鸟数据保存在当前浏览器，不提供跨设备同步或在线排行榜。

| 存储键 | 内容 |
| --- | --- |
| `sky-high-kpi-v1` | 当前规则前十成绩、累计局数、最高分与最高层、已解锁人格、旧版成绩与统计存档、校园设置 |
| `sky-high-kpi-bird-v1` | 当日口粮与喂食记录；口粮上限 8 粒，按本地日期重置 |

配比 B 升级时，旧成绩移入独立存档，新版重新排名与比较最高纪录，已有的人格解锁保留。每局诱惑出现、接受、跳过、落地判定、实际扣分与奖励在本地统计，入榜局保存这些明细，无远程上报。固定演示不写入成绩、人格统计或口粮。清除网站数据会删除本地存档。

## 本地开发

使用 **Node.js 22**（见 [.nvmrc](.nvmrc)）与 npm：

```bash
git clone https://github.com/zhangchenxi1224/sky-high-kpi.git
cd sky-high-kpi
npm ci
npm run dev
```

开发地址为 `http://localhost:5178/`。开发服务器监听局域网；同一网络的手机可访问 `http://<电脑局域网 IP>:5178/`，需允许本机防火墙访问该端口。

| 命令 | 用途 |
| --- | --- |
| `npm run dev` | 启动开发服务器 |
| `npm test` | 运行规则、状态机、概率、存档、字体及界面反馈测试 |
| `npm run build` | 字体覆盖检查、TypeScript 检查，构建静态站到 `dist/` |
| `npm run preview` | 在 5178 端口预览已生成的生产构建 |
| `npm run delivery` | 从已有 `dist/` 生成离线 HTML、静态包及启动器 |
| `npm run assets:optimize` | 从保留的原始 PNG 重新生成无损 WebP |
| `npm run licenses` | 更新第三方许可证集合 |

固定演示入口：`http://localhost:5178/?mode=fixed&seed=20261125`，点击「自动演示全部砖块」；追加 `&demo=sway` 可演示搭偏与回稳。演示使用同一物理引擎与判定规则，但砖块顺序固定，不能用于验证随机配比。

当前发布验收记录为 **99 项测试通过**，包含六种诱惑、低 GPA 保护、冷却、7 秒 DDL、暂停、状态上下限与存档迁移。CI 对 `main` 推送和 PR 自动执行测试、构建与打包。浏览器已检查桌面与多个移动视口；手机真机与微信兼容性测试范围见 [ACCEPTANCE.md](ACCEPTANCE.md)。

## 构建、下载与部署

```bash
npm ci
npm test
npm run build
npm run delivery
```

生成的交付目录：

```text
delivery/
├── Dont-Collapse-MY-GPA-Offline.html  # 单文件离线游戏
├── 启动游戏.cmd                       # Windows 双击启动
├── web/                              # 可直接部署的静态站
├── README.md
├── ACCEPTANCE.md
└── THIRD_PARTY_NOTICES.md
```

离线玩可直接打开 HTML，Windows 也可运行启动器。网页部署上传 `dist/` 或 `delivery/web/` 的全部内容即可，不需要后端；分享时将托管访问权限设为公开。

从 [GitHub Actions](https://github.com/zhangchenxi1224/sky-high-kpi/actions/workflows/ci.yml?query=branch%3Amain) 选择最新成功的 `main` 构建，在 **Artifacts** 下载 `sky-high-kpi-playable`，产物保留 14 天。GitHub 可能要求登录才能下载 Actions 产物；直接试玩始终使用上方免登录公开链接。

[Releases](https://github.com/zhangchenxi1224/sky-high-kpi/releases) 目前保留 **2026-11-25 的历史 v1.0.0**，不包含当前配比 B 与后续界面更新。最新源码与交付包请以 `main` 和对应成功构建为准。`dist/`、`delivery/`、依赖与压缩包不提交到 Git。

仓库中的 `.openai/hosting.json` 保留原项目的 Sites 绑定，不代表当前合并试玩站的部署目标；部署到其他平台不需要它。更新现有公开试玩站时，应先确认正确的托管项目绑定。

## 源码导览

| 文件 / 目录 | 职责 |
| --- | --- |
| [src/game/rules.ts](src/game/rules.ts) | 概率、砖库、判定、收益、总分与称号条件 |
| [src/game/temptations.ts](src/game/temptations.ts) | 六种诱惑的权重、效果、预览与统计结构 |
| [src/game/engine.ts](src/game/engine.ts) | 120Hz 模拟、状态机、DDL、连击与 Buff 生命周期 |
| [src/game/hook.ts](src/game/hook.ts)、[crane.ts](src/game/crane.ts)、[tower-motion.ts](src/game/tower-motion.ts) | 吊车几何与比例、楼体摇晃 |
| [src/view/renderer.ts](src/view/renderer.ts)、[layout.ts](src/view/layout.ts) | Canvas 绘制、精灵缓存、画面层级与响应式布局 |
| [src/ui/](src/ui/) | 首页、HUD、像素图标、COMBO、转场、小鸟与结算交互 |
| [src/config/memePack.json](src/config/memePack.json) | 诱惑名称与皮肤、弹幕、称号、评语和小鸟短句 |
| [src/features/report.ts](src/features/report.ts)、[poster.ts](src/features/poster.ts) | 结算成绩卡与 PNG 导出 |
| [src/features/bird-ending.ts](src/features/bird-ending.ts)、[bird.ts](src/features/bird.ts) | 本地表现反馈、人格解锁、口粮与喂食 |
| [src/features/records.ts](src/features/records.ts)、[src/store.ts](src/store.ts) | 新旧成绩隔离、数据迁移与浏览器存储 |
| [src/features/audio.ts](src/features/audio.ts) | 本地 MP3 循环、播放恢复与 ZzFX 音效 |
| [public/assets/](public/assets/) | 楼块、小鸟、吊车、标题、像素字体与背景音乐 |
| [scripts/build-pixel-font.py](scripts/build-pixel-font.py) | UI 文案变化后的字体子集重建 |
| [tests/](tests/) | 自动化验收测试 |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | GitHub 测试、构建与试玩包产物 |

技术栈：React 19、TypeScript、Vite、Canvas 2D、Zustand、Tailwind CSS、ZzFX、qrcode。

## 文档与素材说明

- [配比 B：方案与实施](docs/balance-experiment-20261128.md)：当前配比、六种诱惑、历史模拟与后续真人试验建议。
- [验收记录](ACCEPTANCE.md)：当前发布检查及历史版本记录。
- [更新日志](CHANGELOG.md)：版本变化。
- [双版本合并说明](docs/merge-20261127.md)：test、main 与微信包的历史合并取舍。
- [原始游戏实验方案](docs/game-design.md)：设计背景；与新版不一致的规则以当前实现及配比 B 文档为准。
- [历史运行截图](docs/screenshots/)：早期横竖屏与成绩卡记录，部分 UI 和文案已更新，当前效果以在线试玩为准。

复用了 `iamkun/tower_game` 的绳端几何思路，并改写为 TypeScript；没有引入旧引擎、三命计分或统计脚本。第三方归属与许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)、[public/THIRD_PARTY_LICENSES.txt](public/THIRD_PARTY_LICENSES.txt) 与 [vendor/](vendor/)。

原始美术素材保留在 [art/](art/)。第三方软件的 MIT 等许可证不代表本项目全部美术、音乐或原创代码均按同一许可证授权；本仓库尚未另行指定统一开源许可证。
