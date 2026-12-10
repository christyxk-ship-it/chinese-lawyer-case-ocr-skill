# 发布说明

## 2026-12-08 维护记录

- 两条路线升级 pypdf 至 7.2.0、pypdfium2 至 5.15.2、reportlab 至 5.1.2。基础路线的 NumPy 升至 2.5.5，Paddle 路线保留 2.3.5。隔离环境的两轮回归均通过 16 项测试，包含合成扫描件 OCR；Paddle 路线另通过依赖安装预检。
- CodeQL 工作流的 init 与 analyze 同步升至 4.39.5。
- 已安装旧版 Tesseract 的用户建议升级到 5.5.5，该版修复 9 条安全公告。[Tesseract 发布说明](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
- Ghostscript 10.08.0 已修复 CVE-2026-110133、CVE-2026-112922 和 CVE-2026-125396。CVE-2026-101258 已有 Linux 发行版补丁，尚未确认 Homebrew 版本包含修复，仍只处理来源可信的案卷。[Artifex 修复清单](https://ghostscript.com/releases/cve/) · [Debian 安全跟踪](https://security-tracker.debian.org/tracker/CVE-2026-101258) · [Homebrew 配方](https://formulae.brew.sh/formula/ghostscript)

## v0.4.4

- 将两条路线的 `pypdf` 从 6.21.2 升级到 6.21.4：修复 10-30 新登记的 7 条高危公告（GHSA-5849-834g-hvw5、GHSA-cggf-277g-3q54、GHSA-mfr5-77xh-9j7h、GHSA-42gh-23hr-vphw、GHSA-4vqv-7265-gm2w、GHSA-62m5-6wh8-28x7、GHSA-x3rh-gjgm-fmqc，都是畸形 PDF 可让程序死循环、长时间运行或占用大内存），GitHub 安全公告库与 PyPI 漏洞库条数一致，后者对 6.21.4 不再登记任何漏洞。
- 将两条路线的 `pypdfium2` 从 5.13.0 升级到 5.14.0（底层 PDFium 从 7913 更新到 8076，并补上字节流读入长度校验），`reportlab` 从 5.0.1 升级到 5.1.0（含 5.0.2 起的安全修复；要求 Python 3.10 以上，本 skill 用 3.12/3.13，不受影响）。
- 基础路线 `numpy` 从 2.5.2 升级到 2.5.4（补丁版）；Paddle 路线仍锁 2.3.5，paddlex 3.7.2 仍要求 numpy<2.4。
- 以上均已在隔离环境装新版通过 16 项测试（含 OCR 真实样本回归，无跳过）与 Paddle 路线依赖试算；reportlab 新旧版另用 Paddle 路线文字层函数做样本对照，生成文件逐字节相同，pypdf 与 pdfium 两条提取路径读出文字一致。
- CI 工作流 `setup-python` 升到 v7.1.0，`codeql-action` 的 init 与 analyze 同升到 v4.39.1。
- 两条须知（不是本仓库改动）：Tesseract 5.5.4（10-28）修复 10 条公告，其中 GHSA-jrf4-mx9r-v94h 用正常图片、多语言模式（本 skill 的 `chi_sim+eng` 正是）就可能触发崩溃——新装用户经 Homebrew 自动得到 5.5.4，已装用户请执行 `brew upgrade tesseract`。Ghostscript 的 -dSAFER 沙箱绕过（CVE-2026-101258，高危，可执行任意命令）上游尚无修复版本，当前最新 10.08.0 仍受影响；在上游修复前，只用本 skill 处理来源可信的案卷。

## v0.4.3

- 将两条路线的 `Pillow` 从 12.3.0 升级到 13.0.0：GitHub 安全公告库 10-21 至 10-23 新登记的 Pillow 公告共 41 条（另经 PyPI 漏洞库复核，登记 37 条，口径略有不同），都在 13.0.0 修复，其中 5 条为严重级（多为处理畸形图片时的堆缓冲区溢出）。本 skill 脚本不直接调用 Pillow，它是 PDF 生成库的底层依赖。
- 将两条路线的 `pypdf` 从 6.19.0 升级到 6.21.2：修复 10-21 至 10-23 新登记的 11 条 pypdf 公告（畸形 PDF 可让程序长时间运行、占用大内存或陷入死循环），GitHub 与 PyPI 两库条数一致。
- 两项均已在隔离环境装新版，通过 16 项测试（含 OCR 真实样本回归，无跳过）与 Paddle 路线依赖试算。

## v0.4.2

- 将两条路线的 `pypdf` 从 6.16.2 升级到 6.19.0，修复 GitHub 安全公告库登记的 8 条 pypdf 公告——都是畸形 PDF 可让程序长时间运行或占用大内存的问题（GHSA-qv6h-rv94-w285、GHSA-5jq2-8x83-x246、GHSA-fp3h-c4fm-7vvf、GHSA-g9cg-prrw-2r8q、GHSA-jw7q-gvrg-4vj3、GHSA-v247-6f48-mgcj、GHSA-php9-fj8v-98fj、GHSA-w23x-9jrw-r45c）。已在隔离环境通过 16 项测试（含 OCR 真实样本回归）与 Paddle 路线依赖试算。
- CodeQL 工作流的 `codeql-action` init 与 analyze 同步升级。
- 补记 v0.4.1 之后未写进本文件的两次改动：2026-09-01 依赖升级（`pypdf` 6.16.2、`reportlab` 5.0.1、基础路线 `numpy` 2.5.2，并把 `numpy` 移出 Dependabot 管辖、加上限守卫测试）；2026-09-22 修复 iCloud 同步文件夹里 OCR 成果在访达中看不见的问题（处理中的临时文件名不再以点开头）。

## v0.4.1

- 将两条路线的 `pypdf` 从 6.14.2 升级到 6.16.1，修复 GHSA-fwg2-594c-jp42 与 GHSA-fp3f-mc75-235c 所涉的大内存占用/长时间运行风险。
- 已在隔离的 Python 3.12 完整 Paddle 环境中通过依赖检查、13 项测试和 OCRmyPDF/PaddleOCR 真实样本回归。

## v0.4.0

- 案卷目录只保留 `OCR成果/`：最终 PDF、逐页 Markdown 和简明质检报告；中间文件自动清理，模型缓存移到全局目录。
- 自检、空输入、损坏/加密文件、批处理失败和质检失败使用可靠的非零退出码，防止 Agent 误报完成。
- Paddle PDF 增加严格页码校验、已有输出保护、输入输出同源保护和原子写入。
- 安装器改为显式选择宿主；安装前比较，已有 Skill 和依赖环境先备份，失败自动恢复。
- 固定核心依赖版本；Intel Mac 收窄为 OCRmyPDF 基础路线，不再承诺当前官方已停止支持的 PaddlePaddle x86_64 路线。
- 删除公开 Skill 中的个人状态板规则，压缩文档与标准流程；加入单元测试和 GitHub Actions。

## v0.3.4

两条文档修正，脚本未改：

- **`--redo-ocr` 示例命令一直跑不通**：references"怀疑已有文字层损坏时"给的是 `--redo-ocr --deskew ...`，而 ocrmypdf 禁止 `--redo-ocr` 与 `--deskew`／`--clean-final`／`--remove-background` 同用，照抄会在参数校验阶段直接报错、根本不开跑。查过 17.7.0 源码，该限制并非新版引入——这条示例自写下起就是无效的。已删去 `--deskew`，并在正文标明互斥关系。
- **澄清 `No installed font has glyphs` 警告不是故障**：macOS 不自带 Noto CJK，缺字体时 OCRmyPDF 退回无字形字体并打印这条警告，容易被误判成 OCR 失败而重跑。实测（pypdf 与 pdfminer.six 双路复核）文字层内容完整、可搜索可复制、质检脚本读取正常，唯一影响是在阅读器里高亮该段文字时显示空白。INSTALL.md 故障排查新增该条，并给出想要正常高亮时的字体安装命令。

## v0.3.3

批量 OCR 18 本数百页扫描教材时暴露的超时缺陷，把护栏从文件级下移到页级：

- **`fast` 档取消文件级超时（240 秒 → 0）**：旧默认给每个 PDF 设 4 分钟死线，超时即杀进程并**删除半成品**——18 本大书里只有 188 页那本压线跑完，其余 260–416 页的全部跑到一半全损。文件级超时分不清"卡死"和"就是大"，而 `balanced`/`careful` 本就不设此限、长期运行未出现挂起。真需要限时仍可 `--file-timeout <秒>`。
- **`fast` 档单页超时 8 秒 → 30 秒**：这是真正的防卡死护栏，且超时后果不同——单页超时会让该页**被静默跳过**（无文字层、文件仍标记成功），密排中文页在 8 秒下很容易触发。常规页 1–3 秒完成，30 秒天花板几乎不触发，代价为零。这两个值即实测跑通 18 本（18/18 ok，无 partial 无 timeout）所用配置。
- **`troubleshoot` 档同样取消文件级超时（600 秒 → 0）**：该档单线程跑、比 `fast` 慢数倍，600 秒实为四档中最紧的限制，与它"给顽固文件更多时间"的本意相反。至此四档均无文件级超时，护栏统一在页级。
- 文档同步：SKILL.md 第 2 步说明大部头可放心跑及限时的代价；references 新增"超时策略"小节，讲清文件级超时（触发即全损）与单页超时（静默跳页）两种失败形态的区别。

## v0.3.2

一批 68 页刑事案卷重做 OCR 时踩到的三个坑，全部回补进文档（脚本未改）：

- **档位渲染倍率低于底稿原生分辨率**：`fast`/`balanced`/`careful` 分别为 1.8/2.2/2.6 倍，而 `gs -r300` 底稿原生约 4.2 倍，即便 `careful` 也在降采样。密排正文不受影响，但**宽字距的落款/签章页会整列漏字**——竖排职务栏读得出来，右侧姓名列整体丢失，`--scale 4.2` 也只捞回部分。补充了该类页改走 Tesseract `--psm 6` 的建议，以及"两条路线都不全时以人工核对结果单列进质检报告、不手工往文字层塞字"的处理原则。档位说明现已标出具体倍率。
- **成果体积膨胀 3–4 倍**：`paddle_searchable_pdf.py` 的输入是无压缩位图底稿，实测 68 页案卷 28MB → 123MB。SKILL.md 新增第 4 步压缩：pdfwrite 重编码到 200dpi/DCTEncode/q88，压回 40MB 上下，文字层与页数无损、与 300dpi 肉眼无差。案卷要外发时不要省这步。
- **新增"文字层码位异常"质量信号**：他人或旧流程产出的"可搜索 PDF"，汉字可能落在康熙部首区、数字被逐字符拆开，人眼看着完全正常而检索整片失效（实测一份判决书 7.9% 字符为康熙部首，搜"人民法院""非法获取国家秘密"命中全为 0）。SKILL.md 第 5 步给出自查脚本，并写明**必须按 `ord()` 判四段码位、不要写字面量区间正则**（把兼容表意文字区写成 `豈-﫿` 会吞掉 `银` `鉴` `部` 等正常汉字，误报成灾）。

另补两条经验：省算力原则增加例外——先抽查基础版的判项、案号、当事人姓名等要害页，Tesseract 若在这些位置错得密集，直接全页上 Paddle，不必死守评估页码；印章覆盖处的合议庭姓名与裁判日期识别不出属常态，须标"待核验"并提示查纸质原件，不得依上下文推断补全。

## v0.3.1

- 方向陷阱修正（Intel Mac 实战反馈）：明确"以阅读器显示方向为准"的底稿规则——显示正立的页（含靠 /Rotate 标记正立的）直接 gs 栅格化，禁止再 `qpdf --rotate`，否则成果整体转倒；SKILL.md 与 references 已写清判断标准。
- Intel Mac 兼容：paddlepaddle 3.1+ 无 Intel 轮子、3.0.0 静态引擎与 PP-OCRv6 模型不兼容（strides 报错）——`paddle_searchable_pdf.py` 现内置静态→动态引擎自动回退；依赖清单加入 safetensors。
- Python 版本说明放宽：3.9 实测可跑通全部依赖，推荐 3.10+；INSTALL.md 同步更新。
- 安装说明补齐"没有 Homebrew 时的人机分工"与 Python 补救路径（干净 Mac 实战反馈）。

## v0.3.0

- 面向分发的去个人化改造：依赖环境改为自动探测（`CASE_OCR_PYTHON` / `CASE_OCR_PADDLE_ROOT` 环境变量 > `~/.case-pdf-ocr/` 标准安装位置 > 既有位置兜底），脚本内不再含任何个人路径；依赖缺失时给出明确安装指引。
- 新增 `README.md`（面向使用者）、`INSTALL.md`（面向执行安装的 AI 助手）、`install.sh`（一键安装），支持"下载后对 AI 说一句话"完成安装。
- 输出结构重构：成果目录改为 `OCR成果/`，每个原件产出 `_OCR.pdf` + 同名 `_OCR.md` 文本副本；过程目录合并为 `报告/底稿/转写/缓存` 四类。
- 文字层可移植性修复：隐形文字层改用嵌入式中文字体并自动生成 ToUnicode 映射，Poppler/Ghostscript 等标准提取器均可读；验收流程增加 gs txtwrite 第二提取器抽查。
- 模型缓存全局复用：默认直接使用 PaddleOCR 环境下的全局缓存，不再逐案卷复制模型。
- manifest 跨批次合并写回，分批处理不再丢失历史记录。
- 评估产物 `*.paddle_pages.txt` 直接串接 `--pages`；补全 qpdf+gs 生成"方向正确、无旧文字层底稿"的标准命令。

## v0.2.1

- 增加 `tools/sync_from_local_skill.py`，用于把本机 `~/.codex/skills/case-pdf-ocr` 自动同步到公开发布包。
- 同步脚本保留公开版 skill 机器名 `chinese-lawyer-case-ocr-skill`，避免直接覆盖成私有本地名。
- 同步前后执行脚本语法检查和 skill 校验；可选 `--commit --push` 自动提交并推送。
- `.gitignore` 增加新版 OCR 成果/过程目录，防止测试产物进入公开仓库。

## v0.2.0

- 默认成果/过程分层：最终可搜索 PDF 统一进入 `OCR成果：可检索PDF/`，其余 OCR 评估、报告、文本、缓存、转写和中间底稿统一进入 `OCR过程文件/`。
- 增加方向/旧文字层防线：横向、旋转、水印页先生成无旧文字层输入底稿，再重建文字层；PaddleOCR 可用 `--fail-if-selected-has-text` 阻止叠加旧文字层。
- 增加逐页文字层质检：`ocr_case_pdfs.py` 默认输出 `page_text_manifest.csv`，列出每页文字量、方向、尺寸和样本文字。
- 根目录批量处理时默认跳过 `OCR成果：可检索PDF/` 和 `OCR过程文件/`，避免把成果或过程备份再次纳入 OCR。
- README 和 skill 使用示例更新为成果/过程目录结构。

## v0.1.0

- 初始发布包。
- 支持页级 OCR 分流评估。
- 支持 OCRmyPDF/Tesseract 批量生成可检索 PDF。
- 支持 PaddleOCR 对核心/疑难页面生成高质量可搜索 PDF。
- 支持混合输出：基础页沿用 OCRmyPDF，疑难页用 PaddleOCR 覆盖。
- 输出质量报告、结构检查、文本副本和失败清单。
