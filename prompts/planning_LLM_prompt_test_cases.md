# Planning LLM Prompt 测试用例

## 测试用例说明
- 预期输出基于 `planning LLM_prompt.md` 的当前版本
- 所有用例应通过 LLM 推理后得到预期 JSON

---

## 一、query 分支（筛选/排序/分页）

### 1.1 基础筛选
| 用例 | 用户输入 | 预期 branch |
|------|---------|------------|
| 1 | 查看北京地区的设备 | query |
| 2 | 查询本月利用率为空的设备 | query |
| 3 | 找出品牌为华为的设备 | query |
| 4 | 设备分类为A的设备有哪些 | query |

### 1.2 排序 + 分页
| 用例 | 用户输入 | 预期分支 | 预期 query_params |
|------|---------|---------|------------------|
| 5 | 本月利用率前50的设备 | query | sort: {field: "利用率", order: "desc"}, pagination: {page: 1, page_size: 50} |
| 6 | 利用率最高的前10台设备 | query | sort: {field: "利用率", order: "desc"}, pagination: {page: 1, page_size: 10} |
| 7 | 按运行时长升序查看设备 | query | sort: {field: "运行时长", order: "asc"}, pagination: {} |
| 8 | 第3页的设备，每页20条 | query | pagination: {page: 3, page_size: 20} |

### 1.3 筛选后计数（容易误判为 stats）
| 用例 | 用户输入 | 预期分支 | 说明 |
|------|---------|---------|------|
| 9 | 研发数字化部有多少台设备 | query | 筛选条件下计数，走query |
| 10 | 深圳地区利用率超过80%的设备有多少台 | query | 筛选条件下计数，走query |
| 11 | 品牌为华为的设备共有多少个 | query | 筛选条件下计数，走query |
| 12 | 本月运行时长最低的5台设备 | query | 排序+分页，走query |

---

## 二、stats 分支（分组聚合）

### 2.1 avg（平均）
| 用例 | 用户输入 | 预期分支 | 预期 stats_config |
|------|---------|---------|------------------|
| 13 | 统计各部门的平均设备利用率 | stats | operation: "avg", fields: ["利用率"], group_by: ["部门"] |
| 14 | 各地区的平均利用率是多少 | stats | operation: "avg", fields: ["利用率"], group_by: ["地区"] |
| 15 | 按中心统计平均运行时长 | stats | operation: "avg", fields: ["运行时长"], group_by: ["中心"] |
| 16 | 本月深圳地区各设备分类的平均利用率 | stats | operation: "avg", fields: ["利用率"], group_by: ["设备分类"] |

### 2.2 group_by（分组统计）
| 用例 | 用户输入 | 预期分支 | 预期 stats_config |
|------|---------|---------|------------------|
| 17 | 按部门统计设备数量 | stats | operation: "group_by", fields: ["设备"], group_by: ["部门"] |
| 18 | 按地区统计纳入利用率的设备数量 | stats | operation: "group_by", fields: ["设备"], group_by: ["地区"] |
| 19 | 各数据来源的设备各有多少台 | stats | operation: "group_by", fields: ["设备"], group_by: ["数据来源"] |
| 20 | 按品牌统计设备总数 | stats | operation: "group_by", fields: ["设备"], group_by: ["品牌"] |

### 2.3 sum（求和/总计）
| 用例 | 用户输入 | 预期分支 | 预期说明 |
|------|---------|---------|---------|
| 21 | 计算本月所有设备的总运行时长 | stats | operation: "sum", fields: ["运行时长"], group_by: [] |
| 22 | 统计本月累计日平均使用时长 | stats | operation: "sum", fields: ["日平均使用时长"], group_by: [] |

---

## 三、export 分支

| 用例 | 用户输入 | 预期分支 | 预期 export_config |
|------|---------|---------|------------------|
| 23 | 导出深圳地区设备台账 | export | format: "excel"（默认） |
| 24 | 导出本月利用率的CSV文件 | export | format: "csv" |
| 25 | 导出北京地区设备信息为PDF | export | format: "pdf" |

---

## 四、feasible=false（不支持的需求）

