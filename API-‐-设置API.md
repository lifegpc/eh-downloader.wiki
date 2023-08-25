# 设置接口
## 获取设置
`GET /api/config`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`current`|`boolean`|是|是否返回服务器目前正在使用的设置，默认为`false`(`0`)|
|`type`|`"ws" \| null`|是|设置为`"ws"`来使用WebSocket通知客户端新的设置，默认为`null`，仅当`current`为`true`时生效|

* 非WebSocket请求[返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/config.ts/~/ConfigType)
* WebSocket服务器发送的[类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/config.ts/~/ConfigSeverSocketData)，客户端发送的[类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/config.ts/~/ConfigClientSocketData)
## 更新设置
`POST /api/config`

* Content-Type 应设置为 `application/json`
* 内容应为 `Record<string, any>`， 例如：
```json
{ "cookie": "New Cookie", "hostname": "0.0.0.0" }
```
* 返回示例
```json
{"is_unsafe": false}
```
若`is_unsafe`为`true`，则更新的设置中包含需要下次启动才能生效的设置。