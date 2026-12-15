<p align="center">
  <img src="./dingming-avatar.png" alt="鼎铭 · AI4Energy" width="120" />
</p>

<h1 align="center">Ai4Energy · 奔向智慧能源新时代</h1>

<p align="center">
  <strong>全尺度能源系统声明式建模语言、工业级多物理场求解内核与开源标准生态</strong><br/>
  <a href="https://www.ai4energy.cn">官网 www.ai4energy.cn</a> ·
  <a href="https://docs.ai4energy.cn">开发者文档 docs.ai4energy.cn</a> ·
  <a href="https://github.com/ai4energy/esml">ESML 引擎</a> ·
  <a href="https://github.com/ai4energy/esml-libraries">ESL v2.0 标准库</a>
</p>

---

## 核心开源矩阵（Open-Source Flagships）

| 仓库 | 定位 | 许可 |
| :--- | :--- | :---: |
| **[`ai4energy/esml-language`](https://github.com/ai4energy/esml-language)** | **ESML v2.0 冻结语言规范与 XSD**（纯 SI 声明式、混合 DAE/事件/多速率时钟、8 道零漂移闸门） | Open |
| **[`ai4energy/esml-libraries`](https://github.com/ai4energy/esml-libraries)** | **`ESL v2.0` 开源标准模型库**（181 件精选纯 SI 模型、11 大规范域 `00-core..10-multi-energy`，与商业库 100% 同树同标） | MIT |
| **[`ai4energy/esml`](https://github.com/ai4energy/esml)** | **ESML 求解引擎公开主页**（免费社区版 / 高校实名学术版 / 商业版下载与授权入口） | Proprietary / Academic |
| **[`ai4energy/esml-python`](https://github.com/ai4energy/esml-python)** | **ESML 官方 Python 客户端**（`pip install`，全命令面 + 稳定 JSON 契约） | MIT |
| **[`ai4energy/esml-julia`](https://github.com/ai4energy/esml-julia)** | **ESML 官方 Julia 客户端**（`using ESMLKit`，与 `esml-python` 完全对称） | MIT |
| **[`ai4energy/mmprops`](https://github.com/ai4energy/mmprops)** | **MMProps R6 多介质热物性引擎主页**（10 大热力学方法 / PC-SAFT / 石油 TBP Assay / 320+ BIP，配套 [`mmprops-python`](https://github.com/ai4energy/mmprops-python) & [`MMProps.jl`](https://github.com/ai4energy/MMProps.jl)） | Proprietary / MIT Clients |
| **[`ai4energy/ai4ellm`](https://github.com/ai4energy/ai4ellm)** | **Ai4ELM 能源垂类大模型开源门面** | Open |
| **[`ai4energy/esml-engine-julia-ref-impl`](https://github.com/ai4energy/esml-engine-julia-ref-impl)** | **《模型代码之书》纯 Julia 教学参考实现**（编译器 + 七类计算教学源码） | MIT |

---

## 三级授权体系（开源占领心智 · 商业精准服务）

| 档位 | 规模上限 | 核心能力 | 获取方式 |
| :--- | :---: | :--- | :--- |
| **免费公开社区版** | **`≤ 512` 未知量** | `ESL v2.0` + `esml-python` / `esml-julia` 一次性 `solve` / `simulate` / `check`（覆盖绝大部分课程、教材与单元设备） | [GitHub Releases](https://github.com/ai4energy/esml/releases) 免申请直下 |
| **高校实名学术版** | **`≤ 4,096` 未知量** | 覆盖研究生课题、IEEE 118/300 与顶刊复现 | `.edu.cn` 邮箱年签免费 `.lic`（`mingtao@xjtu.edu.cn`） |
| **鼎拓商业版 (`ESML Pro`)** | **无上限（20 万+ 维）** | 多核并行（`--threads` / 雅可比 4× / BLT 层级 / 图分解 Schur 补）、刚性 `BDF(1..5)`、常驻 DTIL 数字孪生会话、`.esmlx`、`MMProps R6` 商业物性、`ESML Pro` 1,084 件工业模型库、EMT/HIL | 深圳鼎拓智控科技有限公司商业授权（`mingtao@xjtu.edu.cn`） |

---

## 教学与学术生态

- **《模型代码之书 · 七种武器》**：75 卷全链路能源系统建模专著（1,179 个求解器真火验证算例，**正式出版筹备中，暂不公开全文**）
- **[`ai4energy/turtorials`](https://github.com/ai4energy/turtorials)** · **[`ai4energy/SICP-Julia-CN`](https://github.com/ai4energy/SICP-Julia-CN)** · **[`ai4energy/TCLab.jl`](https://github.com/ai4energy/TCLab.jl)** · **[`ai4energy/labs`](https://github.com/ai4energy/labs)**

> 官网：<https://www.ai4energy.cn> · 文档：<https://docs.ai4energy.cn> · 商业与学术授权联系：`mingtao@xjtu.edu.cn`
