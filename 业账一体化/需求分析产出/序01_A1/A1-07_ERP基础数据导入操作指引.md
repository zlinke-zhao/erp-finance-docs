# A1-07 ERP 基础数据导入操作指引（公共支持 / 公司账套 / 币种汇率 / 客户 / 供应商）

> 对应清单：序 1–2 · A1「公共支持底座」导入落地补充（不占 148 条检查项）
> 产出：《ERP 基础数据导入操作指引》｜ 适用：Codex + VS2022 / ASP.NET Core 8 Web API（C#）+ Vue 3 Web / 独立 `VoionFMS` 数据库（SQL Server 2008 R2+）
> 前置：A1-06 同步方案、A1-03 底座数据模型、B2-02 客商字段清单；ERP 源库只读
> 同源文档：[A1-06 同步方案](A1-06_VoionFMS数据库与ERP数据同步方案.html) ｜ [A1-03 底座数据模型](A1-03_公共支持底座数据模型.html) ｜ [B2-02 客商字段清单](B2-02_客商与银行账户字段清单.html) ｜ [A2-02 多语言资源设计](A2-02_多语言资源与术语库设计.html)

---

## 一、结论先行

A1-06 只解决了「用什么机制同步」；本指引解决「具体导什么、从哪张表导、字段怎么对应、按什么顺序导、导完怎么验」——逐对象落到字段级。

**一句话顺序**：公司账套 → 币种 → 汇率 → 数据字典 → 多语言词条 → 组织与用户 → 会计科目 → 客户 → 供应商 → 校验对账。

**不导、由财务在 VoionFMS 维护**：核算体系、会计政策、账簿、会计日历与期间、编码规则（A1-03 已建表）、角色权限（A1-04）、期初余额（须经 B1/C1 差异台账清洗签字后另导）。

### 源表与目标表一张表看全

| 步骤 | 数据对象 | ERP 源表（已核实，`TableName=` 证据） | 目标表（VoionFMS） | 业务键 / `erpSourceId` |
|---|---|---|---|---|
| 1 | 公司账套 | `company`（`Models/VoionERP.Models/company/company.cs`）；多抬头 `company_cp` | `t_bd_company` | `companyid` |
| 2 | 币种 | `pbMoneyType`（`Models/VoionERP.Models/pbMoneyType.cs`，全库 86 处引用）；校验参照 `codeset_dl`（`codetype='COCURRENCY'`） | `t_bd_currency` | `code`（按公司分行） |
| 3 | 汇率 | `pbMoneyControl_hd` + `pbMoneyControl_dl`（`Models/VoionERP.Models/pbMoneyControl/`） | `t_bd_exchangeRate` | `RateDocno` + 明细 `id` |
| 4 | 数据字典 | `codeset_dl`（`Models/VoionERP.Models/codeset_dl.cs`）；类型定义 `codeset_title_info` | `t_bd_dictItem` | `companyid\|codetype\|code` |
| 5 | 多语言词条 | `sys_dict_multi`（`Models/VoionERP.Models/sys_dict_multi.cs`，主键 `companyid+code+type`）；函数 `f_ml_get_language_res` | `t_fi_mlRes`（A1-03 已建） | `type\|code\|languse` |
| 6 | 组织与用户 | `dept`、`sys_dept`、`pbUser` | `t_bd_dept` + 用户表（A1-04） | `dept` / `pbUser.Code` |
| 7 | 会计科目 | `t_bd_account` 等 | `t_bd_account`（详见 A3 文档） | `fnumber` |
| 8 | 客户 | `customer` + `customer_ac` + `customer_address` + `customer_contact` | `t_bd_partner`（CUSTOMER）+ `t_bd_partnerBank` | `custno` |
| 9 | 供应商 | `vendor` + `vendor_company` + `vendor_address` | `t_bd_partner`（SUPPLIER）+ `t_bd_partnerBank` | `venno` |

> 源表名均来自 ERP 实体类 `[DbTable(TableName = "...")]` 声明与调用点，**不要靠猜字段名**：动手前在 ERP 库执行一次 `EXEC sp_help 'dbo.表名'` 复核，与实际库不一致以实库为准，并把复核结果登记到同步清单。

---

## 二、六条导入硬规矩

1. **源端只读**：对 ERP 库只有 `SELECT` 权限，禁止 `INSERT / UPDATE / DELETE`，禁止改 ERP 表结构与触发器。
2. **幂等可重放**：每张同步表带 `erpSourceId`（源业务键）与 `erpSyncTime`；按 `(companyid, erpSourceId)` 做 `MERGE`，重跑不产生重复行。
3. **顺序不可倒**：后一步依赖前一步（汇率依赖币种、客商依赖公司、账簿依赖币种、凭证依赖科目）。缺前置直接失败并记日志，不得跳过。
4. **白名单导入**：只导财务需要的对象与字段，不整库搬（字典按 `codetype` 白名单，用户不导密码，权限不搬）。
5. **保留源编码**：`custno / venno / code / fnumber` 原值带入，不重新编码；两边靠 `erpSourceId` 对应，避免与 ERP 对不上账。
6. **差异进异常池**：每次导入写 `t_fi_syncLog`，导入后跑校验 SQL；不一致的进异常池，**禁止手工调平**，经财务签字后修正源数据或映射规则再重跑。

---

## 三、目标表 DDL（最小落地集）

统一表头：`keyno INT IDENTITY(1,1)` + `companyid VARCHAR(10)` + `creator/createTime/modifier/modifyTime` + `erpSourceId VARCHAR(50)` + `erpSyncTime DATETIME`。

### 3.1 公司账套 `t_bd_company`

```sql
IF OBJECT_ID('dbo.t_bd_company', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_bd_company
(
    keyno            INT IDENTITY(1,1) NOT NULL,
    companyid        VARCHAR(10)  NOT NULL,
    companyName      NVARCHAR(100) NOT NULL,
    companyNameEn    NVARCHAR(100) NULL,
    shortName        NVARCHAR(50) NULL,
    countryCode      VARCHAR(10)  NULL,          -- VN / TH / PH / CN，按 company.location 映射后填
    baseCurrency     VARCHAR(10)  NOT NULL,      -- 源自 company.currency
    defaultLang      VARCHAR(12)  NOT NULL CONSTRAINT DF_t_bd_company_lang DEFAULT('zh-CN'),
    parentCompanyId  VARCHAR(10)  NULL,          -- 源自 company.parentcompanyid
    docPrefix        VARCHAR(10)  NULL,          -- 源自 company.prefix_n
    defaultTaxRate   DECIMAL(9,4) NULL,          -- 源自 company.taxrate
    isActive         BIT NOT NULL CONSTRAINT DF_t_bd_company_active DEFAULT(1),
    creator          VARCHAR(30) NULL,
    createTime       DATETIME NULL,
    modifier         VARCHAR(30) NULL,
    modifyTime       DATETIME NULL,
    erpSourceId      VARCHAR(50) NULL,
    erpSyncTime      DATETIME NULL,
    CONSTRAINT PK_t_bd_company PRIMARY KEY CLUSTERED (keyno),
    CONSTRAINT UQ_t_bd_company_id UNIQUE (companyid)
);
END
GO
```

### 3.2 币种 `t_bd_currency`

```sql
IF OBJECT_ID('dbo.t_bd_currency', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_bd_currency
(
    keyno          INT IDENTITY(1,1) NOT NULL,
    companyid      VARCHAR(10) NOT NULL,
    currencyCode   VARCHAR(10) NOT NULL,
    currencyName   NVARCHAR(60) NOT NULL,
    currencyNameEn NVARCHAR(60) NULL,
    symbol         NVARCHAR(10) NULL,
    decimalDigits  TINYINT NOT NULL CONSTRAINT DF_t_bd_currency_digits DEFAULT(2),
    isBaseCurrency BIT NOT NULL CONSTRAINT DF_t_bd_currency_base DEFAULT(0),
    defaultRate    DECIMAL(18,8) NULL,
    estimateRate   DECIMAL(18,8) NULL,
    isActive       BIT NOT NULL CONSTRAINT DF_t_bd_currency_active DEFAULT(1),
    creator        VARCHAR(30) NULL,
    createTime     DATETIME NULL,
    modifier       VARCHAR(30) NULL,
    modifyTime     DATETIME NULL,
    erpSourceId    VARCHAR(50) NULL,
    erpSyncTime    DATETIME NULL,
    CONSTRAINT PK_t_bd_currency PRIMARY KEY CLUSTERED (keyno),
    CONSTRAINT UQ_t_bd_currency_code UNIQUE (companyid, currencyCode)
);
END
GO
```

