## 查询 Batch 料批信息

### Request

#### Header

Method: `GET`

Uri: `/batch/{batchno}`

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |
| batchno | integer | 6415 |  |

### Response

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |
| indexInDay | integer | 83 | 当天小料批总数 |
| batchIndex | object |  |  |
| batchIndex.batchno | integer | 6415 | 小料批号 |
| batchIndex.serialno | integer | 3281 | 序列号 |
| batchIndex.weighttime | string | 2017-07-01 04:25:43 | 称重时间 |
| batchIndex.starttime | string | 2017-07-01 04:30:19 | 下料开始时间 |
| batchIndex.endtime | string | 2017-07-01 04:32:15 | 下料结束时间 |
| batchIndex.typ | string | O | 料批类型 |
| batchIndex.chargeno | integer | 3090 | 大料批号 |
| batchIndex.matrixno | integer | 3281 | 矩阵号 |
| bunker | array |  | 料仓 |
| bunker.* | object |  |  |
| bunker.*.batchno | integer | 6415 |  |
| bunker.*.bunkerno | integer | 1 | 料仓号 |
| bunker.*.brandcode | string | SINTER_YARD | 物料品名 |
| bunker.*.inputtime | string | 2017-07-01 04:25:43 | 装入时间 |
| bunker.*.outputtime | string | 2017-07-01 04:30:43 | 放出时间 |
| bunker.*.weightset | integer | 12285 | 设定重量 |
| bunker.*.weightwet | integer | 12201 | 湿重 |
| bunker.*.weightdry | integer | 12201 | 干重 |
| bunker.*.moisture | integer | 0 | 水分 |
| bunker.*.err | integer | 18 | 误差 |
| bunker.*.speed | float | 937.9705 | 下料速度 |
| bunker.*.stackno | string | DC004 | 堆号 |
| materials | array |  | 物料 |
| materials.* | object |  |  |
| materials.*.batchno | integer | 6415 |  |
| materials.*.brandcode | string | FLUX_GN_DC |  |
| materials.*.weightset | integer | 1600 |  |
| materials.*.weightwet | float | 1607.07678 |  |
| materials.*.weightdry | float | 1607.07678 |  |
| materials.*.moisture | float | 0 |  |
| materials.*.anaid |  | null | 分析号 |
| distributions | array |  | 布料 |
| distributions.* | object |  |  |
| distributions.*.batchno | integer | 6415 |  |
| distributions.*.position | integer | 1 | 档位 |
| distributions.*.typ | string | 1 | 料批类型 |
| distributions.*.angleset | integer | 20 | 设定角度 |
| distributions.*.angleact | integer | 0 | 实际角度 |
| distributions.*.roundset | integer | 0 | 设定圈数 |
| distributions.*.roundact | integer | 0 | 实际圈数 |
| distributions.*.weightset | integer | 0 | 设定重量 |
| distributions.*.weightact | integer | 0 | 实际重量 |

### Example

request: GET `/batch/6415`

response: 200 OK

```json
{
    "data": {
        "indexInDay": 83,
        "batchIndex": {
            "batchno": 6415,
            "serialno": 3000,
            "weighttime": 1498854343000,
            "starttime": 1498854619000,
            "endtime": 1498854735000,
            "typ": "O",
            "chargeno": 3090,
            "matrixno": 3281
        },
        "bunker": [
            {
                "batchno": 6415,
                "bunkerno": 1,
                "brandcode": "SINTER_YARD_TEST",
                "inputtime": 1498854343000,
                "outputtime": 1498854643000,
                "weightset": 12205,
                "weightwet": 12201,
                "weightdry": 12201,
                "moisture": 0,
                "err": 18,
                "speed": 937.9705,
                "stackno": "DC004"
            },
            {
                "batchno": 6415,
                "bunkerno": 2,
                "brandcode": "SINTER_YARD",
                "inputtime": 1498854343000,
                "outputtime": 1498854643000,
                "weightset": 12285,
                "weightwet": 12298.34179,
                "weightdry": 12298.34179,
                "moisture": 0,
                "err": -13,
                "speed": 937.97052,
                "stackno": "DB004"
            },
            {
                "batchno": 6415,
                "bunkerno": 3,
                "brandcode": "SINTER_YARD",
                "inputtime": 1498854343000,
                "outputtime": 1498854643000,
                "weightset": 12285,
                "weightwet": 12291.45312,
                "weightdry": 12291.45312,
                "moisture": 0,
                "err": 3,
                "speed": 949.8422,
                "stackno": "NONE"
            }
        ],
        "materials": [
            {
                "batchno": 6415,
                "brandcode": "FLUX_GN_DC",
                "weightset": 1600,
                "weightwet": 1607.07678,
                "weightdry": 1607.07678,
                "moisture": 0,
                "anaid": null
            },
            {
                "batchno": 6415,
                "brandcode": "FLUX_LIS_CA",
                "weightset": 800,
                "weightwet": 793.80249,
                "weightdry": 793.80249,
                "moisture": 0,
                "anaid": null
            },
            {
                "batchno": 6415,
                "brandcode": "ORE_R.T.P_B",
                "weightset": 9500,
                "weightwet": 9487.54833,
                "weightdry": 9487.54833,
                "moisture": 0,
                "anaid": null
            }
        ],
        "distributions": [
            {
                "batchno": 6415,
                "position": 1,
                "typ": "1",
                "angleset": 20,
                "angleact": 0,
                "roundset": 0,
                "roundact": 0,
                "weightset": 0,
                "weightact": 0
            },
            {
                "batchno": 6415,
                "position": 2,
                "typ": "1",
                "angleset": 20,
                "angleact": 0,
                "roundset": 0,
                "roundact": 0,
                "weightset": 0,
                "weightact": 0
            }
        ]
    }
}
```

