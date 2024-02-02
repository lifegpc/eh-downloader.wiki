# 用户相关接口
## 获取用户信息
`GET /api/user`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`id`|`int`|是|用户ID|
|`username`|`string`|是|用户名|

* 优先使用`id`查找用户，其次使用`username`，如都未指定，则返回当前登录用户的信息。
* [返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/user.ts/~/BUser)
## 新建用户
`PUT /api/user`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`name`|`string`|否|用户名|
|`password`|`string`|否|明文密码|
|`is_admin`|`boolean`|是|是否设为管理员，默认为`false`(`0`)|
|`permissions`|`int`([UserPermission](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/db.ts/~/UserPermission))|是|用户权限，非管理员默认为无(`0`)，管理员强制为全部|

* 返回值为用户ID
# 鉴权相关接口
## 新建Token（用户登录）
`PUT /api/token`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`username`|`string`|否|用户名|
|`password`|`string`|否|base64编码的经过处理的密码|
|`t`|`int`|否|当前的时间戳，单位为ms|
|`set_cookie`|`boolean`|是|是否使用`Set-Cookie`设置Cookie，默认为`false`(`0`)|
|`http_only`|`boolean`|是|设置Cookie的`httpOnly`属性，默认为`true`(`1`)|
|`secure`|`boolean`|是|设置Cookie的`secure`属性，默认为`false`(`0`)|
|`client`|`string`|是|客户端名字|
|`device`|`string`|是|设备名称，浏览器可使用浏览器名称和版本号|
|`client_version`|`string`|是|客户端版本号|
|`client_platform`|`string`|是|客户端平台，例如`web`, `android`, `ios`, `windows`, `linux`, `macos`等。|

* 返回新的Token信息。（[返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/80ad61f3e55c0690d05a20c1e419e1d244a61615/db.ts/~/Token)）
* 该接口无需鉴权。
### 如何生成经过处理的密码
```js
import pbkdf2Hmac from "pbkdf2-hmac";
const password = "PASSWORD";
// 当前的时间戳，需要包含在请求中
const t = (new Date()).getTime();
const p = new Uint8Array(await pbkdf2Hmac(password, "eh-downloader-salt", 210000, 64, "SHA-512"));
// 经过处理的密码
const p2 = new Uint8Array(await pbkdf2Hmac(p, t.toString(), 1000, 64, "SHA-512"));
```
## 获取Token信息
`GET /api/token`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`token`|`string`|是|Token|
* 若未指定，将使用鉴权使用的token。
## 删除Token（退出登录）
`DELETE /api/token`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`token`|`string`|是|Token|
* 若未指定，将使用鉴权使用的token。
# 鉴权方式
例如token为`1234`
```shell
# 通过Cookie鉴权
curl "$hostname/api/user" -H "Cookie: token=1234"
# 通过HTTP自定义头部鉴权
curl "$hostname/api/user" -H "X-Token: 1234"
```