### 3.3 汇率 `t_bd_exchangeRate`

```sql
IF OBJECT_ID('dbo.t_bd_exchangeRate', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_bd_exchangeRate
(
    keyno        INT IDENTITY(1,1) NOT NULL,
    companyid    VARCHAR(10) NOT NULL,
    rateDocNo    VARCHAR(40) NOT NULL,      -- pbMoneyControl_hd.RateDocno
    setType      VARCHAR(30) NOT NULL,      -- Financial / Estimated
    beginDate    DATETIME NOT NULL,         -- pbMoneyControl_hd.begindate
    currencyCode VARCHAR(10) NOT NULL,      -- pbMoneyControl_dl.ename（须先验证与 pbMoneyType.code 关系）
    financeRate  DECIMAL(18,8) NULL,
    estimateRate DECIMAL(18,8) NULL,
    docStatus    VARCHAR(10) NULL,
    sourceRowNo  INT NULL,                  -- pbMoneyControl_dl.id
    creator      VARCHAR(30) NULL,
    createTime   DATETIME NULL,
    modifier     VARCHAR(30) NULL,
    modifyTime   DATETIME NULL,
    erpSourceId  VARCHAR(50) NULL,
    erpSyncTime  DATETIME NULL,
    CONSTRAINT PK_t_bd_exchangeRate PRIMARY KEY CLUSTERED (keyno),
    CONSTRAINT UQ_t_bd_exchangeRate UNIQUE (companyid, setType, currencyCode, beginDate, rateDocNo)
);
END
GO
```

### 3.4 数据字典 `t_bd_dictItem`

```sql
IF OBJECT_ID('dbo.t_bd_dictItem', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_bd_dictItem
(
    keyno      INT IDENTITY(1,1) NOT NULL,
    companyid  VARCHAR(10) NOT NULL,
    dictType   VARCHAR(40) NOT NULL,        -- codeset_dl.codetype
    itemCode   VARCHAR(40) NOT NULL,        -- codeset_dl.code
    itemName   NVARCHAR(200) NULL,          -- ccodedesc
    itemNameEn NVARCHAR(200) NULL,          -- ecodedesc
    itemValue  DECIMAL(18,6) NULL,          -- codevalue
    charValue  NVARCHAR(200) NULL,          -- charvalue
    type2      VARCHAR(30) NULL,
    sortNo     DECIMAL(18,6) NULL,
    isActive   BIT NOT NULL CONSTRAINT DF_t_bd_dictItem_active DEFAULT(1),
    creator    VARCHAR(30) NULL,
    createTime DATETIME NULL,
    modifier   VARCHAR(30) NULL,
    modifyTime DATETIME NULL,
    erpSourceId VARCHAR(50) NULL,
    erpSyncTime DATETIME NULL,
    CONSTRAINT PK_t_bd_dictItem PRIMARY KEY CLUSTERED (keyno),
    CONSTRAINT UQ_t_bd_dictItem_code UNIQUE (companyid, dictType, itemCode)
);
END
GO
```

### 3.5 部门 `t_bd_dept`（组织骨架）

```sql
IF OBJECT_ID('dbo.t_bd_dept', 'U') IS NULL
BEGIN
CREATE TABLE dbo.t_bd_dept
(
    keyno          INT IDENTITY(1,1) NOT NULL,
    companyid      VARCHAR(10) NOT NULL,
    deptCode       VARCHAR(40) NOT NULL,
    deptName       NVARCHAR(100) NOT NULL,
    parentDeptCode VARCHAR(40) NULL,
    deptType       VARCHAR(20) NULL,
    sortNo         INT NULL,
    isActive       BIT NOT NULL CONSTRAINT DF_t_bd_dept_active DEFAULT(1),
    creator        VARCHAR(30) NULL,
    createTime     DATETIME NULL,
    modifier       VARCHAR(30) NULL,
    modifyTime     DATETIME NULL,
    erpSourceId    VARCHAR(50) NULL,
    erpSyncTime    DATETIME NULL,
    CONSTRAINT PK_t_bd_dept PRIMARY KEY CLUSTERED (keyno),
    CONSTRAINT UQ_t_bd_dept_code UNIQUE (companyid, deptCode)
);
END
GO
```

### 3.6 客商表补列（在 B2-02 基础上追加）

B2-02 的 `t_bd_partner` 已含 `partnerCode / partnerName / partnerType / shortName / taxNo / taxCountry / settlementType / creditLimit`。导入客户/供应商时还需带出币别、税率与付款条件，按下面追加（可重复执行）：

```sql
IF COL_LENGTH('dbo.t_bd_partner', 'currencyCode') IS NULL
    ALTER TABLE dbo.t_bd_partner ADD currencyCode VARCHAR(10) NULL;   -- 结算币种
IF COL_LENGTH('dbo.t_bd_partner', 'taxRate') IS NULL
    ALTER TABLE dbo.t_bd_partner ADD taxRate DECIMAL(9,4) NULL;       -- 默认税率
IF COL_LENGTH('dbo.t_bd_partner', 'paymentTerm') IS NULL
    ALTER TABLE dbo.t_bd_partner ADD paymentTerm VARCHAR(20) NULL;    -- 付款方式
GO
```

---

## 四、逐对象导入明细

### 4.1 公司账套：`company` → `t_bd_company`

**源表**：`company`（`Models/VoionERP.Models/company/company.cs`）。关键字段：`keyno`（主键）、`companyid`（公司代号）、`cname / ename`、`cadd / eadd`、`currency`（基本货币）、`language_n`、`location`（区域代号）、`taxrate`、`prefix_n`（单号字头）、`parentcompanyid`（父公司 / 账套ID）。
**多抬头**：`company_cp` 是送货单抬头公司（`companyid + cname / ename / caddress / eaddress`），只用于单据打印抬头，**不单独建公司**，需要时作为公司下的附属资料保存。

| ERP 源字段 | 目标字段 | 转换说明 |
|---|---|---|
| `companyid` | `companyid` / `erpSourceId` | 值即公司隔离键，如 `VNVO`、`THVO`、`FLVO`；`TRIM` 后原样带入 |
| `cname` / `ename` | `companyName` / `companyNameEn` | 中文空则回退英文，二者皆空进异常池 |
| `currency` | `baseCurrency` | 必须能在 `t_bd_currency` 找到（导入顺序先币种后公司，或二级校验） |
| `language_n` | `defaultLang` | 取值域先 `SELECT DISTINCT language_n` 核实（是 `zh-CN` 还是编码），再建映射 |
| `location` | `countryCode` | 先核实取值域，再映射 `VN / TH / PH / CN` |
| `taxrate` | `defaultTaxRate` | 原值带入 |
| `prefix_n` | `docPrefix` | 原值带入 |
| `parentcompanyid` | `parentCompanyId` | 空则置 NULL |
| `tel / fax / cadd / eadd` | 备注或公司地址字段 | 仅展示用，不改财务口径 |

**幂等导入 SQL**（同实例跨库只读；跨实例走 `ErpReadOnlyConnectionFactory` 抽取后走同一段 MERGE）：