## 搜索 Batch 料批信息(根据区间)

### Request

#### Header

Method: `GET`

Uri: `/batches/interval/{min}/{max}`

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |

### Response

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |

### Example

request: GET `/batches/interval/1/10`

response: 200 OK (无数据?)

```json
[]
```

request: GET `/batches/interval/1/10000`

response: 500 Internal Server Error (无法查询?)

```json
{
    "errorString": null
}
```


## 新增 Batch 料批信息

### Request

#### Header

Method: `POST`

Uri: `/batch`

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |
| indexInDay | integer | 83 |  |
| batchIndex | object |  |  |
| batchIndex.batchno | integer | 6415 |  |
| batchIndex.serialno | integer | 3281 |  |
| batchIndex.weighttime | string | 2017-07-01 04:25:43 |  |
| batchIndex.starttime | string | 2017-07-01 04:30:19 |  |
| batchIndex.endtime | string | 2017-07-01 04:32:15 |  |
| batchIndex.typ | string | O |  |
| batchIndex.chargeno | integer | 3090 |  |
| batchIndex.matrixno | integer | 3281 |  |
| bunker | array |  | 料仓 |
| bunker.* | object |  |  |
| bunker.*.batchno | integer | 6415 |  |
| bunker.*.bunkerno | integer | 1 |  |
| bunker.*.brandcode | string | SINTER_YARD |  |
| bunker.*.inputtime | string | 2017-07-01 04:25:43 |  |
| bunker.*.outputtime | string | 2017-07-01 04:30:43 |  |
| bunker.*.weightset | integer | 12285 |  |
| bunker.*.weightwet | integer | 12201 |  |
| bunker.*.weightdry | integer | 12201 |  |
| bunker.*.moisture | integer | 0 |  |
| bunker.*.err | integer | 18 |  |
| bunker.*.speed | float | 937.9705 |  |
| bunker.*.stackno | string | DC004 |  |
| materials | array |  | 物料 |
| materials.* | object |  |  |
| materials.*.batchno | integer | 6415 |  |
| materials.*.brandcode | string | FLUX_GN_DC |  |
| materials.*.weightset | integer | 1600 |  |
| materials.*.weightwet | float | 1607.07678 |  |
| materials.*.weightdry | float | 1607.07678 |  |
| materials.*.moisture | float | 0 |  |
| materials.*.anaid |  | null |  |
| distributions | array |  | 布料 |
| distributions.* | object |  |  |
| distributions.*.batchno | integer | 6415 |  |
| distributions.*.position | integer | 1 |  |
| distributions.*.typ | string | 1 |  |
| distributions.*.angleset | integer | 20 |  |
| distributions.*.angleact | integer | 0 |  |
| distributions.*.roundset | integer | 0 |  |
| distributions.*.roundact | integer | 0 |  |
| distributions.*.weightset | integer | 0 |  |
| distributions.*.weightact | integer | 0 |  |

### Response

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |

### Example

request: POST `/batch`

```json
{
    "indexInDay": 83,
    "batchIndex": {
        "batchno": 6417,
        "serialno": 3281,
        "weighttime": "2017-07-01 04:25:43",
        "starttime": "2017-07-01 04:30:19",
        "endtime": "2017-07-01 04:32:15",
        "typ": "O",
        "chargeno": 3090,
        "matrixno": 3281
    },
    "bunker": [
        {
            "batchno": 6417,
            "bunkerno": 1,
            "brandcode": "SINTER_YARD_TEST",
            "inputtime": "2017-07-01 04:25:43",
            "outputtime": "2017-07-01 04:30:43",
            "weightset": 12205,
            "weightwet": 12201,
            "weightdry": 12201,
            "moisture": 0,
            "err": 18,
            "speed": 937.9705,
            "stackno": "DC004"
        }
    ],
    "materials": [
        {
            "batchno": 6417,
            "brandcode": "FLUX_GN_DC",
            "weightset": 1600,
            "weightwet": 1607.07678,
            "weightdry": 1607.07678,
            "moisture": 0,
            "anaid": null
        }
    ],
    "distributions": [
        {
            "batchno": 6417,
            "position": 1,
            "typ": "1",
            "angleset": 20,
            "angleact": 0,
            "roundset": 0,
            "roundact": 0,
            "weightset": 0,
            "weightact": 0
        }
    ]
}
```

