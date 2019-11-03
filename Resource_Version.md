# 资源 - 版本

**建议** json 文件的命名为: `版本名字-版本号.json` (如 `minecraft-1.0.0.json`)

```json
{
  "type": "version",
  "id": "<id>",
  "version": "<version>",
  "json": <json>,
  "resources": [...<resources>],
  "urls": [...<urls>],
  "title": "<title>",
  "author": "<author>",
  "source": "<source>",
  "website": "<website>",
  "mcVersion": "<mcVersion>",
  "api": [...<api>],
  "hashes": [...<hashes>],
  "extends": <extends>,
  "updateUrl": "<updateUrl>"
}
```

### id (版本的唯一ID)

类型: 字符串

由作者填写的, 保证不会发生重复的版本ID, **建议为当前版本的包名**

### version (版本号)

类型: 字符串

当前版本号, **一定要符合 [语义化版本](https://semver.org/lang/zh-CN) 规则**

### json (用于启动游戏的json)

类型: 字符串/对象

若填写json的网络下载地址则直接从网络获取

### resources (版本内容) - 可选

类型: 字符串/资源对象数组

当前版本的版本内容, 可以填写直接资源对象, 或者资源对象的网络地址

支持: 模组对象, 资源包对象, 插件对象, 地图对象, 服务器对象

例子:

```json
[
  "http://example.com/mod1.json",
  "http://a.com/ResourcesPack.json",
  {
    "type": "mod",
    ...
  }
]
```

### urls (版本Jar的下载地址) - 可选

类型: 字符串数组

必须填写直链!

### mcVersion (支持的MC版本) - 可选, **建议填写**

类型: 符合 [语义化版本](https://semver.org/lang/zh-CN) 规则的MC版本

### title (标题) - 可选

类型: 字符串

版本的名字

### author (作者名) - 可选

类型: 字符串

作者的ID

### source (当前json的绝对网络地址) - 可选

类型: 字符串

能访问到当前json的地址, 请不要填写动态生成的地址以便第二次可以访问到

### website (作者填写的版本官网) - 可选

类型: 字符串

用于版本分享和推广

### api (支持的API) - 可选

类型: 字符串数组

```json
["fabric", "optifine"]
```

### hashes (文件的哈希值) - 可选

类型: 字符串数组

如果需要校验下载到的文件是否完整请填写文件的 **md5** 值

### extends (前置版本) - 可选

类型: 对象

```json
{
  "version1": "https://example.com/version1-0.1.0.json",
  ...
}
```

如果依赖了前置版本, 请填写 `"前置版本ID": "前置版本的网络对象(json)访问地址"`

当然, 也可以直接填写版本对象

### updateUrl (检查更新的地址) - 可选

类型: 字符串

填写的地址指向的json文件格式与本文件格式一致, 只是版本号, 下载地址和哈希值*(如果有)*不同

建议json文件命名为: `版本ID-MC版本-latest.json` (如`minecraft-1.14.x-latest.json`)

每次启动之前都会对版本进行更新检查, 如果发现了版本有新的就进行下载和安装