```sql
MERGE dbo.t_bd_company AS T
USING (
    SELECT LTRIM(RTRIM(companyid)) AS companyid,
           LTRIM(RTRIM(cname))     AS companyName,
           LTRIM(RTRIM(ename))     AS companyNameEn,
           LTRIM(RTRIM(currency))  AS baseCurrency,
           NULLIF(LTRIM(RTRIM(prefix_n)), '') AS docPrefix,
           taxrate                 AS defaultTaxRate,
           NULLIF(LTRIM(RTRIM(parentcompanyid)), '') AS parentCompanyId
    FROM [ERP库名].dbo.company
    WHERE NULLIF(LTRIM(RTRIM(companyid)), '') IS NOT NULL
) AS S
   ON T.companyid = S.companyid
WHEN MATCHED THEN
    UPDATE SET T.companyName = S.companyName,
               T.companyNameEn = S.companyNameEn,
               T.baseCurrency = S.baseCurrency,
               T.docPrefix = S.docPrefix,
               T.defaultTaxRate = S.defaultTaxRate,
               T.parentCompanyId = S.parentCompanyId,
               T.erpSourceId = S.companyid,
               T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, companyName, companyNameEn, baseCurrency, docPrefix, defaultTaxRate,
            parentCompanyId, defaultLang, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (S.companyid, S.companyName, S.companyNameEn, S.baseCurrency, S.docPrefix,
            S.defaultTaxRate, S.parentCompanyId, 'zh-CN', S.companyid, GETDATE(), 'sync', GETDATE());
```

**导入后要做的配置（不是同步，是财务在 VoionFMS 维护）**：为每个公司建唯一主账簿 `t_bd_accountBook`（`isPrimary=1`、法定准则、`baseCurrency` 取 `t_bd_company.baseCurrency`、自然年日历），再 `GenerateCalendar` 生成 1–12 期。公司同步只负责把 `companyid` 和本位币带进来，**不生成账簿、不生成期间**。

**校验**：
```sql
-- 公司行数一致
SELECT (SELECT COUNT(*) FROM [ERP库名].dbo.company) AS erpCnt,
       (SELECT COUNT(*) FROM dbo.t_bd_company WHERE erpSourceId IS NOT NULL) AS vfmsCnt;

-- 本位币必须存在于币种表
SELECT c.companyid, c.baseCurrency
FROM dbo.t_bd_company c
LEFT JOIN dbo.t_bd_currency k ON k.companyid = c.companyid AND k.currencyCode = c.baseCurrency
WHERE k.keyno IS NULL;
```

---

### 4.2 币种：`pbMoneyType` → `t_bd_currency`

**为什么用 `pbMoneyType` 而非 `t_bd_currency`**：ERP 里存在两套币种——`pbMoneyType` 是汇率设置模块（`Modules/18汇率设置`）实际读写、全库 86 处引用的在用表；`t_bd_currency` 是金蝶字段风格（`fid/fnumber/fcode/fname/fsysmbol/fpricedigits...`），只在 `FinancialAccountingSubject` 科目模块出现。**默认以 `pbMoneyType` 为准**，再用 `codeset_dl`（`codetype='COCURRENCY'`）交叉核对，二者不一致的进异常池。若财务确认科目模块确实在用 `t_bd_currency`，再单独补一轮映射，不混用。

**源表**：`pbMoneyType`。关键字段：`code`（主键，实体声明 `Length=2`）、`cname / ename`、`rate`、`EstimateRate`、`sysmoney`（是否本位币）、`status`、`iseffect`、`delmark`、`companyid`。

| ERP 源字段 | 目标字段 | 转换说明 |
|---|---|---|
| `code` | `currencyCode` / `erpSourceId` | 原值带入；**先验证 3 位币种（VND/THB/PHP）能否存下**（实体声明长度 2） |
| `cname` / `ename` | `currencyName` / `currencyNameEn` | 空值回退 |
| `sysmoney` | `isBaseCurrency` | 布尔直转 |
| `rate` | `defaultRate` | 原值；`0` 转 NULL |
| `EstimateRate` | `estimateRate` | 原值；`0` 转 NULL |
| `status` / `iseffect` / `delmark` | `isActive` | 先 `SELECT DISTINCT` 看取值再定规则，**禁止猜 `1=有效`** |
| `companyid` | `companyid` | 若源表按公司分行，则逐公司导入 |

**预检（必做）**：
```sql
-- 看 pbMoneyType 是否按公司分行、code 长度是否够
SELECT companyid, COUNT(*) AS cnt, MIN(LEN(code)) AS minLen, MAX(LEN(code)) AS maxLen
FROM dbo.pbMoneyType
GROUP BY companyid;

SELECT DISTINCT status, iseffect, delmark FROM dbo.pbMoneyType;

-- 与 COCURRENCY 代码集交叉核对
SELECT DISTINCT code FROM dbo.codeset_dl WHERE codetype = 'COCURRENCY';
```

**幂等导入 SQL**：
```sql
MERGE dbo.t_bd_currency AS T
USING (
    SELECT LTRIM(RTRIM(companyid)) AS companyid,
           LTRIM(RTRIM(code))      AS currencyCode,
           LTRIM(RTRIM(cname))     AS currencyName,
           LTRIM(RTRIM(ename))     AS currencyNameEn,
           CASE WHEN ISNULL(rate, 0) = 0 THEN NULL ELSE rate END AS defaultRate,
           CASE WHEN ISNULL(EstimateRate, 0) = 0 THEN NULL ELSE EstimateRate END AS estimateRate,
           CASE WHEN sysmoney = 1 THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT) END AS isBaseCurrency
    FROM [ERP库名].dbo.pbMoneyType
    WHERE NULLIF(LTRIM(RTRIM(code)), '') IS NOT NULL
) AS S
   ON T.companyid = S.companyid AND T.currencyCode = S.currencyCode
WHEN MATCHED THEN
    UPDATE SET T.currencyName = S.currencyName,
               T.currencyNameEn = S.currencyNameEn,
               T.defaultRate = S.defaultRate,
               T.estimateRate = S.estimateRate,
               T.isBaseCurrency = S.isBaseCurrency,
               T.erpSourceId = S.currencyCode,
               T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, currencyCode, currencyName, currencyNameEn, defaultRate, estimateRate,
            isBaseCurrency, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (S.companyid, S.currencyCode, S.currencyName, S.currencyNameEn, S.defaultRate,
            S.estimateRate, S.isBaseCurrency, S.currencyCode, GETDATE(), 'sync', GETDATE());
```

**校验**：
```sql
-- 重复检查
SELECT companyid, code, COUNT(*) c FROM [ERP库名].dbo.pbMoneyType
GROUP BY companyid, code HAVING COUNT(*) > 1;

-- 每公司恰好一个本位币
SELECT companyid, SUM(CASE WHEN isBaseCurrency = 1 THEN 1 ELSE 0 END) AS baseCnt
FROM dbo.t_bd_currency GROUP BY companyid HAVING SUM(CASE WHEN isBaseCurrency = 1 THEN 1 ELSE 0 END) <> 1;
```

---

### 4.3 汇率：`pbMoneyControl_hd / _dl` → `t_bd_exchangeRate`

**源表**：
- 头 `pbMoneyControl_hd`：`id`（主键，自增）、`RateDocno`（单号，联合主键）、`SetType`、`status`、`begindate`、`inputdate`、`confirmdate`、`remark`
- 体 `pbMoneyControl_dl`：`id`、`RateDocno`、`zbid`、`ename`、`cname`、`FinanceRate`、`EstimateRate`

**取数口径**：
1. `SetType = 'Financial'` 是财务汇率，`'Estimated'` 是预估汇率，**分类型各取各的，不混用**（代码里 `ISNULL(SetType,'Financial')` 做过默认处理）。
2. 明细 `ename` 先验证是「币种代码」还是「币种名称」——用 `JOIN pbMoneyType ON pbMoneyType.code = dl.ename OR pbMoneyType.ename = dl.ename` 试一遍，取匹配数多的那种；对不上进异常池。
3. 业务取历史汇率时：按 `beginDate <= 业务日期` 取最近一张（同 `beginDate` 取 `inputdate` 最大的）。
4. **`pbMoneyControl_hd` 没有 `companyid` 字段**（实体字段清单核实），属集团级共享单据。默认策略：按公司各复制一份（`companyid` 取目标公司），并保证 `erpSourceId = 'RATE:' + RateDocno + ':' + dl.id` —— 是否已确认全局共享，列为待确认项。

**明细映射**：

