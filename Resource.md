# 资源

全部的资源都可以含有以下字段:

```json
{
  "id": "<id>",
  "title": "<title>",
  "author": "<author>",
  "description": "<description>",
  "time": <time>,
  "plugins": [<plugins>]
}
```

## 说明

### id (唯一ID)

类型: 字符串

由作者填写的, 保证不会发生重复的资源ID, 推荐格式为 `命名空间/资源名`, (如: `Notch/minecraft`)

### title (标题) - 可选

类型: 字符串

资源的名字

### author (作者名) - 可选

类型: 字符串

作者的ID

### description (描述) - 可选

类型: 字符串

对资源的描述或介绍

### time (发布时间) - 可选

类型: 数值

资源发布的具体时间戳

### plugins (插件列表) - 可选

类型: 对象

实例:

```json
{
  "@Apisium/plugin1": "https://example.com/plugin1.asar"
}
```