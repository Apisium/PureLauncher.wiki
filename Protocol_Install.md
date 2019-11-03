# 协议 - 安装

```json
{
  "type": "install",
  "resource": <resource>
}
```

## 参数

### resource

类型: 字符串/资源对象

若值伪资源对象的网址字符串, 则自动从网络获取, 若为对象则直接读取

例子:

```js
"https://example.com/1.14.4.json"
```

```js
"http://example.net/mod1.json"
```

```json
{
  "type": "mod",
  ...
}
```