| ERP 源字段 | 目标字段 | 说明 |
|---|---|---|
| `hd.RateDocno` | `rateDocNo` | 原值 |
| `hd.SetType` | `setType` | `N'Financial'` / `N'Estimated'` |
| `hd.begindate` | `beginDate` | 原值 |
| `dl.ename` / `dl.cname` | `currencyCode` | 验证后取代码 |
| `dl.FinanceRate` | `financeRate` | 原值，`DECIMAL(18,8)`，禁 `float` |
| `dl.EstimateRate` | `estimateRate` | 原值 |
| `hd.status` | `docStatus` | 原值；只导入审核生效单据（生效状态码先实库确认） |
| `dl.id` | `sourceRowNo` + `erpSourceId` | `erpSourceId = 'RATE:' + RateDocno + ':' + CAST(dl.id AS VARCHAR(12))` |

**只用生效单据的筛选**（状态码示例，务必实库确认后再固化）：
```sql
SELECT hd.status, COUNT(*) FROM dbo.pbMoneyControl_hd hd GROUP BY hd.status;
SELECT TOP 20 RateDocno, SetType, status, begindate FROM dbo.pbMoneyControl_hd ORDER BY begindate DESC;
```

**幂等导入 SQL**：
```sql
MERGE dbo.t_bd_exchangeRate AS T
USING (
    SELECT LTRIM(RTRIM(hd.RateDocno))        AS rateDocNo,
           ISNULL(NULLIF(LTRIM(RTRIM(hd.SetType)), ''), N'Financial') AS setType,
           hd.begindate                        AS beginDate,
           LTRIM(RTRIM(dl.ename))             AS currencyCode,
           dl.FinanceRate                      AS financeRate,
           dl.EstimateRate                     AS estimateRate,
           hd.status                           AS docStatus,
           dl.id                               AS sourceRowNo,
           'RATE:' + LTRIM(RTRIM(hd.RateDocno)) + ':' + CAST(dl.id AS VARCHAR(12)) AS erpSourceId
    FROM [ERP库名].dbo.pbMoneyControl_hd hd
    JOIN [ERP库名].dbo.pbMoneyControl_dl dl ON dl.RateDocno = hd.RateDocno
    WHERE hd.begindate IS NOT NULL
      /* AND hd.status = '<已审核状态码>' */
      /* AND dl.id > @watermark  -- 增量 */
) AS S
   ON T.companyid = @companyid AND T.erpSourceId = S.erpSourceId
WHEN MATCHED THEN
    UPDATE SET T.financeRate = S.financeRate,
               T.estimateRate = S.estimateRate,
               T.docStatus = S.docStatus,
               T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, rateDocNo, setType, beginDate, currencyCode, financeRate, estimateRate,
            docStatus, sourceRowNo, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (@companyid, S.rateDocNo, S.setType, S.beginDate, S.currencyCode, S.financeRate,
            S.estimateRate, S.docStatus, S.sourceRowNo, S.erpSourceId, GETDATE(), 'sync', GETDATE());
```

**业务取汇率 SQL（供凭证引擎调用）**：
```sql
SELECT TOP 1 financeRate
FROM dbo.t_bd_exchangeRate
WHERE companyid = @companyid
  AND setType = 'Financial'
  AND currencyCode = @currencyCode
  AND beginDate <= @bizDate
ORDER BY beginDate DESC, rateDocNo DESC;
```

**校验**：
```sql
-- 有头无体 / 有体无头
SELECT hd.RateDocno FROM [ERP库名].dbo.pbMoneyControl_hd hd
LEFT JOIN [ERP库名].dbo.pbMoneyControl_dl dl ON dl.RateDocno = hd.RateDocno
WHERE dl.id IS NULL;

-- 汇率行数与汇率列非空率
SELECT setType, COUNT(*) AS cnt, SUM(CASE WHEN financeRate IS NULL THEN 1 ELSE 0 END) AS nullFin
FROM dbo.t_bd_exchangeRate WHERE companyid = @companyid GROUP BY setType;

-- 明细币种能否对上币种表
SELECT DISTINCT LTRIM(RTRIM(dl.ename)) AS dl_ename
FROM [ERP库名].dbo.pbMoneyControl_dl dl
LEFT JOIN dbo.t_bd_currency k ON k.companyid = @companyid
     AND (k.currencyCode = LTRIM(RTRIM(dl.ename)) OR k.currencyName = LTRIM(RTRIM(dl.ename)))
WHERE k.keyno IS NULL;
```

---

### 4.4 数据字典：`codeset_dl` → `t_bd_dictItem`

**源表**：`codeset_dl`（`Models/VoionERP.Models/codeset_dl.cs`，说明「数据字典明细表」），字段：`code`、`codetype`、`ccodedesc`（中文说明）、`ecodedesc`（英文说明）、`codevalue`、`charvalue`、`sortno`、`companyid`、`type2`、`display`、`languse`、`remark`、`codetypedesc`。类型定义在 `codeset_title_info`（`codetype`、`coldesc`、`tablename`、`enabled`、`visible`）。

**导入范围（白名单，不整表搬）**：先看全量类型分布，由财务圈定首批财务相关类型（如付款方式、税种/税率、结算方式、费用项目、单证类型、`COCURRENCY` 币种等）：

```sql
SELECT codetype, COUNT(*) AS cnt, MIN(ccodedesc) AS sampleName
FROM dbo.codeset_dl
GROUP BY codetype
ORDER BY COUNT(*) DESC;
```

得到白名单后写入同步配置（`t_fi_syncConfig` 或 appsettings 的 `Sync:DictTypeWhitelist`），**不得把 40+ 个业务字典全量导入**（会污染财务字典并拖慢同步）。

| ERP 源字段 | 目标字段 |
|---|---|
| `codetype` | `dictType` |
| `code` | `itemCode` |
| `ccodedesc` / `ecodedesc` | `itemName` / `itemNameEn` |
| `codevalue` | `itemValue` |
| `charvalue` | `charValue` |
| `type2` | `type2` |
| `sortno` | `sortNo` |
| `display` | `isActive`（先确认 `display` 取值含义） |
| `companyid` | `companyid`（源字段长度 14，目标 10，`LEFT(TRIM(...),10)` 前先核对实际值长度） |

**幂等示例**（`@dictType` 来自白名单）：
```sql
MERGE dbo.t_bd_dictItem AS T
USING (
    SELECT LTRIM(RTRIM(companyid)) AS companyid,
           LTRIM(RTRIM(codetype))  AS dictType,
           LTRIM(RTRIM(code))      AS itemCode,
           LTRIM(RTRIM(ccodedesc)) AS itemName,
           LTRIM(RTRIM(ecodedesc)) AS itemNameEn,
           codevalue, charvalue, type2, sortno,
           'DICT:' + LTRIM(RTRIM(codetype)) + ':' + LTRIM(RTRIM(code)) AS erpSourceId
    FROM [ERP库名].dbo.codeset_dl
    WHERE codetype = @dictType
) AS S
   ON T.companyid = S.companyid AND T.dictType = S.dictType AND T.itemCode = S.itemCode
WHEN MATCHED THEN
    UPDATE SET T.itemName = S.itemName, T.itemNameEn = S.itemNameEn,
               T.itemValue = S.codevalue, T.charValue = S.charvalue,
               T.sortNo = S.sortno, T.erpSourceId = S.erpSourceId, T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, dictType, itemCode, itemName, itemNameEn, itemValue, charValue,
            type2, sortNo, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (S.companyid, S.dictType, S.itemCode, S.itemName, S.itemNameEn, S.codevalue,
            S.charvalue, S.type2, S.sortno, S.erpSourceId, GETDATE(), 'sync', GETDATE());
```

**注意**：`codeset_dl` 同一 `(codetype, code)` 可能有 `type2` 或 `companyid` 维度不同行；目标唯一键改 `(companyid, dictType, itemCode, type2)` 之前先查是否真的有重复，否则导入会撞键进异常池。

---

### 4.5 多语言词条：`sys_dict_multi` → `t_fi_mlRes`

**源表**：`sys_dict_multi`，**复合主键 `companyid + code + type`**，字段 `codedesc`（说明/译文）、`languse`（用语）、`display`、`acdate`、`userid`。ERP 还有标量函数 `dbo.f_ml_get_language_res(module, code, field, langCode)` 按语言取词（`LanguageTranHelper.cs` 等处调用）。

