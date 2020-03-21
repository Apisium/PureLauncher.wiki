# 资源类型 - 地图

**建议** json 文件的命名为: `地图名字-地图版本.json` (如 `mod1-1.0.0.json`)

```json
{
  "type": "World",
  "version": "<version>",
  "url": "<url>",
  "source": "<source>",
  "website": "<website>",
  "hash": "<hash>"
}
```

## 参数

### version (资源包版本)

类型: 字符串

资源包的当前版本号, **一定要符合 [语义化版本](https://semver.org/lang/zh-CN) 规则**

### url (资源包的下载地址)

类型: 字符串

必须填写直链!

### source (当前json的绝对网络地址) - 可选

类型: 字符串

能访问到当前json的地址, 请不要填写动态生成的地址以便第二次可以访问到

### website (作者填写的官网) - 可选

类型: 字符串

用于资源包分享和推广

### hash (文件的哈希值) - 可选

类型: 字符串

如果需要校验下载到的文件是否完整请填写文件的 **md5** 值