response: 200 OK (新增后无法查询?)

```true```


## 修改 Batch 料批信息

### Request

#### Header

Method: `PUT`

Uri: `/batch`

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |
| indexInDay | integer | 83 |  |
| batchIndex | object |  |  |
| batchIndex.batchno | integer | 6415 |  |
| batchIndex.serialno | integer | 3281 |  |
| batchIndex.weighttime | string | 2017-07-01 04:25:43 |  |
| batchIndex.starttime | string | 2017-07-01 04:30:19 |  |
| batchIndex.endtime | string | 2017-07-01 04:32:15 |  |
| batchIndex.typ | string | O |  |
| batchIndex.chargeno | integer | 3090 |  |
| batchIndex.matrixno | integer | 3281 |  |
| bunker | array |  | 料仓 |
| bunker.* | object |  |  |
| bunker.*.batchno | integer | 6415 |  |
| bunker.*.bunkerno | integer | 1 |  |
| bunker.*.brandcode | string | SINTER_YARD |  |
| bunker.*.inputtime | string | 2017-07-01 04:25:43 |  |
| bunker.*.outputtime | string | 2017-07-01 04:30:43 |  |
| bunker.*.weightset | integer | 12285 |  |
| bunker.*.weightwet | integer | 12201 |  |
| bunker.*.weightdry | integer | 12201 |  |
| bunker.*.moisture | integer | 0 |  |
| bunker.*.err | integer | 18 |  |
| bunker.*.speed | float | 937.9705 |  |
| bunker.*.stackno | string | DC004 |  |
| materials | array |  | 物料 |
| materials.* | object |  |  |
| materials.*.batchno | integer | 6415 |  |
| materials.*.brandcode | string | FLUX_GN_DC |  |
| materials.*.weightset | integer | 1600 |  |
| materials.*.weightwet | float | 1607.07678 |  |
| materials.*.weightdry | float | 1607.07678 |  |
| materials.*.moisture | float | 0 |  |
| materials.*.anaid |  | null |  |
| distributions | array |  | 布料 |
| distributions.* | object |  |  |
| distributions.*.batchno | integer | 6415 |  |
| distributions.*.position | integer | 1 |  |
| distributions.*.typ | string | 1 |  |
| distributions.*.angleset | integer | 20 |  |
| distributions.*.angleact | integer | 0 |  |
| distributions.*.roundset | integer | 0 |  |
| distributions.*.roundact | integer | 0 |  |
| distributions.*.weightset | integer | 0 |  |
| distributions.*.weightact | integer | 0 |  |

### Response

#### Body

| 字段 | 类型 | 示例值 | 注释 |
| --- | --- | --- | --- |

### Example

request: PUT `/batch`

```json
{
    "indexInDay": 83,
    "batchIndex": {
        "batchno": 6415,
        "serialno": 3281,
        "weighttime": "2017-07-01 04:25:43",
        "starttime": "2017-07-01 04:30:19",
        "endtime": "2017-07-01 04:32:15",
        "typ": "O",
        "chargeno": 3090,
        "matrixno": 3281
    },
    "bunker": [
        {
            "batchno": 6415,
            "bunkerno": 1,
            "brandcode": "SINTER_YARD_TEST",
            "inputtime": "2017-07-01 04:25:43",
            "outputtime": "2017-07-01 04:30:43",
            "weightset": 12205,
            "weightwet": 12201,
            "weightdry": 12201,
            "moisture": 0,
            "err": 18,
            "speed": 937.9705,
            "stackno": "DC004"
        }
    ],
    "materials": [
        {
            "batchno": 6415,
            "brandcode": "FLUX_GN_DC",
            "weightset": 1600,
            "weightwet": 1607.07678,
            "weightdry": 1607.07678,
            "moisture": 0,
            "anaid": null
        }
    ],
    "distributions": [
        {
            "batchno": 6415,
            "position": 1,
            "typ": "1",
            "angleset": 20,
            "angleact": 0,
            "roundset": 0,
            "roundact": 0,
            "weightset": 0,
            "weightact": 0
        }
    ]
}
```

response: 200 OK

```true```