**目标**：`t_fi_mlRes`（A1-03 已建，唯一键 `moduleCode + resKey + fieldName + languageCode`）。

**导入规则**：
- `type` → `moduleCode`；`code` → `resKey`；语言取值列（多语种分别存 `languse`）→ `languageCode`；`codedesc` → `resText`。
- **只把现有词条当作初始草稿**：五语种必需经人工审核（A2-02 / A2-04），**禁止直接把 ERP 现有中文当英文/越南语/泰语/菲律宾语译文**；ERP 里 `LanguageTranHelper` 的机翻结果不得入库。
- 词条语言码先 `SELECT DISTINCT languse` 看 ERP 用的什么码（可能是 `zh-CN / en / vi` 或数字），再映射到 `zh-CN / en-US / vi-VN / th-TH / fil-PH`。

**预检与抽取**：
```sql
SELECT languse, COUNT(*) AS cnt FROM dbo.sys_dict_multi GROUP BY languse;
SELECT type, COUNT(*) AS cnt FROM dbo.sys_dict_multi GROUP BY type ORDER BY COUNT(*) DESC;

-- 按白名单 module 抽取
SELECT LTRIM(RTRIM(type)) AS moduleCode, LTRIM(RTRIM(code)) AS resKey,
       LTRIM(RTRIM(codedesc)) AS resText, languse
FROM dbo.sys_dict_multi
WHERE type IN ('COCURRENCY' /* , 其他财务白名单 */);
```

**不建议直接 MERGE 进 `t_fi_mlRes`**：多语言词条应走 A2 的「翻译维护后台上传/审核」流程，导入脚本只做**生成待审 CSV**（`moduleCode, resKey, fieldName, languageCode, resText, source=ERP`），人工审核通过后再入库。这样不会把未翻译的中文当外文灌进正式资源表。

---

### 4.6 组织与用户：`dept / sys_dept / pbUser`

**源表**：
- `dept`（主键 `dept`，`deptname`、`depttype`、`userid`）——业务用的部门简表，无 `companyid`。
- `sys_dept`（主键 `DeptId`，`DeptCode`、`DeptName`、`ParentId`、`CompanyId`、`SortNo`、`Leader` 等）——组织树。
- `pbUser`（主键 `ID`，`Code`、`Name`、`Pwd`、`Remark`）。

**导入范围与边界**：
1. **部门**：以 `sys_dept` 为准（带 `CompanyId` 与 `ParentId`，可建组织树）；`dept` 只作核对。映射：`DeptCode→deptCode`、`DeptName→deptName`、`ParentId→parentDeptCode`（先按 DeptId→DeptCode 转换）、`CompanyId→companyid`、`SortNo→sortNo`。
2. **用户**：只同步工号与姓名（`Code→userCode`、`Name→userName`）供审批流、制单人显示用；**严禁导入 `Pwd` 字段**。
3. **权限/角色**（`role_hd`、`role_dl`、`role_user`、`sys_module_menu`、`T_Sys_modle_authorize`）**不搬**，按 A1-04《权限与编码规则扩展方案》在新系统按角色重建（新系统权限模型不同，搬过来也对不上）。

**预检**：
```sql
SELECT CompanyId, COUNT(*) FROM dbo.sys_dept GROUP BY CompanyId;
SELECT COUNT(*) AS users, SUM(CASE WHEN Code IS NULL OR LTRIM(RTRIM(Code)) = '' THEN 1 ELSE 0 END) AS noCode
FROM dbo.pbUser;
```

---

### 4.7 会计科目：指向 A3，不在本指引重复

科目主表 `t_bd_account`（源表 ERP `t_bd_account`，`fid` 主键、`fnumber` 科目编码、`fparentid`、`fgroupid` 等）及其辅助核算维度、币种转换记录，已由 [A3-02 多准则科目体系数据模型](A3-02_多准则科目体系数据模型.html) 与 A3-03 覆盖；导入顺序在本指引第 7 步（在客商之前，因为客户/供应商的往来科目要挂到科目上）。

**只提示一条**：科目导入同样按 `erpSourceId = fnumber` 幂等，`t_bd_account` 的 `subjectCode` 原值带入，不改编码。

---

### 4.8 客户资料：`customer` + `customer_ac` + `customer_address` + `customer_contact` → `t_bd_partner` + `t_bd_partnerBank`

**源表核实**：
- `customer`（PK `id`，业务键 `custno`）：`custno`、`custsname`（简称）、`shortname`、`cname`、`ename`、`cadd`、`eadd`、`tel`、`fax`、`status`、`salescode`、`dept`、`industrycategory`、`invoice_name`、`isinternal`、`self_companyid`（下单公司 ID）。
- `customer_ac`（PK `zbid`，客户财务扩展）：`custno`、`taxno`、`bankname`、`bankno`、`currency`（订单币别）、`company`（交易公司）、`leal_person`、`cocountry`、`crlimit`、`discnt`、`DefaultBusinessCode`。
- `customer_address`（PK `zbid + id`）：`custno`、`cadd`、`eadd`、`defaddress`、`location`、`contact`、`tel`。
- `customer_contact`（PK `zbid + id`）：`custno`、`contact_man`、`contact_tel`、`contact_mobile`、`contact_type`。

> **关键坑（必须处理）**：`customer` 表**没有 `companyid` 字段**，只有 `self_companyid`（下单公司ID，长度 20）；公司归属在 `customer_ac.company`（交易公司，长度 10）。目标表 `t_bd_partner.companyid` 是必填隔离键，取值规则必须先定死，**不能瞎填**。

**公司归属规则（默认方案，待确认）**：
1. 优先 `customer_ac.company`（交易公司）非空取它；
2. 其次 `customer.self_companyid` 非空取它；
3. 都空 → **不进目标表**，进异常池，由业务补录归属公司后再导；
4. 若同一客户在多家公司有交易（`customer_ac` 多行不同 `company`），则按 `(companyid, custno)` 各建一条 `t_bd_partner`（`partnerType='CUSTOMER'`），`erpSourceId = 'CUST:' + companyid + ':' + custno`。

**字段映射 → `t_bd_partner`**：

| ERP 源字段 | 目标字段 | 说明 |
|---|---|---|
| `customer.custno` | `partnerCode` | 业务键，原值 |
| `customer.cname`（空则 `ename`；再空取 `custsname`） | `partnerName` | 默认语种名称 |
| `customer.custsname` / `shortname` | `shortName` | |
| `customer_ac.taxno` | `taxNo` | 税号（VAT/TIN） |
| `customer_ac.cocountry` | `taxCountry` | 国家码需映射 |
| `customer_ac.currency` | `currencyCode` | 结算币种（3.6 补列） |
| `customer_ac.crlimit` | `creditLimit` | `0` 视为无额度或 NULL，按业务确认 |
| `customer.status` | `isActive` | 先 `SELECT DISTINCT status` 确认取值 |
| — | `partnerType` | 固定 `'CUSTOMER'`（若客户同时是供应商则 `'BOTH'`，见 4.9 合并规则） |
| `customer_ac.company` / `customer.self_companyid` | `companyid` | 按上面归属规则 |
| `customer.custno` + 归属公司 | `erpSourceId` | `'CUST:' + companyid + ':' + custno` |

**字段映射 → `t_bd_partnerBank`**（`customer_ac` 主账户，单条）：

| ERP 源字段 | 目标字段 |
|---|---|
| `customer_ac.bankname` | `bankName` |
| `customer_ac.bankno` | `bankAccountNo` |
| `customer_ac.currency` | `currencyCode` |
| — | `isDefault = 1` |

> 若一个客户有多个银行账户，`customer_ac` 可能只存主账户；其他账户表（如 `UnitSet/BankAccountSet` 一类）实施前须 `sp_help` 核实是否存在并按同样规则扩到 `t_bd_partnerBank`，**不臆造表名**。

