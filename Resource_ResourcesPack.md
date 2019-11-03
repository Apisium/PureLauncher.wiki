# 资源类型 - 资源包

**建议** json 文件的命名为: `资源包名字-资源包版本.json` (如 `mod1-1.0.0.json`)

```json
{
  "type": "resourcesPack",
  "id": "<id>",
  "version": "<version>",
  "urls": [...<urls>],
  "title": "<title>",
  "author": "<author>",
  "source": "<source>",
  "website": "<website>",
  "hashes": [...<hashes>],
  "extends": <extends>,
  "updateUrl": "<updateUrl>"
}
```

## 参数

### id (资源包的唯一ID)

类型: 字符串

由作者填写的, 保证不会发生重复的资源白ID

### version (资源包版本)

类型: 字符串

资源包的当前版本号, **一定要符合 [语义化版本](https://semver.org/lang/zh-CN) 规则**

### urls (资源包的下载地址)

类型: 字符串数组

必须填写直链!

### title (标题) - 可选

类型: 字符串

资源包的名字

### author (作者名) - 可选

类型: 字符串

作者的ID

### source (当前json的绝对网络地址) - 可选

类型: 字符串

能访问到当前json的地址, 请不要填写动态生成的地址以便第二次可以访问到

### website (作者填写的官网) - 可选

类型: 字符串

用于资源包分享和推广

### hashes (文件的哈希值) - 可选

类型: 字符串数组

如果需要校验下载到的文件是否完整请填写文件的 **md5** 值

### extends (前置资源包) - 可选

类型: 对象

```json
{
  "mod1": "https://example.com/mod1-0.1.0.json",
  ...
}
```

如果依赖了前置资源包, 请填写 `"前置资源包ID": "前置资源包的网络对象(json)访问地址"`

当然, 也可以直接填写资源包对象

### updateUrl (检查更新的地址) - 可选

类型: 字符串

填写的地址指向的json文件格式与本文件格式一致, 只是资源包版本, 下载地址和哈希值*(如果有)*不同

建议json文件命名为: `资源包ID-latest.json` (如`resources-latest.json`)

每次启动之前都会对资源包进行更新检查, 如果发现了版本有新的就进行下载和安装