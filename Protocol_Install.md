# 协议 - 安装

```json
{
  "type": "install",
  "data": [...<data>]
}
```

## 参数

### data

类型: 数组<字符串/对象>

若数组中的值是网络对象的网址字符串, 则自动从网络获取, 若为对象则直接读取

例子:

```json
[
  "https://example.com/1.14.4.json",
  "http://example.net/mod1.json",
  {
    "type": "mod",
    "urls": ["https://example.com/mod.jar"]
  }
]
```