**预检 SQL（源端只读）**：
```sql
-- 1) 缺失财务扩展的客户
SELECT COUNT(*) AS custNoAc
FROM dbo.customer c
LEFT JOIN dbo.customer_ac ac ON ac.custno = c.custno
WHERE ac.custno IS NULL;

-- 2) 公司归属无法判定的客户（会进异常池）
SELECT c.custno, c.cname, c.self_companyid, ac.company
FROM dbo.customer c
LEFT JOIN dbo.customer_ac ac ON ac.custno = c.custno
WHERE NULLIF(LTRIM(RTRIM(ac.company)), '') IS NULL
  AND NULLIF(LTRIM(RTRIM(c.self_companyid)), '') IS NULL;

-- 3) custno 重复 / 空值
SELECT custno, COUNT(*) c FROM dbo.customer GROUP BY custno HAVING COUNT(*) > 1;
SELECT COUNT(*) AS emptyCustno FROM dbo.customer WHERE NULLIF(LTRIM(RTRIM(custno)), '') IS NULL;

-- 4) customer_ac 交易公司分布
SELECT company, COUNT(*) c FROM dbo.customer_ac GROUP BY company ORDER BY c DESC;
```

**幂等导入 SQL（客户主档）**：
```sql
MERGE dbo.t_bd_partner AS T
USING (
    SELECT COALESCE(NULLIF(LTRIM(RTRIM(ac.company)), ''),
                    NULLIF(LTRIM(RTRIM(c.self_companyid)), '')) AS companyid,
           LTRIM(RTRIM(c.custno)) AS partnerCode,
           COALESCE(NULLIF(LTRIM(RTRIM(c.cname)), ''),
                    NULLIF(LTRIM(RTRIM(c.ename)), ''),
                    LTRIM(RTRIM(c.custsname))) AS partnerName,
           NULLIF(LTRIM(RTRIM(c.custsname)), '') AS shortName,
           NULLIF(LTRIM(RTRIM(ac.taxno)), '')     AS taxNo,
           NULLIF(LTRIM(RTRIM(ac.cocountry)), '') AS taxCountry,
           NULLIF(LTRIM(RTRIM(ac.currency)), '')  AS currencyCode,
           ac.crlimit AS creditLimit
    FROM [ERP库名].dbo.customer c
    LEFT JOIN [ERP库名].dbo.customer_ac ac ON ac.custno = c.custno
    WHERE NULLIF(LTRIM(RTRIM(c.custno)), '') IS NOT NULL
      AND COALESCE(NULLIF(LTRIM(RTRIM(ac.company)), ''),
                   NULLIF(LTRIM(RTRIM(c.self_companyid)), '')) IS NOT NULL
) AS S
   ON T.companyid = S.companyid AND T.partnerCode = S.partnerCode
WHEN MATCHED THEN
    UPDATE SET T.partnerName = S.partnerName, T.shortName = S.shortName,
               T.taxNo = S.taxNo, T.taxCountry = S.taxCountry,
               T.currencyCode = S.currencyCode, T.creditLimit = S.creditLimit,
               T.erpSourceId = 'CUST:' + S.companyid + ':' + S.partnerCode,
               T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, partnerCode, partnerName, partnerType, shortName, taxNo, taxCountry,
            currencyCode, creditLimit, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (S.companyid, S.partnerCode, S.partnerName, 'CUSTOMER', S.shortName, S.taxNo,
            S.taxCountry, S.currencyCode, S.creditLimit,
            'CUST:' + S.companyid + ':' + S.partnerCode, GETDATE(), 'sync', GETDATE());
```

**校验**：
```sql
-- 行数对账（能判定归属的客户）
SELECT COUNT(*) AS expectCnt
FROM dbo.customer c
LEFT JOIN dbo.customer_ac ac ON ac.custno = c.custno
WHERE COALESCE(NULLIF(LTRIM(RTRIM(ac.company)), ''),
               NULLIF(LTRIM(RTRIM(c.self_companyid)), '')) IS NOT NULL
  AND NULLIF(LTRIM(RTRIM(c.custno)), '') IS NOT NULL;

SELECT COUNT(*) AS actualCnt FROM dbo.t_bd_partner WHERE partnerType IN ('CUSTOMER','BOTH');

-- 异常池：缺名称的客户
SELECT custno FROM dbo.customer
WHERE NULLIF(LTRIM(RTRIM(cname)), '') IS NULL
  AND NULLIF(LTRIM(RTRIM(ename)), '') IS NULL
  AND NULLIF(LTRIM(RTRIM(custsname)), '') IS NULL;
```

---

### 4.9 供应商资料：`vendor` + `vendor_company` + `vendor_address` → `t_bd_partner` + `t_bd_partnerBank`

**源表核实**：
- `vendor`（**主键 `venno`，同时是业务编号**，说明「供应商基本资料」）：`venno`、`vensname`（简称）、`cname`、`ename`、`cadd`、`eadd`、`tel`、`fax`、`currency`（交易币种）、`vatrate`、`vattax`（新税率）、`bank`、`bank_account`、`STATUS`、`holdflag`、`termlimit`、`validdate`、`paydesc`（付款方式）、`jointype`、`ventype2`、`invtype`、`taxtype`、`overseas`、`custno`、`companyid`（**实体声明 `Length=4`**）。
- `vendor_company`（PK `zbid + id + venno`）：`venno`、`currency`（交易币别）、`vattax`（税率）、`company`（交易法人）、`companyname`、`defaddress`、`cadd`、`overseas`、`status`。
- `vendor_address`（PK `zbid + id`）：`venno`、`cadd`、`eadd`、`defaddress`、`contact`、`tel`。

> **新旧模块确认**：`Modules/Suppliers` 与 `Modules/SuppliersNew` 并存，但两者实际都读写 `vendor` 表（`SuppliersNew` 内 `vendor` 引用 189 次），因此**唯一数据源是 `vendor` 表**，不存在第三张供应商主表。`SuppliersNew` 只是 UI/服务的新版。

**公司归属**：
- `vendor.companyid` 是供应商归属公司（长度 4，**与目标的 `VARCHAR(10)` 不同，先核实实际值**）；
- `vendor_company.company` 是交易法人（该供应商在哪些法人下交易、各用什么币别和税率）。
- 两者可能不一致（一个供应商供货给多家公司）。默认规则（待确认）：
  1. 以 `vendor.companyid` 为 `companyid` 主归属；
  2. `vendor_company` 中出现的其他交易法人，另复制 `t_bd_partner` 行（`companyid = vendor_company.company`），`erpSourceId = 'SUPP:' + companyid + ':' + venno`；
  3. `vendor.companyid` 为空或长度异常 → 进异常池。

**字段映射 → `t_bd_partner`**：

| ERP 源字段 | 目标字段 | 说明 |
|---|---|---|
| `vendor.venno` | `partnerCode` | 业务键，原值（若与客户 `custno` 撞码，见下方合并规则） |
| `vendor.vensname`（空则 `cname`→`ename`） | `partnerName` | |
| `vendor.vensname` / `cname` | `shortName` | 按需 |
| `vendor.currency` | `currencyCode` | 交易币种 |
| `vendor.vatrate` 或 `vendor.vattax` | `taxRate` | 取哪个先确认口径（`vatrate` 长度 5、`vattax` 长度 9，二者可能并存） |
| `vendor.paydesc` | `paymentTerm` | 付款方式 |
| `vendor.STATUS` / `holdflag` | `isActive` | 先 `SELECT DISTINCT` 确认取值，**不猜** |
| `vendor.companyid` | `companyid` | 长度先核实 |
| `vendor.venno` + 归属公司 | `erpSourceId` | `'SUPP:' + companyid + ':' + venno` |
| — | `partnerType` | `'SUPPLIER'`（若同时在客户表存在则合并为 `'BOTH'`） |

**字段映射 → `t_bd_partnerBank`**（`vendor.bank`、`vendor.bank_account`）：

| ERP 源字段 | 目标字段 |
|---|---|
| `vendor.bank` | `bankName` |
| `vendor.bank_account` | `bankAccountNo` |
| `vendor.currency` | `currencyCode` |
| — | `isDefault = 1` |

