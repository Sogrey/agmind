# agmind 开发交接文档（DEV-STATUS）

> **新对话/新智能体接手入口：先读本文，再按需深入。**
> 更新约定：每次发版或阶段性收尾后更新本文（对话开场那句"先读 DEV-STATUS.md"就指它）。
> 历史能力账与每版细节见 [docs/status.md](docs/status.md)；
> 规划与打包待办见 [docs/roadmap.md](docs/roadmap.md)。

## 一句话现状（2026-12-19 凌晨 · v0.10.0 已发：模型元数据 + OpenClaw 一键迁移）

零依赖命令行编程智能体。**v0.10.0 已发（2026-12-19 凌晨）**：main/dev/tag 推齐、
CI 三 workflow 全绿、PyPI 0.10.0 上线（uvx 真装验证通过）、Release 三件产物挂齐。
内容：**模型元数据**（内置经典规格表 + config.model_meta 字段级覆盖 + 预算
自适应 + /cost 计价 + status 溯源，雷达上下文路由 8.5 → 9.0）与 **OpenClaw
一键迁移**（--import-openclaw：JSON5 解析/双协议映射/model_meta 联动/env 探测/
合并备份；--auth-choice 兼容；按公开文档口径实现待真样例校验）。
**真机验证待办（三版一并验）**：① v0.8.2 状态栏缩放自愈（Ctrl+滚轮）至今未回报；
② v0.9.0 task(parallel) + merge_worktree + 彩色 diff 观感；③ v0.10.0 /model status
元数据行、预算自适应（小窗口模型）、/cost 计价、--import-openclaw 真实样例。
**近期发布线**：v0.8.2（稳定性）→ v0.9.0（可写子代理 + worktree 并行 + diff 着色）→
**v0.10.0（模型元数据 + OpenClaw 迁移，已上线）**。radar 八维中七维 9.0+。
**2026-12-19 真机反馈批次（本地攒批，未发版）**：① 大上下文下首字空档无提示像假死
→ 新增「等待模型响应… X.Xs」计时转圈（loop.wait_begin/wait_end，首字到达即撤）；
② 静默思考收尾叠印字「思思考考 / 8 字字」→ 转圈行/摘要行不再用 \x1b[K，改按
上一帧 display_width 补空格擦尾；③ 空闲拖窗口后输入框以下被裁、晃鼠标不恢复 →
读键等待带 250ms 超时，超时做几何心跳（重设滚动区+重绘状态栏+按新宽度重画输入框）；
测试 543 → 554。待真机复验。**同日追加**：④ 粘贴多行内容（如 JSON 报文）在
第一个换行处被当成回车自动提交、消息截断 → 粘贴体里的回车一律当换行（Windows
看队列后续按键判粘贴；POSIX 启用括号粘贴模式 \x1b[?2004h），测试 554 → 556。

## 仓库与运行

- 本地：`F:\AIWork\CursorAgent的任务编排\mini-agent`（**目录名未改**，内容与远端均已是 agmind；要不要连目录一起改名待用户定）
- 远程：github.com/Sogrey/agmind（main 稳定 + dev 工作分支，tag 至 v0.10.0；旧 MiniAgent 地址 301 保留）
- 质量基线：556 离线用例全绿；CI（GitHub Actions）main/dev 双绿
- 语言：Python 3.10+，**零第三方依赖**（运行不需要，开发建议有 ruff、可选 mypy）
- 跑测试：`python -X utf8 -m unittest discover -s tests`（Windows 下加 -X utf8 防编码抖动）
- 跑起来：`python -m agmind -C <工作区>`；首次配置 `python -m agmind --init`
  （选厂商 → 填 Key → 拉模型清单，写用户级 `~/.agmind/config.json`，任意目录可启动）；
  临时切厂商/模型：`--provider <id>`、`-m <模型>`、`--list-models`；项目配置仍是工作区
  `config.json`，样例 `config.example.json`
- 评测（需真实 API）：`python -m evals.run`

## 提交与发版规则（接手必读）

### 分支与提交

- **dev 是日常分支，main 只收发版合并**；**dev 提交先在本地攒批，不逐笔推送远端**
  （2026-12-13 用户定：告别"提交即 push"，改为发版时统一推；远端 dev 暂时落后
  是正常状态，不是事故）
- **发版时一次推齐**：`git checkout main && git merge dev && git push origin main --tags
  && git checkout dev && git push origin dev`——main、tags、dev 同批到位，不许漏
- 用户明确要求中途推送时再推；否则默认"本地攒着，发版再说"
- **Conventional Commits**：`feat(scope)` / `fix(scope)` / `test(scope)` / `docs` / `refactor` 等
- **语义分组提交**：实现一笔、测试一笔、文档一笔（同一功能拆开提交，不混装）；
  参考近期节奏：`feat(mcp): /mcp 斜杠命令…` + `test(mcp): …四组用例`
- 提交信息写"做了什么 + 为什么"，踩坑修复要把根因写进提交信息（见 48aeadb mypy 范例）
- Windows 下含中文引号的提交信息用 `git commit -F 文件` 传，避免 PowerShell 转义损坏

### 发版 SOP（每次发版完整走一遍）

1. 版本号**两处同步**（v0.8.2 起 pyproject 已 dynamic 化，从 __init__.py 动态取）：
   `agmind/__init__.py` 的 `__version__` + `agmind/mcp.py` 的 `CLIENT_INFO.version`
   （历史上漏过两次，别信任单处）
2. docs 三件套同步：README.md（badge 数字 + 更新日志新增段）、docs/status.md
   （基准版本头部 + 已交付段 + 质量基线数字）、docs/roadmap.md（里程碑表加行）
3. README 更新日志先写中文版；英文版 README.en.md 只同步当版新增段，不回译历史
4. 全量测试跑绿再动版本号
5. `git commit -m "docs: vX.Y.Z 发版 —— <一句话>"` + `git tag vX.Y.Z`（dev 上打）
6. `git checkout main && git merge dev && git push origin main --tags && git checkout dev && git push origin dev`
   ——**main --tags 与 dev 必须同一次推齐，两边一个都不许漏**（本地攒的提交在此刻
   才上远端；这是常规发版的唯一推送窗口）
7. 发版后真机冒烟（python -m agmind 跑一圈核心路径）
8. **纯文档改动不发版**：只有 docs/README 变更时攒着，随下个功能版一起走

### 测试纪律

- 每个功能配测试，数量宁多勿少；全量必须绿才算完成
- ruff 检查改动文件；**存量 lint 警告不修**（如 test_tui.py 的 E741），只保证新增行干净
- 真机交互路径（input() y/n 确认等）无法离线单测的，走屏幕模拟器测试或真机冒烟，不强造

## 近五版发版史（打磨期的节奏参考）

| 版本 | 内容 | 来源 |
| --- | --- | --- |
| v0.10.0（已发） | 模型元数据（内置经典表 + config.model_meta 覆盖 + 预算自适应 + /cost 计价 + status 溯源）+ OpenClaw 一键迁移（--import-openclaw：JSON5 解析/字段映射/env 探测/合并备份，--auth-choice 接收忽略）；测试 509 → 543，雷达上下文路由 8.5 → 9.0 | roadmap 模型元数据与 OpenClaw 待办双清（导入按公开文档口径，待真机样例校验） |
| v0.9.0（已发） | 可写子代理 + worktree 并行 + diff 着色视图：write 角色（副本沙箱内写/跑测试）+ parallel 数组（每任务一副本、线程池并发）+ merge_worktree（检查点合并、git diff 冲突判定不自动 rebase、需用户审批）+ edit/write 彩色 diff（meta 仅进展示层零膨胀）与 ```diff 围栏着色；测试 475 → 509，雷达状态隔离与终端交互双 8.5 → 9.0 | roadmap 二期定稿方案 + radar 终端交互失分点 |
| v0.8.2 | 状态栏几何哨兵三路兑底（终端缩放 DECSTBM 失步自愈）+ pyproject 版本 dynamic 化（三处制→两处制）；测试 470 → 475 | 真机反馈（稳定性收官） |
| v0.8.1 | 品牌定稿与安装渠道：Slogan/读音词源/前身说明进 README 双版；PyPI 页英文换装；安装段切 pip install agmind；纯文档版 | 品牌收官 |
| v0.8.0 | 全量改名 agmind：发行名/仓库/模块/命令/数据目录五位一体；55 文件（git rename 保留历史），旧 ~/.mini-agent 只读回退；Trusted Publishing 双站重配；测试 470 全绿 | 品牌统一（三轮撞名战史后落定） |
| v0.7.0 | 发行基建：发行名 codemist 定稿（三轮 norm 拦截后全量预检落定）+ 元数据 + 发版流水线五坑磨合成型；PyPI 首发上架 | PyPI B 阶段 |

**打磨期工作流**：真机用 → 发现别扭 → 截图反馈 → 修复 + 测试 → 单独一笔提交（本地）→
攒若干笔或用户要求时发版、届时统一推送。v0.6.2-06 五版两天内完成，均为此模式。
发版工具已是半自动：`python -X utf8 tools/release.py --check / --bump X.Y.Z / --tag / --push`
（四件套文档仍由模型写）。

## 重要设计决策（改动前先看，别推翻）

1. **零依赖是不变宪法**——任何"引入一个库就方便了"的提议默认拒绝
2. **本地能干的事不发模型猜**——CLI 参数类输入（--resume）在聊天框就地拦截
   （v0.6.4 教训：模型找会话文件连环申请 shell 权限空转）
3. 子代理默认只读 + 禁 shell + 禁网络 + 禁套娃，定位上下文保护阀不是执行器；
   **例外是 write 角色**（v0.9.0）：沙箱锁在 git worktree 副本内（写类 + shell 可用，
   但仍禁网络/禁套娃/高危拒批），合并回主工作区必须经 merge_worktree 且需用户审批——
   对主工作区而言子代理仍然是「只读 + 显式合并」，边界只是从文件系统移到了 diff 层
4. MCP 默认逐次确认；子代理不接 MCP/插件生态面
5. 提示文案即接口——启动提示里的任何参数形态都可能被用户照敲进输入框，
   写文案时要预设这种情况（/--resume 的四形态识别就是这么来的）
6. 二次确认惯例：破坏性切换/回滚用 `input("确认…？[y]是 / [n]否：")`，
   回车默认确认；CLI 显式传参路径不需要确认
7. **配置按字段合并、用户级打底**（打包 A 阶段）：用户级 `~/.agmind/config.json`
   低于工作区 `config.json`，但高于旧 `.agent` 回退；`--config` 显式路径不叠加
   （所见即所得）；用户级目录与用户级技能同根，别再造第二个近义目录
8. **厂商配置三原则**（v0.6.6）：① 预设只是兑底——`providers` 数组里同 id 条目可全量覆盖预设
   base_url/模型；② 顶层显式字段优先于厂商条目（老配置不动也能跑），但 `--provider` /
   `/provider` 是显式选择，压过顶层；③ key 解析 块 > 厂商专属 env > 通用 env，
   跨厂商切换解析不到就清空（防拿旧厂 key 打新厂），同厂商/同端点则沿用现有
9. **模型元数据数据源**（v0.10.0）：内置表只收高置信经典规格、**刻意不收价格**（时效性
   太强，内置价目会误导）；config.model_meta 是主渠道（字段级覆盖 + 前缀* 通配）；
   端点探测不做（OpenAI 兼容端点普遍不给规格）；预算推导只收缩不扩张、只在用户
   未显式配置时生效——三原则都是为了“数字可信、行为可预期”

## 已知坑（踩过的，别再踩）

- **pyc 同秒陷阱（CI 炸、本地全绿）**：CPython 的 pyc 失效检查只用秒级 mtime + size。
  假 LLM 毫秒级循环里「写坏测试 → discover 写 pyc → 同秒改写且文件长度不变 → 再 discover
  读陈旧 pyc」会稳定失败；Windows 子进程启动慢跨秒蒙混过关，Linux CI 快机器稳定复现
  （v0.6.10 根因）。写「写文件 → 钩子跑测试」类用例时注入 PYTHONDONTWRITEBYTECODE=1；
  两处 FakeLLM 脚本耗尽已改为抛带步数与最后一条消息的 AssertionError
- **mypy 增量缓存陈旧命中**：两次写入字节数相同时，(mtime, size) 快速信任路径可能
  命中旧缓存（测试里已用拨后 mtime 免疫；真机场景触发条件极苛可忽略）
- **Windows 编码**：Python 直跑不加 -X utf8 时测试输出可能乱码甚至偶发干扰断言；
  脚本一律 `python -X utf8`；PowerShell 里 grep/tail 不可用，用 Select-String/Select-Object
- **_render 类方法插入位置**：在渲染函数中间插新方法会把尾部 return 挤成死代码
  （editor.py 踩过，TypeError 而非语法错误，测试当场抓住）
- **pyproject.toml 改版本**用 PowerShell -replace 全量替换，别手编（BOM 会咬人）
- **测试碰用户级配置**：`Config.load` 不传 `user_home` 会读真机 `~/.agmind/config.json`，
  断言会被本机配置污染；单测一律注入临时 home（既有用例已固化）
- **默认 Stop 钩子在本仓库恒超时放行**：tests/ 存在 → 默认钩子注入全量测试拦截，
  但 418 例要跑 ~36s，超过钩子 30s 超时上限 → 每次发版收尾都打印
  「钩子超时（30s，已按放行处理）」（真机 2026-12-15 观察）。别把它当验证保障，
  重要改动自己跑全量；想让它真拦就得把钩子超时调大或换增量测试命令
- **状态栏两坑（2026-12-16 真机）**：① editor 的输出钩子必须是附加行为——
  写成"有 hook 就只调 hook"会把输入框绘制整个吞掉（模型还能正常对话，
  极难察觉）；② DECSC/DECRC 是单槽位 + conhost/WT 在 DECSTBM 后光标归位
  (1,1)：嵌套 save/restore 会互相覆盖，滚动区相关代码一律内联序列、不嵌套。
  ③ 追加：editor 擦除必须**有界**（按上一帧高度逐行清）——用 \x1b[J 擦到底
  会波及状态栏，靠每键重绘补会在终端面板产生叠印残影（4b874a4 修复）；
  ④ **光标停在滚动区外时进入输入循环**（2026-12-17 真机）：屏幕已满时启动
  （上次退出残留 + banner 把光标顶到最底行），DECSC/DECRC 原位恢复会把输入框
  画到状态栏上，且区外 LF 不滚屏、框体被底缘压扁叠印在同一行；空回车后看
  着"复活"，但上方 /help 与 resume 提示两行已被后续擦除吞掉。修复：enable
  时用 GetConsoleScreenBufferInfo 查光标可见行，≥行数就不做原位恢复，改拉到
  区内最后一行行首 + LF 滚一行（真机 A/B 探针验证：旧序列压栏 / 新序列存活）。
  两个附带坑：**部分 Python 版本的 ctypes.wintypes 把 COORD/SMALL_RECT 收成
  私有名 _COORD**——自带结构体定义才稳，别依赖 wintypes；真机探针必须先
  theme.enable_vt()，否则传统 conhost 把转义序列当文本回显，探针结果全错；
  旁注：这次自己又踩了一遍 pyc 同秒陷阱（改完同秒跑测试读陈旧 pyc 假失败），
  -B 才定位——坑是真坑
- **用例依赖真实终端尺寸（2026-12-17 撞上，v0.6.15 收尾）**：状态栏断言按 24 行
  硬编码（1;23r、24;1H、23;1H），而 shutil.get_terminal_size 在真终端返回实际
  高度（40 行窗口两条用例全红）、带 LINES 环境变量的伪终端同理；管道/脚本侧跑
  退回 fallback 24 恰好掩盖——「本地全绿、用户真机全红」与 pyc 同秒陷阱同款的
  环境依赖盲区。修复：StatusBarTests.setUp 全组 mock shutil.get_terminal_size 钉死
  80×24；规矩：写终端尺寸敏感的用例，一律 setUp 钉死尺寸，不看真机窗口脸色。
  附带发现：test_tui.py 的 if __name__ == "__main__" 曾被插在 StatusBarTests 类
  定义之前——直跑该文件时其后两组用例（状态栏 / 编辑器钩子）整体漏跑且零提示
  （unittest discover 不受影响，CI 一直是绿的才没暴露）；已移回文件末尾。
  教训：往测试文件里插代码别顺手落在 if __name__ 块旁边，插完直跑一次全文件核对用例数
- **粘贴体里的回车会截断消息（2026-12-28 真机）**：多行粘贴的回车被当「发送」，
  JSON 粘到第一个换行就提交、只剩「……返回：{」。三条读键路径分别修：Windows
  原始事件/msvcrt 看「回车后面是否还排着按键」（PeekConsoleInputW 探队头，只认
  KeyDown，否则动鼠标会误判粘贴）——粘贴是整批进缓冲的，敲回车时队列必空；
  POSIX 启用括号粘贴模式（\x1b[?2004h），200~/201~ 标记内回车一律换行。附带坑：
  POSIX 转义序列解析原来是贪婪读满 8 字节，粘贴标记后面紧跟粘贴体，必须改成
  前缀感知（能延伸才再读），否则会把粘贴体头几个字节吃掉。已知取舍：Windows
  路径下粘贴末尾带换行会立即提交（内容完整，可接受）；粘超长文本中间任意停顿
  后再按一次回车即发送
- **\x1b[K 不清 CJK 宽字符（2026-12-19 真机）**：思考收尾后出现「✻ 思思考考
  2.2s · 8 字字」——画面上每个双宽字都像叠了两遍，用户直觉是「清理行没清干净」。
  `\r` + `\x1b[K` 原地重写时，VS Code/xterm.js 对宽字符的行尾擦除只认半边（EL 的
  宽字符语义各家不一致），上一帧残字与新帧叠在一起。规矩：**凡是要原地重写的行
  （转圈帧、思考摘要），一律 `\r` + 新内容 + 按上一帧 display_width 补空格擦尾，
  不用 EL**（tui.Console._spin_frame/_spin_end）；另：思考正文里的裸 `\r` 会退回
  行首盖字，流式写出前先剔（reasoning 的 verbose 路径）
- **空闲时没有几何心跳（2026-12-19 真机）**：拖窗口改高度后，输入框以下（驻底状态栏
  所在行）被裁掉，晃鼠标不恢复，只有回车（submit→重绘）才恢复——因为空闲等按键时
  没有任何代码去看终端尺寸，且 conhost/VS Code 终端不会给 Python 送 SIGWINCH。
  修法：读键等待带 250ms 超时（Windows 用 WaitForSingleObject，POSIX 用 select），
  超时即 `editor._on_idle_tick` 比对 (rows, cols)；变了就 relayout + resize_hook
  （cli 重设滚动区并重绘状态栏）+ redraw。别把 resize 处理只挂在 spinner 心跳上——
  那只在模型回合里活着，用户空闲敲键盘时恰恰最需要
- **git worktree 三坑（v0.9.0 开发实测）**：① 并发 `git worktree add` 会争 admin
  目录锁——建副本必须串行（并行段只跑子代理循环）；② Windows autocrlf 下工作区
  CRLF 与 `git show HEAD:` 取出的 LF 字节必不相等，冲突判定若拿原始字节比对会全线
  假冲突，必须用 `git diff --quiet HEAD -- <rel>`（git 自带 eol 归一）；③ git 仓库进
  TemporaryDirectory 后 .git/objects 只读文件让 cleanup 在 Windows 炸 WinError 145，
  测试清洁器要 chmod 重试（tests/test_parallel.py 的 GitTempDir）；连带教训：测试仓库
  显式 `core.autocrlf=false`，不让用例行为随用户全局 git 配置漂移

## 当前待办快照

- **v0.10.0 已发（2026-12-19 凌晨）**：模型元数据 + OpenClaw 迁移上线（CI 三绿、
  PyPI 0.10.0、Release 三件产物、uvx 真装验证）；发版后补一笔 DEV-STATUS
  口径升级（纯文档本地攒批随下版走）
- **真机验证窗口（三版一并验，pip install -U agmind 即可）**：① v0.8.2 状态栏
  缩放自愈（至今未回报）；② v0.9.0 task(parallel) + merge_worktree + 彩色 diff；
  ③ v0.10.0：/model status 元数据溯源、小窗口模型预算自适应、/cost 计价、
  --import-openclaw 有真实 openclaw.json 的话跑一次对照字段口径
- **2026-12-19 真机反馈批次（本地已攒，待复验后再随下版走）**：① 首字空档的
  「等待模型响应… X.Xs」；② 静默思考摘要行不再叠印（/think off 下连发几轮看
  「✻ 思考」行）；③ 空闲拖窗口改高度/宽度后，输入框与驻底状态栏在 0.25s 内自愈
  （不用敲回车）；④ 粘贴多行文本（JSON/报文/代码）不再截断提交，粘贴完回车发送
- **OpenClaw 导入实现口径待校验**：按官方公开文档构造 fixture，尚未见过真实
  openclaw.json；真机迁移后如遇字段不符，以报告提示为准修 openclaw.py
- **PyPI 三包现状**：agmind（正统，0.10.0+）、codemist（v0.7.0 历史发行保留不再
  更新）、miniagent（他人 Flask 包，无关联）
- **下一步候选**：① 按真机反馈继续攒批；② 本地工作区目录要不要改名 agmind
  待用户定；③ roadmap 长尾（评测/工具新题、Scoop/Winget 分发缓做）

## 接手新对话的推荐开场

```
读 DEV-STATUS.md 了解项目现状与规则，然后 <本次任务描述>
```

> AI生成


