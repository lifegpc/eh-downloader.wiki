## 获取画廊信息
`GET /api/gallery/[gid]`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`[gid]`|`int`|否|画廊ID|

* [返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/gallery.ts/~/GalleryData)
## 列出已有的画廊
`GET /api/gallery/list`
|参数名字|参数类型|可选|描述|
|:-:|:-:|:-:|:-:|
|`all`|`boolean`|是|是否返回所有画廊，默认为`false`(`0`)|
|`offset`|`int`|是|偏移量，默认为`0`|
|`limit`|`int`|是|最大返回数量，默认为`20`|
|`fields`|`string`|是|指定要返回的字段列表，用`,`分隔，默认为全部字段（允许的字段列表见[代码](https://github.com/lifegpc/eh-downloader/blob/master/routes/api/gallery/list.ts#L6)）|
* 如果`all`设置为`true`，将忽略`offset`和`limit`。
* [返回类型](https://docland.lifegpc.com/https://raw.githubusercontent.com/lifegpc/eh-downloader/004942ab22e57b6edfcc8cab44c617e921c6f02b/server/gallery.ts/~/GalleryListResult)