**客户/供应商同码合并规则**：`customer.custno` 与 `vendor.venno` 都属于各自编码体系，可能撞码（如都从 `0001` 起编）。在 `t_bd_partner` 下：
- 撞码时 `partnerCode` 加前缀区分：客户 `C-<custno>`、供应商 `V-<venno>`；
- `partnerType` 取 `'CUSTOMER'` / `'SUPPLIER'` / `'BOTH'`；
- 每家公司的 `partnerCode` 必须唯一（`UQ_t_bd_partner_code`）。
- 如果同一法人实体既是客户又是供应商，按税号或业务签字合并为 `BOTH`，否则各自保留。

**预检**：
```sql
-- 供应商公司分布、状态码、币种
SELECT companyid, COUNT(*) c FROM dbo.vendor GROUP BY companyid ORDER BY c DESC;
SELECT DISTINCT STATUS, holdflag FROM dbo.vendor;
SELECT currency, COUNT(*) c FROM dbo.vendor GROUP BY currency ORDER BY c DESC;

-- 一个供应商跨多个交易法人（会生成多条 t_bd_partner）
SELECT venno, COUNT(DISTINCT company) AS compCnt
FROM dbo.vendor_company GROUP BY venno HAVING COUNT(DISTINCT company) > 1;

-- 与客户编码撞码
SELECT v.venno FROM dbo.vendor v JOIN dbo.customer c ON c.custno = v.venno;
```

**幂等导入 SQL（供应商）**：
```sql
MERGE dbo.t_bd_partner AS T
USING (
    SELECT LTRIM(RTRIM(companyid)) AS companyid,
           LTRIM(RTRIM(venno))     AS partnerCode,
           COALESCE(NULLIF(LTRIM(RTRIM(vensname)), ''),
                    NULLIF(LTRIM(RTRIM(cname)), ''),
                    NULLIF(LTRIM(RTRIM(ename)), '')) AS partnerName,
           NULLIF(LTRIM(RTRIM(currency)), '') AS currencyCode,
           vatrate AS taxRate,
           NULLIF(LTRIM(RTRIM(paydesc)), '') AS paymentTerm
    FROM [ERP库名].dbo.vendor
    WHERE NULLIF(LTRIM(RTRIM(venno)), '') IS NOT NULL
      AND NULLIF(LTRIM(RTRIM(companyid)), '') IS NOT NULL
) AS S
   ON T.companyid = S.companyid AND T.partnerCode = S.partnerCode
WHEN MATCHED THEN
    UPDATE SET T.partnerName = S.partnerName, T.currencyCode = S.currencyCode,
               T.taxRate = S.taxRate, T.paymentTerm = S.paymentTerm,
               T.erpSourceId = 'SUPP:' + S.companyid + ':' + S.partnerCode,
               T.erpSyncTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (companyid, partnerCode, partnerName, partnerType, currencyCode, taxRate,
            paymentTerm, erpSourceId, erpSyncTime, creator, createTime)
    VALUES (S.companyid, S.partnerCode, S.partnerName, 'SUPPLIER', S.currencyCode, S.taxRate,
            S.paymentTerm, 'SUPP:' + S.companyid + ':' + S.partnerCode, GETDATE(), 'sync', GETDATE());
```

**银行账户导入**（`t_bd_partnerBank`）：
```sql
INSERT INTO dbo.t_bd_partnerBank (companyid, partnerId, bankName, bankAccountNo, currencyCode,
                                  isDefault, erpSourceId, erpSyncTime, creator, createTime)
SELECT p.companyid, p.keyno, NULLIF(LTRIM(RTRIM(v.bank)), ''),
       LTRIM(RTRIM(v.bank_account)), NULLIF(LTRIM(RTRIM(v.currency)), ''),
       1, 'VENDORBANK:' + p.companyid + ':' + p.partnerCode, GETDATE(), 'sync', GETDATE()
FROM dbo.t_bd_partner p
JOIN [ERP库名].dbo.vendor v ON LTRIM(RTRIM(v.venno)) = p.partnerCode
WHERE p.partnerType IN ('SUPPLIER','BOTH')
  AND NULLIF(LTRIM(RTRIM(v.bank_account)), '') IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM dbo.t_bd_partnerBank b
                  WHERE b.companyid = p.companyid AND b.partnerId = p.keyno
                    AND b.bankAccountNo = LTRIM(RTRIM(v.bank_account)));
```

**校验**：
```sql
SELECT (SELECT COUNT(*) FROM [ERP库名].dbo.vendor) AS erpCnt,
       (SELECT COUNT(*) FROM dbo.t_bd_partner WHERE partnerType IN ('SUPPLIER','BOTH')) AS vfmsCnt;

-- 缺名称 / 缺公司 / 缺币种的供应商进异常池
SELECT venno FROM dbo.vendor
WHERE NULLIF(LTRIM(RTRIM(vensname)), '') IS NULL
  AND NULLIF(LTRIM(RTRIM(cname)), '') IS NULL
  AND NULLIF(LTRIM(RTRIM(ename)), '') IS NULL;
```

---

## 五、一次导入的操作步骤

### 第 0 步：环境与权限（只做一次）

| 事项 | 要求 |
|---|---|
| ERP 只读账号 | 仅 `db_datareader` 权限，禁止写 |
| 部署形态 | 同实例可跨库 `SELECT [ERP库名].dbo.xxx`；跨实例则由 `ErpReadOnlyConnectionFactory` 抽到 `Staging` 临时表 |
| VoionFMS 写账号 | 目标库所在实例的 `db_owner` 或建表 + DML 权限 |
| 备份 | 首次导入前备份 `VoionFMS` 空库基线 |
| 预检 | 对每个对象跑 `sp_help` + 本文对应预检 SQL，把结果存 `docs/import_precheck_YYYYMMDD.txt` |

### 第 1 步：建目标表

按第三节 DDL 顺序执行（`t_bd_company` → `t_bd_currency` → `t_bd_exchangeRate` → `t_bd_dictItem` → `t_bd_dept`；`t_bd_partner` / `t_bd_partnerBank` 按 B2-02 建好后再执行 3.6 的补列）。

### 第 2 步：按顺序导入

1. 公司账套（4.1）
2. 币种（4.2）
3. 汇率（4.3）
4. 数据字典白名单（4.4）
5. 多语言词条生成待审 CSV（4.5，不直接入库）
6. 组织与用户（4.6，只导部门与工号姓名，不导密码）
7. 会计科目（4.7，指向 A3）
8. 客户（4.8）
9. 供应商（4.9）

每步完成后立即执行该节「校验」；不通过则**停在这一步**，修数据或映射，不要继续往下。

### 第 3 步：记录同步日志

每批导入写 `t_fi_syncLog`（A1-06 已建表）：`syncObject`（如 `COMPANY` / `CURRENCY` / `EXCHANGE_RATE` / `DICT` / `CUSTOMER` / `VENDOR`）、`batchNo`、`watermarkFrom/To`、`rowCount`、`errorCount`、`status`、`errorDetail`。

### 第 4 步：全量对账

```sql
-- 统一对账模板：对象 | ERP 行数 | VoionFMS 行数 | 差异
SELECT 'COMPANY' AS obj,
       (SELECT COUNT(*) FROM [ERP库名].dbo.company) AS erpCnt,
       (SELECT COUNT(*) FROM dbo.t_bd_company WHERE erpSourceId IS NOT NULL) AS vfmsCnt
UNION ALL
SELECT 'CURRENCY',
       (SELECT COUNT(*) FROM [ERP库名].dbo.pbMoneyType),
       (SELECT COUNT(*) FROM dbo.t_bd_currency WHERE erpSourceId IS NOT NULL)
UNION ALL
SELECT 'CUSTOMER',
       (SELECT COUNT(*) FROM [ERP库名].dbo.customer),
       (SELECT COUNT(*) FROM dbo.t_bd_partner WHERE partnerType IN ('CUSTOMER','BOTH') AND erpSourceId IS NOT NULL)
UNION ALL
SELECT 'VENDOR',
       (SELECT COUNT(*) FROM [ERP库名].dbo.vendor),
       (SELECT COUNT(*) FROM dbo.t_bd_partner WHERE partnerType IN ('SUPPLIER','BOTH') AND erpSourceId IS NOT NULL);
```

