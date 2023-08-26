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
## 获取随机文件
`GET /api/file/random`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`is_nsfw`|`boolean`|是|按是否为NSFW筛选，默认为不筛选|
|`is_ad`|`boolean`|是|按是否为广告筛选，默认为不筛选|
|`thumb`|`boolean`|是|是否返回缩略图，默认为`false`(`0`)|
# 页面元数据相关接口
## 获取页面元数据
`GET /api/filemeta/[token]` 或 `GET /api/filemeta`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`[token]`/`token`|`string`|否|页面token|
## 覆盖页面元数据
`PUT /api/filemeta`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`token`|`string`|是|页面token|
|`gid`|`int`|是|从画廊ID确定要覆盖的页面|
|`is_nsfw`|`boolean`|否|图片是否NSFW|
|`is_ad`|`boolean`|否|图片是否为广告|
|`tokens`|`string`(JSON为`string[]`)|是|以`,`分隔的多个页面token|
|`excludes`|`string`(JSON为`string[]`)|是|以`,`分隔的多个需要排除的页面token|
* `excludes` 仅当 `gid` 指定时有效。
* 优先级为 `token` > `gid` > `tokens`。
* 该接口接受JSON数据，需要将`Content-Type`设为`application/json`。
