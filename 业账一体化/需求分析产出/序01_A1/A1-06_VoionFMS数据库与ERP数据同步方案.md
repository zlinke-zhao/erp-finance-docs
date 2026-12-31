# A1-06 VoionFMS 数据库与 ERP 数据同步方案（可直接开工）

> 对应清单：序 1–2 · A1「代码基线冻结 + 公共支持底座」同步基线补充
> 产出：《VoionFMS 数据库与 ERP 数据同步方案》｜ 适用：Codex + VS2022 / ASP.NET Core 8 Web API（C#）+ Vue 3 + TypeScript + Vite + Ant Design Vue + Pinia（Web B/S）/ 独立 `VoionFMS` 数据库
> 前置：A1-01 基线签字冻结、A1-02 组织与账簿映射蓝图确认、A1-03 公共支持底座数据模型确认；**M0 签字后方可编码**
> 同源文档：[A1-03 公共支持底座数据模型](A1-03_公共支持底座数据模型.html) ｜ [A1-02 组织与账簿映射蓝图](A1-02_组织与账簿映射蓝图.html) ｜ [A1-05 M0 门禁评审记录](A1-05_M0_门禁评审记录.html) ｜ [改造对照台账](../../业账一体化_参考资产改造对照台账.html)

---

## 一、结论先行

业账一体化系统**使用独立 `VoionFMS` 数据库**（SQL Server），不直接读写现有 ERP 库。现有 ERP 保留 `.NET Framework 4.0 + WCF + DevExpress WinForms` C/S 架构，作为**上游业务单据与主数据来源**；所有财务表在 `VoionFMS` 内单独建表，ERP 数据按本方案**单向只读同步**过来。

**三条硬边界**：
1. **只读源端**：同步服务对现有 ERP 库只有 `SELECT` 权限，禁止 `INSERT / UPDATE / DELETE`，禁止修改 ERP 表结构与触发器。
2. **幂等可重放**：VoionFMS 每张同步表带 `erpSourceId`（ERP 源主键/唯一业务键）与 `erpSyncTime`，同步失败可安全重跑，不产生重复行。
3. **单向不回写**：VoionFMS 内的财务核算结果不回写 ERP；金蝶 K3Cloud 对接层仅用于历史在途迁移与并行期对账，切换后下线。

---

## 二、总体同步架构

```
现有 ERP 库（只读，.NET 4.0 C/S 写入）
    │  源端只读视图 / 增量水位（modifyTime / 自增序号）
    ▼
Fi.Infrastructure/Sync（ASP.NET Core 8 BackgroundService 定时批同步）
    │  ① 抽取 → ② 字段映射与清洗 → ③ erpSourceId 幂等 UPSERT → ④ 同步日志与对账
    ▼
VoionFMS 数据库（独立库，SQL Server 2008 R2+）
    ├─ t_bd_*  主数据与公共支持底座（A1-03）
    ├─ t_fi_*  凭证、核销、余额、报表、同步日志
    └─ fi-web（Vue 3 + Ant Design Vue + Pinia）经 /api/v1/* Web API 访问
```

**同步运行方式**：
- 初始化：一次性全量快照（按 `companyid` 分批），记录水位。
- 增量：按 `modifyTime`（或源表自增序号）滚动抽取，默认每 5 分钟一批，可按表配置；业务高峰期降频。
- 对账：每日生成《ERP → VoionFMS 同步对账表》（行数、金额合计、最大水位、差异明细），差异进入异常池人工处理，禁止手工调平。

---

## 三、同步范围与优先级

