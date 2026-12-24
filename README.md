# 证券分析实战投研插件 (Security Analysis Plugin)

基于本杰明·格雷厄姆（Benjamin Graham）与大卫·多德（David L. Dodd）**《证券分析》（*Security Analysis: The Classic 1934 Edition*，共 52 章）**底层方法论打造的专业投研拆解插件，深度适配 **A 股、港股、美股普通股、优先股及可转债**。

核心理念：**市场短期是投票机，长期是称重机。拒绝单年 EPS 线性外推与精确目标价幻觉，坚持一手财报交叉测谎、资产负债表三层穿透、近似内在价值区间锚定与高安全边际击球纪律。**

---

## 核心能力（7 步法医级投研工作流）

1. **第 0 步：一手跨周期数据与近期治理公告扫描**
   - 强制拉取 6–10 年完整周期财报序列、统一报表与交易币种汇率、核查完全稀释股本，并扫描近 6 个月内的持续关连交易（如集团财务公司存款协议）、股东特别大会（EGM）通函与融资摊薄公告。
2. **第 1 步：功能性证券归类与“企业家整买五问”**
   - 自动绘制股权与资金池 Mermaid 拓扑图；双向审视业务的**内在稳定性（Inherent Stability）**与上下游定价权天花板（严防品牌光环双重计价与特许协议/矿权/专利到期断崖）。
3. **第 2 步：第一层索取权测试（债券标准测破产底线）**
   - 采用**总扣除法（Total-Deductions Method）**与长期租赁资本化还原，检验利息覆盖倍数与股票价值比率。若标的为**可转债/优先股**，自动执行“择券二分法”“`125–135` 止盈轮动原则”与“普通股化（Commonizing）最高估价测试”。
4. **第 3 步：损益表三大法医手术**
   - **净资产桥接闭合反查**：排查绕过利润表塞入 OCI / 资本公积的盈余洗账；
   - **实缴所得税率测谎**：揪出虚构税前利润或还原一次性补缴以前年度税款掩盖的真实盈利；
   - **折旧摊销 vs. 维持性资本开支纠偏**：识破“洗大澡减值逆向掺水股”，挖掘自由现金流高于账面净利的隐形现金牛；检验 **16 倍多年平均收益**投资准入上限。
5. **第 4 步：资产负债表三层穿透与 A 股/港股十大本土化排雷**
   - 逐刀切分**少数股东（非控股权益）现金份额**、剥离**经销商预收款（合同负债）与渠道返利营运占款**、100% 剔除商誉与无形资产重算**实体有形资本回报率（Tangible ROIC）**；专项排查集团财务公司资金归集、存贷双高、在建工程不转固与港股老千股财技。
6. **第 5 步：同行业横向标准化对标与调换（Switching）评估**
   - 穿透表面静态 PE，同步对比**扣除归母冗余现金后主业 PE**、常规派息率、股息率及商业模式层级。
7. **第 6 步：SOTP 近似内在价值区间与三档击球纪律**
   - 分部测算核心主业与真实归母冗余现金价值，输出**黄金重仓击球区、稳健底仓配置区、16 倍投机止盈警戒区**及持仓可证伪跟踪路标（含港股通 `20%/28%` 红利税实盘折算提示）。

---

## 安装方式

### 1. Google Antigravity 一键安装（推荐）

使用 Antigravity CLI 直接从 GitHub 仓库安装：

```bash
agy plugin install https://github.com/Polygon1865/security-analysis-plugin
```

或在克隆仓库后本地安装：

```bash
git clone https://github.com/Polygon1865/security-analysis-plugin.git
agy plugin install ./security-analysis-plugin
```

也可以将本仓库直接复制到本地全局插件目录：
- **Windows**：`%USERPROFILE%\.gemini\config\plugins\security-analysis\`
- **macOS / Linux**：`~/.gemini/config/plugins/security-analysis/`

### 2. 其他 AI Agent 工具复用（Claude Code / Gemini CLI / Cursor / Codex）

将 `skills/security-analysis/` 目录复制到对应工具的 `skills/` 目录（如 `.agents/skills/security-analysis/` 或 `.claude/skills/security-analysis/`）即可直接识别。

---

## 使用示例

安装后无需重启，直接在对话框通过 `/security-analysis` 斜杠命令或自然语言触发：

- `/security-analysis 深度拆解中国食品 00506.HK`
- `/security-analysis 按证券分析排雷并估值某家A股公司 600887.SH`
- `/security-analysis 横向对比康师傅(00322.HK)和统一企业中国(00220.HK)，评估调换价值`
- `/security-analysis 按格雷厄姆可转债法则分析某只A股可转债`

---

## 目录结构

```text
security-analysis-plugin/
├── plugin.json                                     # Antigravity 插件清单
├── README.md                                       # 使用文档
├── assets/
│   └── logo.svg                                    # 插件图标（格雷厄姆“称重机”主题）
└── skills/
    └── security-analysis/
        ├── SKILL.md                                # 7步标准作业程序(SOP)与8项交付前自检门禁
        ├── references/
        │   ├── graham_1934_checklists.md           # 定量硬底线、清算折算表与A/H股十大排雷矩阵
        │   └── report_template.md                  # 标准化六段式深度拆解报告模板
        └── examples/
            └── 00506_hk_china_foods_case.md        # 标杆实战范例：中国食品(00506.HK)全景拆解
```
