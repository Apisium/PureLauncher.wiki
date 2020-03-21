# Plugin_AuthlibInjector

该插件用于给服务器整合包增加 [Authlib-Injector](https://github.com/yushijinhun/authlib-injector) 支持.

## 使用

当服务器发布整合包时, 请在安装时加上宝含 `AuthlibInjector` 插件的 `plugins` 键值对, 如:

```json
{
  "type": "install",
  "resource": { "type": "Version", "version": "0.0.0", ... },
  "plugins": { "@PureLauncher/authlib-injector": "https://dl.pl.apisium.cn/resources/plugins/authlib-injector/package.json" }
}
```

当安装类型为 **Version** 的资源 *(整合包)* 时会尝试先安装 AuthlibInjector. 关于 *整合包* 的相关说明请[点击这里](https://github.com/Apisium/PureLauncher/wiki/Resource_Version).

## 整合包特别配置

整合包的配置除了 [这里](https://github.com/Apisium/PureLauncher/wiki/Resource_Version) 所注明的键值对以外还新增了一个配置项:

```json
{
  "type": "Version",
  ...,
  "yggdrasilUrl": "yggdrasil API 地址"
}
```

当用户安装整合包时会先让用户登陆, 当启动游戏时发现没有可用的账户也会要求登陆.