差异不为 0 时，先查是否属于「按公司拆分导致的行数放大」（客户/供应商跨公司复制会多于源表行数，这是预期的，需按 `erpSourceId` 去重比对）；无法解释的差异进异常池。

---

## 六、常见坑（务必提前避开）

1. **`companyid` 宽度四处不一致**：`company.companyid` 长度 10、`vendor.companyid` 长度 4、`codeset_dl.companyid` 长度 14、`customer_ac.company` 长度 10、`customer.self_companyid` 长度 20。目标统一 `VARCHAR(10)`；导入前 `TRIM`，超长拦截进异常池，不能截断后悄悄合并。
2. **`customer` 没有 `companyid`**：只有 `self_companyid`；不按 4.8 规则定归属就导，会把客户全归到错误公司。
3. **`pbMoneyControl_hd` 没有 `companyid`**：汇率单是集团级共享单。按公司复制 vs 全局共享，必须拍板后固化；否则出现「A 公司有汇率、B 公司查不到」。
4. **`pbMoneyType.code` 实体声明长度 2**：`VND / THB / PHP` 是 3 位，先查实库 `LEN(code)`，确认没被截断或存成别的方式。
5. **两套币种并存**：`pbMoneyType`（在用） vs `t_bd_currency`（金蝶字段留表）；不确认取数源就导，会出现两套汇率/币种对不上。
6. **币种 code 与汇率 ename 要对得上**：`pbMoneyControl_dl.ename` 是代码还是名称，先用 `JOIN pbMoneyType` 验证，别直接把 `ename` 当 `currencyCode`。
7. **状态码不要猜**：`customer.status`、`vendor.STATUS/holdflag`、`pbMoneyType.status/iseffect/delmark`、`pbMoneyControl_hd.status`、`codeset_dl.display` 的取值含义全部先 `SELECT DISTINCT` 看真实值，再写 `isActive` 或筛选条件。
8. **`t_bd_currency` 名称冲突**：ERP 源表 `t_bd_currency` 与目标表同名，写 SQL 时**务必带库名前缀** `[ERP库名].dbo.t_bd_currency`，否则会读到自己。
9. **客户（`custno`）与供应商（`venno`）编码体系相互独立**：可能撞码，按 4.9 前缀规则处理，否则 `UQ_t_bd_partner_code` 会撞键。
10. **别把 ERP 机翻当翻译**：`LanguageTranHelper` 运行时机翻结果（`f_ml_get_language_res` 写入路径）不得灌进 `t_fi_mlRes`，多语言必须人工审核。
11. **`pbUser.Pwd` 绝不导入**；密码体系由新系统自己认证。
12. **时区/日期**：ERP 日期字段为 `DATETIME`，直传；空日期转 NULL，不要写 `1900-01-01`。
13. **汇率精度**：源 `FinanceRate / EstimateRate` 用 `DECIMAL`，目标 `DECIMAL(18,8)`，禁止 `float`。
14. **别漏了「公司后建账簿」这个动作**：公司导入完只是有了 `companyid`，账簿/日历/期间要在 VoionFMS 按 A1-03 建，缺账簿后面凭证挂不上去。

---

## 七、待确认清单（导入前拍板，不编造）

| 项 | 待确认内容 | 责任人 |
|---|---|---|
| 1 | `company.currency / language_n / location` 的取值域与映射（`location` 到 `VN/TH/PH/CN`；`language_n` 到 `zh-CN/en-US/vi-VN/th-TH/fil-PH`） | 开发员 A + 财务 |
| 2 | `pbMoneyType` 是否按公司分行；`code` 长度能否容纳 3 位币种 | 开发员 A（实库核实） |
| 3 | `pbMoneyControl_hd` 无 `companyid` 时：按公司复制还是全局共享 | 财务负责人 |
| 4 | 汇率单据「生效」状态码 | 开发员 A（实库取值） |
| 5 | 客户归属公司规则（`customer_ac.company` → `self_companyid` → 异常池）是否认可 | 财务负责人 |
| 6 | `vendor.companyid`（长 4）与 `vendor_company.company` 归属关系；多法人供应商是否复制多行 | 财务负责人 |
| 7 | 数据字典首批白名单 `codetype` 清单 | 财务负责人 |
| 8 | `sys_dict_multi.languse` 现用语言码与五语种映射 | 开发员 A + A2 |
| 9 | 部署形态：同实例跨库只读 / 跨实例抽取 | 运维 |
| 10 | 供应商税率取 `vatrate` 还是 `vattax`；客户/供应商撞码是否统一加前缀 | 财务负责人 |

---

## 八、Codex 任务卡（可直接复制投喂）

```text
任务：实现 ERP 基础数据导入（P0：公司账套 / 币种 / 汇率 / 数据字典）
工程根：VoionFMS（ASP.NET Core 8 Web API + Vue 3）
先读上下文：
1. 业账一体化/需求分析产出/序01_A1/A1-07_ERP基础数据导入操作指引.md
2. 业账一体化/需求分析产出/序01_A1/A1-06_VoionFMS数据库与ERP数据同步方案.md
3. 业账一体化/需求分析产出/序01_A1/A1-03_公共支持底座数据模型.md

实现步骤：
1. 按 A1-07 第三节建 t_bd_company、t_bd_currency、t_bd_exchangeRate、t_bd_dictItem（统一 8 列表头）。
2. 实现 4 个映射器（CompanyMapper / CurrencyMapper / ExchangeRateMapper / DictItemMapper），字段全部按 A1-07 第四节显式映射，禁止 SELECT *。
3. 实现幂等 MERGE（erpSourceId + companyid 为键），写 t_fi_syncLog；汇率按 SetType 分开、不混。
4. 实现预检接口：对每个对象输出「源行数 / 目标行数 / 异常行清单」，异常进异常池，不静默丢弃。
5. 新增 xUnit 用例：① 同一批重跑 3 次无重复行；② 公司本位币不在币种表时报错；③ 汇率明细币种对不上时进异常池；④ 字典只同步白名单类型。
6. 先 sp_help 核实源字段再写映射器，源库只读，禁止 INSERT/UPDATE/DELETE ERP。
编码约束：4 空格缩进、左大括号另起一行；金额/汇率 DECIMAL；不自行 svn commit / git commit。
验收标准：dotnet build -c Release 通过；xUnit 全绿；对账 SQL 跑出差异为 0（或差异有台账解释）。
```

客户 / 供应商导入（P1）另开一张卡，先读 4.8 / 4.9 与 B2-02，按同样套路实现 `PartnerMapper`、`PartnerBankMapper` 与 `FiPartnerController`，**不要与 P0 卡合并投喂**。

---

## 九、验收口径

- 公司：行数一致；每公司本位币在币种表存在；每公司完成主账簿与 1–12 期日历配置。
- 币种：每公司恰 1 个本位币；`currencyCode` 无截断、无重复。
- 汇率：`Financial` / `Estimated` 不混；历史取数 SQL 能按 `beginDate <= 业务日期` 取到最近一张；明细币种全部能对上。
- 字典：白名单类型全部导入，非白名单未进库；同 `(companyid, dictType, itemCode)` 无重复。
- 客户/供应商：行数与源表按规则对得上；客户归属公司、供应商归属公司无空值；`partnerType` 正确；`custno` / `venno` 撞码已按前缀规则处理；银行账户不漏。
- 全流程：重跑 3 次结果一致；异常池清单有财务签字处置；`t_fi_syncLog` 每次导入均有记录。

---

入口：[主页](../../../index.html) ｜ [🗺 模块关系总图](../../业账一体化_模块关系总图.html) ｜ [交付验收清单](../../业账一体化_开发需求分析勾选清单.html) ｜ [📚 文档索引](../../业账一体化_需求分析文档索引.html) ｜ [工作计划](../../业账一体化_开发需求分析工作计划.html) ｜ [A1-06 同步方案](A1-06_VoionFMS数据库与ERP数据同步方案.html) ｜ [A1-03 底座模型](A1-03_公共支持底座数据模型.html)
