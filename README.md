# 自建常用源（LiveContainer / SideStore）

这是给 LiveContainer 和 SideStore 用的自建源，结构如下：

```
apps.json          源清单（客户端读取的就是它）
icons/             应用图标（1024 或 512 png）
ipas/              安装包，文件名带版本号
```

添加源地址：`https://<用户名>.github.io/<仓库名>/apps.json`

## 加一个新版本

以 Kazumi 为例，上游发了 2.5.0：

1. 下载新包，放到 `ipas/`，命名 `Kazumi-2.5.0.ipa`（旧包先留着，方便回退）。
2. 从新包 Info.plist 读出 `CFBundleShortVersionString`、`CFBundleVersion`、以及文件字节数。
3. 编辑 `apps.json` 里 Kazumi 这一项：
   - 在 `versions` 数组**最前面**插入一条新记录（version / buildVersion / date / size / minOSVersion / downloadURL）。
   - 把 App 顶层的 `downloadURL` 也改成新包地址。
4. 提交推送，手机上在源页面下拉刷新即可看到更新。

## 注意

- `size` 必须是字节数，精确到 byte。
- `bundleIdentifier` / `version` / `buildVersion` 必须和包内 Info.plist 完全一致，别加 `v` 前缀。
- 单文件不能超过 100MB（GitHub 限制），当前所有包都在 61MB 以内。
- `versions` 保持新到旧排序，客户端默认把第一项当作最新版。
