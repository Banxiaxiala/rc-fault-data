# rc-fault-data

遥控器产线故障 & 异常案例查询工具的**数据仓库**。

这个仓库里只有静态文件，没有任何后端代码、不需要服务器、不需要 GitHub Pages 或 Actions。
车间的客户端程序（`产线故障查询_v2.7.exe`）直接用 HTTP GET 读这里的文件。

## 客户端要填的清单地址

首选（国内实测可直连）：

```
https://gcore.jsdelivr.net/gh/Banxiaxiala/rc-fault-data@main/manifest.json
```

`02-交付/update-config.json` 里预置了 4 条（gcore → testingcf → ghproxy.net → raw），
车间机器装好自带。`raw.githubusercontent.com` 在国内会被 RST，只当最后兜底。

## 仓库结构

```
manifest.json                                   ← 客户端唯一入口（清单）
packs/
└─ builtin/<内容指纹>/<packHash>.zip            ← 完整一套数据（约 514 KB）
    ├─ pack.json                                （包自述：id / version / files）
    ├─ faults.json                              40 条设备故障
    ├─ cases.json                               4 大类 / 8 个机型异常案例
    └─ images/c001_01.jpg … c004_04.jpg         17 张案例图
```

## manifest.json 是什么

```json
{
  "schemaVersion": 1,
  "appVersion": "5",
  "generatedAt": "2026-12-09T03:09:21Z",
  "packs": [
    {
      "id": "builtin",
      "version": "5c9368f05892",
      "priority": 100,
      "packHash": "sha256:d253b794…",
      "size": 526293,
      "url": "packs/builtin/5c9368f05892/d253b794….zip",
      "deps": [],
      "files": [ { "path": "cases.json", "hash": "sha256:…", "size": 20370 }, … ]
    }
  ]
}
```

- `version` 是**内容指纹**：对包内所有 `路径+哈希+大小` 再算一次 SHA-256 取前 12 位。
  内容不变就是同一个版本号，客户端直接命中本地缓存，一个字节都不下载。
- `packHash` 是 zip 文件本身的哈希，下载后校验用。
- `priority` 越大越优先；`builtin`=100，补丁包（extra）默认 200。
- `url` 写的是**相对路径**，客户端按「清单所在目录」解析，所以换域名/换账号不用改清单。

## 怎么更新数据

**不要手改这个仓库。** 数据源在本地打包器里：

1. 打开 `04-打包器/bin/rc-fault-pack.exe`，浏览器进 `http://127.0.0.1:8788/admin/`
2. 改数据 → 点「保存全部」→ 点「发布」（会重新生成 `builtin` 包和 `manifest.json`）
3. 把 `04-打包器/pub/` 的内容覆盖到本仓库，`git add -A && git commit && git push`

> 只改几条数据、不想让所有人重下 514 KB 时，可以在后台「数据包」页上传一个 extra 补丁包（几 KB），
> 客户端只会下载那个小包。

## 注意

- 仓库必须是 **public**（raw 地址匿名可读）。私有仓库的 raw 需要 token，客户端拿不到。
- raw.githubusercontent.com 单文件上限 100 MB；现在整包 514 KB。
- `manifest.json` 里的 `url` 字段仍是 raw 绝对地址（打包器「对外地址」没改），
  客户端会按镜像模板自动换域，不需要改 `pub_base`。
- CDN 缓存约 5 分钟（jsdelivr 镜像约 12 小时），`git push` 之后别指望立刻生效；
  客户端每次请求清单会带时间戳绕过缓存。
- 旧的包文件客户端会自己清理（每包保留最近 3 个版本），但**本仓库里可以只留最新一版**，历史用 git 自身记录就行。
