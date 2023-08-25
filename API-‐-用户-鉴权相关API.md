# 用户相关接口
## 获取用户信息
`GET /api/user`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`id`|`int`|是|用户ID|
|`username`|`string`|是|用户名|

* 优先使用`id`查找用户，其次使用`username`，如都未指定，则返回当前登录用户的信息。
* [返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/user.ts/~/BUser)
