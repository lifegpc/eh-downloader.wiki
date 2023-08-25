# 文件接口
## 获取文件/文件元数据
`GET /api/file/[id]`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`[id]`|`int`|否|文件ID|
|`data`|`boolean`|是|是否返回文件元数据，默认为`false`(`0`)|
## 根据页面token获取文件列表
`GET /api/files/[token]`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`[token]`|`string`|否|token，多个token可用`,`分隔|