| 优先级 | 数据域 | 源（现有 ERP，具体表名实施前按源码核实） | 目标（VoionFMS 独立库） | 说明 |
|---|---|---|---|---|
| P0 | 公司与组织 | `company` 等 | `t_bd_company`（如映射需要）＋各表 `companyid` | 唯一业务隔离维度，必须最先同步且全量一致 |
| P0 | 币种与汇率 | `t_bd_currency`、`ExchangeRateSet` | `t_bd_currency`、`t_bd_exchangeRate` | 多币种与折算基线 |
| P0 | 会计科目与辅助核算 | 现有科目与辅助核算表 | `t_bd_account`、`t_bd_auxDimension`、`t_bd_accountAuxDim` | 科目映射以《会计科目设定模块规格书》适配版为准 |
| P0 | 账簿与政策/日历/编码 | 无对应（新建设） | `t_bd_accountBook`、`t_bd_accountingSystem`、`t_bd_accountPolicy`、`t_fi_calendar`、`t_fi_period`、`t_fi_codeRule` | A1-03 新建，不由 ERP 同步，由财务在 VoionFMS 维护 |
| P1 | 客商与往来期初 | 现有客商/应收应付期初数据 | `t_bd_partner`、`t_fi_subjectInitBalance` 等 | 按 B1-01 / B1-03 差异台账清洗后导入 |
| P1 | 存货/成本/资产期初 | 现有存货与资产台账 | 对应期初余额与卡片表 | 按 C1-01 台账清洗，禁止手工调平 |
| P2 | 费用支出主线单据 | `CostExpenditure` 费用支出、VAP 付款申请单（流程 202）、`PaymentSlip` 付款单 | `t_fi_costExpenditure*`、`t_fi_paymentRequest*`、`t_fi_paymentOrder` 等 | 现有主线已实现，同步后由新凭证引擎生成凭证；付款单之后新增推送至已开发报销系统（以「源申请单号/分录/可用金额」为幂等与额度键，推送协议与核验结果回传口径在 B4 定稿）；不得另起报销流程 |
| P2 | 销售与应收 | 销售出库、开票（`InvoiceSystem` 销项）、收款 | `t_fi_arInvoice*`、`t_fi_receipt*` | 销项开票已有部分能力 |
| P2 | 采购与应付 | 采购入库、暂估应付、进项发票池 | `t_fi_apInvoice*`、`t_fi_apMatchResult` | 泰国 THVO 走 AP 发票池下推为已有本地化差异，须保留 |
| P2 | 银行账户与流水 | 现有资金单据（注意 `CapitalList` 是资产资本台账，非出纳） | `t_fi_bankAccount`、`t_fi_bankDiary`、`t_fi_bankStatement` | 出纳现金银行须从零建设，先同步基础账户资料 |
| P2 | 生产工单实际成本 | 工单实际成本归集数据（注意 `IMS.WIP` 是仓储立库物流） | 成本核算相关表 | 财务在产品成本与约当分摊从零建设 |

> **禁止猜测 ERP 源表名**：实施前每个同步对象必须由开发员在 ERP 库执行 `sp_help` / 查实体类确认真实表名字段，并在 A1-06 实施清单中登记，经负责人复核后编码。
>
> **逐对象落地看 [A1-07 ERP 基础数据导入操作指引](A1-07_ERP基础数据导入操作指引.html)**：公司账套 / 币种汇率 / 数据字典 / 多语言 / 组织用户 / 客户 / 供应商 的已核实源表、字段映射、幂等导入 SQL、校验与常见坑。

---

## 四、目标表头与幂等 UPSERT 规范

VoionFMS 每张业务表统一包含：

| 列 | 类型 | 用途 |
|---|---|---|
| `keyno` | `INT IDENTITY(1,1) NOT NULL` | 主键，聚簇索引 |
| `companyid` | `VARCHAR(10) NOT NULL` | 公司隔离，与 ERP `company.companyid` 对齐 |
| `creator` / `createTime` / `modifier` / `modifyTime` | `VARCHAR(30)` / `DATETIME` | 审计列 |
| `erpSourceId` | `VARCHAR(50) NULL` | ERP 源主键或唯一业务键，幂等依据；新建表为 NULL |
| `erpSyncTime` | `DATETIME NULL` | 最近一次同步时间；新建表为 NULL |

**幂等 UPSERT 模板**（SQL Server 2008 R2+，禁止 `MERGE` 以外的高版本语法）：

```sql
MERGE dbo.t_bd_account AS T
USING (SELECT @erpSourceId AS erpSourceId, @companyid AS companyid,
              @subjectCode AS subjectCode, @subjectName AS subjectName) AS S
   ON T.erpSourceId = S.erpSourceId AND T.companyid = S.companyid
WHEN MATCHED THEN
    UPDATE SET T.subjectName = S.subjectName, T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, subjectCode, subjectName, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (S.companyid, S.subjectCode, S.subjectName, S.erpSourceId, GETDATE(), 'sync', GETDATE());
```

**同步日志表**（VoionFMS 内新建）：

```sql
IF OBJECT_ID('dbo.t_fi_syncLog', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_fi_syncLog
(
    keyno           INT IDENTITY(1,1) NOT NULL,
    companyid       VARCHAR(10) NOT NULL,
    syncObject      VARCHAR(60) NOT NULL,          -- 同步对象编码
    batchNo         VARCHAR(40) NOT NULL,          -- 批次号
    watermarkFrom   VARCHAR(50) NULL,              -- 上次水位
    watermarkTo     VARCHAR(50) NULL,              -- 本次水位
    rowCount        INT NOT NULL DEFAULT(0),       -- 成功行数
    errorCount      INT NOT NULL DEFAULT(0),       -- 失败行数
    status          VARCHAR(20) NOT NULL,          -- RUNNING / SUCCESS / FAILED
    errorDetail     NVARCHAR(MAX) NULL,
    creator         VARCHAR(30) NULL,
    createTime      DATETIME NULL,
    modifier        VARCHAR(30) NULL,
    modifyTime      DATETIME NULL,
    erpSourceId     VARCHAR(50) NULL,
    erpSyncTime     DATETIME NULL,
    CONSTRAINT PK_t_fi_syncLog PRIMARY KEY CLUSTERED (keyno)
);
END
GO
```