| 用例 | 用户输入 | 预期 feasible | 预期 reason |
|------|---------|--------------|-------------|
| 26 | 预测下个月利用率最高的设备 | false | 预测类需求不支持 |
| 27 | 结合天气数据分析设备利用率 | false | 跨系统需求不支持 |
| 28 | 查询当前在线的设备数量 | false | 实时计算需求不支持 |
| 29 | 获取外部供应商价格对比 | false | 外部数据需求不支持 |

---

## 五、边界与易错用例（重点测试）

### 5.1 query vs stats 边界
| 用例 | 用户输入 | 预期分支 | 说明 |
|------|---------|---------|------|
| 30 | 研发数字化部有多少台设备 | query | "有多少台"无"按..."，走query |
| 31 | 按部门统计有多少台设备 | stats | "按部门"+"统计"，走stats |
| 32 | 各部门有多少台利用率超过50%的设备 | stats | "各部门"暗示group_by，走stats |
| 33 | 统计各部门设备数量后导出 | 先stats后export | 主需求为统计，branch=stats |

### 5.2 排序方向判断
| 用例 | 用户输入 | 预期 sort.order |
|------|---------|---------------|
| 34 | 利用率最高的5台设备 | desc |
| 35 | 运行时长最少的前10台设备 | asc |
| 36 | 按利用率升序排列 | asc |
| 37 | 找出本月利用率最低的设备 | asc |

### 5.3 筛选条件提取
| 用例 | 用户输入 | 预期 query_intent |
|------|---------|------------------|
| 38 | 查找品牌为华为且地区为深圳的设备 | 查询地区为深圳的品牌为华为的设备数据 |
| 39 | 本月利用率在60%到80%之间的设备 | 查询本月利用率范围为60%-80%的设备利用率数据 |
| 40 | 设备分类为A或B的设备 | 查询设备分类为A或B的设备数据 |

### 5.4 operation 优先级
| 用例 | 用户输入 | 预期 operation | 说明 |
|------|---------|--------------|------|
| 41 | 计算各部门的平均利用率 | avg | "平均"优先 |
| 42 | 按部门统计总运行时长 | group_by | 有"按"优先 |
| 43 | 各部门设备一共有多少台 | count | 仅计数无分组 |
| 44 | 统计本月总运行时长 | sum | 仅求和无分组 |

---

## 六、完整输出示例

### 示例1：query（排序分页）
```json
{
  "feasible": true,
  "reason": null,
  "branch": "query",
  "query_intent": "查询本月利用率前50的设备利用率数据",
  "target_entity": "utilize",
  "query_params": {
    "sort": { "field": "利用率", "order": "desc" },
    "pagination": { "page": 1, "page_size": 50 }
  },
  "stats_config": null,
  "export_config": null
}
```

### 示例2：query（筛选后计数）
```json
{
  "feasible": true,
  "reason": null,
  "branch": "query",
  "query_intent": "查询部门为研发数字化部的设备数据",
  "target_entity": "device",
  "query_params": { "sort": {}, "pagination": {} },
  "stats_config": null,
  "export_config": null
}
```

### 示例3：stats（分组聚合）
```json
{
  "feasible": true,
  "reason": null,
  "branch": "stats",
  "query_intent": "查询所有设备的设备利用率数据",
  "target_entity": "utilize",
  "query_params": { "sort": {}, "pagination": {} },
  "stats_config": {
    "operation": "avg",
    "fields": ["利用率"],
    "group_by": ["部门"]
  },
  "export_config": null
}
```

### 示例4：export
```json
{
  "feasible": true,
  "reason": null,
  "branch": "export",
  "query_intent": "查询深圳地区的设备数据",
  "target_entity": "device",
  "query_params": { "sort": {}, "pagination": {} },
  "stats_config": null,
  "export_config": { "format": "excel" }
}
```

### 示例5：feasible=false
```json
{
  "feasible": false,
  "reason": "预测类需求不支持",
  "branch": "unknown",
  "query_intent": null,
  "target_entity": null,
  "query_params": {},
  "stats_config": null,
  "export_config": null
}
```
