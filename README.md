# rc-fault-data

遥控器产线故障 & 异常案例查询工具的**数据仓库**。

这个仓库里只有静态文件，没有任何后端代码、不需要服务器、不需要 GitHub Pages 或 Actions。
车间的客户端程序（`产线故障查询_v2.8.exe` / `产线故障查询_v2.8_android_arm64.apk`）直接用 HTTP GET 读这里的文件。

## 客户端要填的清单地址

首选（国内实测可直连、**不缓存**）：

```
https://ghproxy.net/https://raw.githubusercontent.com/Banxiaxiala/rc-fault-data/main/manifest.json
```

`02-交付/update-config.json` 里预置了 5 条（ghproxy.net → gcore → gh-proxy.com → testingcf → raw），
车间机器装好自带。`raw.githubusercontent.com` 在国内会被 RST，只当最后兜底。

> **为什么 ghproxy 排第一**：jsdelivr 免费版对 `@main`（分支）有约 12 小时强缓存，
> 实测刚推上去的数据版本，三个 jsdelivr 域还返回上一天的旧清单，且 `purge` 刷不掉。
> ghproxy 原样代理 raw、不缓存，推完即生效。

## 仓库结构

```
manifest.json                                   ← 客户端唯一入口（清单）
data/                                           ← 编辑器直接读写的平铺目录（也方便网页直接看）
├─ faults.json                                 40 条设备故障
├─ cases.json                                  4 大类 / 8 个机型异常案例
└─ images/c001_01.jpg … c004_04.jpg            17 张案例图
packs/
└─ builtin/<内容指纹>/<packHash>.zip            ← 完整一套数据（约 514 KB）
    ├─ pack.json                                （包自述：id / version / files）
    ├─ faults.json
    ├─ cases.json
    └─ images/…
```

## manifest.json 是什么

```json
{
  "schemaVersion": 1,
  "appVersion": "16",
  "generatedAt": "2026-12-09T07:02:40Z",
  "packs": [
    {
      "id": "builtin",
      "version": "bc202ecd17c8",
      "priority": 100,
      "packHash": "sha256:41f8ebce…",
      "size": 526339,
      "url": "packs/builtin/bc202ecd17c8/41f8ebce….zip",
      "deps": [],
      "files": [ { "path": "cases.json", "hash": "sha256:…", "size": 20610 }, … ]
    }
  ]
}
```

- `version` 是**内容指纹**：对包内所有 `路径+哈希+大小` 再算一次 SHA-256 取前 12 位。
  内容不变就是同一个版本号，客户端直接命中本地缓存，一个字节都不下载。
- `packHash` 是 zip 文件本身的哈希，下载后校验用。
- `priority` 越大越优先；`builtin`=100，补丁包（extra）默认 200。
- `url` 写的是**相对路径**（相对 `manifest.json` 所在目录），所以换域名/换账号不用改清单。
- 没有 `enabled` 字段：停用的包直接不出现在 `packs[]` 里。

## 怎么更新数据

**不要手改这个仓库。** 数据源在本地编辑器里（v3.0 起它直接跟 GitHub 对话，不再经手本地副本）：

1. 双击 `04-打包器/bin/rc-fault-pack.exe`
2. 点「仅拉取」拿最新 → 改数据 → 第二行填改动说明
3. 点「同步（拉取 → 上传）」，它自己打包、只传变化的文件、一次提交

命令行等价：

```powershell
04-打包器/bin/rc-fault-pack.exe sync --note "新增 F041 不出料"
```

> 只改几条数据、不想让所有人重下 514 KB 时，可以在「数据包」页加一个 extra 补丁包（几 KB），
> 客户端只会下载那个小包。
>
> 本目录（`07-数据仓库/`）现在是**只读参照副本**，用来 `git log` 看历史、或者在断网时手查内容；
> 日常同步不需要它。想让它跟上，`git pull --ff-only` 即可。

## 注意

- 仓库必须是 **public**（raw 地址匿名可读）。私有仓库的 raw 需要 token，客户端拿不到。
- raw.githubusercontent.com 单文件上限 100 MB；现在整包 514 KB。
- `manifest.json` 里的 `url` 字段是 raw 绝对地址，客户端会按镜像模板自动换域，
  所以换域名不需要改清单。
- 客户端每次请求清单会带时间戳绕过 CDN 缓存；但 **jsdelivr 的强缓存绕不过**（约 12 小时），
  所以清单首选 ghproxy。
- 旧的包文件客户端会自己清理（每包保留最近 3 个版本），但**本仓库里可以只留最新一版**，历史用 git 自身记录就行。