---

## 五、代码落点与接口

| 层 | 路径 | 说明 |
|---|---|---|
| 同步宿主 | `VoionFMS/Fi.Infrastructure/Sync/ErpSyncWorker.cs` | `BackgroundService`，按表配置定时触发 |
| 源端只读连接 | `VoionFMS/Fi.Infrastructure/Sync/ErpReadOnlyConnectionFactory.cs` | 只读账号，连接 ERP 库，仅 `SELECT` |
| 目标连接 | `VoionFMS/Fi.Infrastructure/Db/VoionFmsConnectionFactory.cs` | 连接独立 `VoionFMS` 库 |
| 映射器 | `VoionFMS/Fi.Infrastructure/Sync/Mappers/*.cs` | 每个同步对象一个映射器，字段显式映射 |
| 同步契约 | `VoionFMS/Fi.Application/Sync/IErpSyncService.cs` | `SyncBatchAsync(objectCode, companyid)`、`GetSyncStatusAsync()` |
| 管理接口 | `VoionFMS/Fi.Api/Controllers/SyncAdminController.cs` | `[HttpPost("api/v1/sync/run")]` 手动触发、`[HttpGet("api/v1/sync/logs")]` 查询日志 |
| 前端监控 | `fi-web/src/views/sync/` | Vue 3 + Ant Design Vue 展示同步批次、水位、异常池（Pinia 管状态） |

---

## 六、Codex 任务卡（可直接复制投喂）

```text
任务：实现 ERP → VoionFMS 单向只读同步框架（P0 主数据先行）
工程根：VoionFMS（独立后端 .sln + fi-web 前端工程）

先读上下文：
1. 业账一体化/需求分析产出/序01_A1/A1-06_VoionFMS数据库与ERP数据同步方案.md
2. 业账一体化/需求分析产出/序01_A1/A1-03_公共支持底座数据模型.md
3. 业账一体化/需求分析产出/序01_A1/A1-02_组织与账簿映射蓝图.md

实现步骤：
1. 在 VoionFMS 库建 t_fi_syncLog，按 A1-03 建 7 张底座表；所有表统一带 companyid、审计列、erpSourceId、erpSyncTime。
2. 实现 ErpReadOnlyConnectionFactory（只读账号）与 VoionFmsConnectionFactory（独立 VoionFMS 库），禁止在同一事务中跨库写 ERP。
3. 实现 ErpSyncWorker 与 IErpSyncService：支持全量初始化与按水位增量抽取，按 erpSourceId + companyid 幂等 UPSERT，写 t_fi_syncLog。
4. 先接入 P0 三类对象：公司/组织、币种与汇率、会计科目与辅助核算；每个源表字段必须先 sp_help 核实再写映射器，禁止猜测字段名。
5. 实现 SyncAdminController 两个接口与 fi-web/src/views/sync 同步监控页。
6. 新增 xUnit 测试：① 同一批次重跑不产生重复行；② 增量水位推进正确；③ 源端模拟异常时目标库无脏写且日志记 FAILED。

编码约束：
- 后端 .NET 8 / C# 4 空格缩进、左大括号另起一行；前端 TypeScript 严格模式 + Ant Design Vue。
- 源端只读，禁止 INSERT/UPDATE/DELETE ERP 库；禁止手工调平差异。
- 不自行执行 svn commit / git commit；完成后列出新增文件清单给负责人。

验收标准：P0 三类对象全量同步后行数与金额/编码校验一致；重复执行 3 次无重复行；异常批次日志完整、目标库零脏写；前端可查看同步批次与异常明细。
```

---

## 七、待确认事项（M0 前拍板，不编造）

| 项 | 待确认内容 | 责任人 |
|---|---|---|
| VoionFMS 连接与账号 | 独立库服务器、库名 `VoionFMS`、同步专用只读账号与写账号 | 运维 / DBA |
| ERP 只读窗口 | 允许同步的时段、源库只读账号与视图/水位字段确认 | 运维 / ERP 管理员 |
| 同步频率 | 全量初始化时点、增量批频率、月结期间冻结策略 | 财务负责人 |
| 源表映射清单 | P0/P1/P2 各对象在 ERP 库中的真实表名与字段清单 | 开发员核实 + 负责人复核 |
| 差异处置 | 同步差异的审批与修正流程（禁止手工调平） | 财务负责人 |

---

入口：[主页](../../../index.html) ｜ [🗺 模块关系总图](../../业账一体化_模块关系总图.html) ｜ [交付验收清单](../../业账一体化_开发需求分析勾选清单.html) ｜ [📚 文档索引](../../业账一体化_需求分析文档索引.html) ｜ [工作计划](../../业账一体化_开发需求分析工作计划.html)
