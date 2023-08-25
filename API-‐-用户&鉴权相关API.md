# 用户相关接口
## 获取用户信息
`GET /api/user`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`id`|`int`|是|用户ID|
|`username`|`string`|是|用户名|

* 优先使用`id`查找用户，其次使用`username`，如都未指定，则返回当前登录用户的信息。
* [返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/user.ts/~/BUser)
## 新建/更新用户
`PUT /api/user`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`name`|`string`|否|用户名|
|`password`|`string`|否|明文密码|
|`is_admin`|`boolean`|是|是否设为管理员，默认为`false`(`0`)|
|`permissions`|`int`([UserPermission](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/db.ts/~/UserPermission))|是|用户权限，非管理员默认为无(`0`)，管理员强制为全部|

* 返回值为用户ID