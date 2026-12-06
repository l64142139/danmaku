# danmaku

弹幕网页源接口包（dist 构建产物），四个文件必须同批更新：

| 文件 | 说明 |
|---|---|
| `index.js` | 源主文件（接口入口） |
| `index.js.md5` | 主文件 MD5，客户端校验用 |
| `index.config.js` | 源配置（主题色、customSpiders 等） |
| `index.config.js.md5` | 配置 MD5 |

## 接口地址

主用：

```
https://raw.githubusercontent.com/l64142139/danmaku/main/index.js
```

国内 raw 不通时换镜像前缀：

```
https://gh-proxy.com/https://raw.githubusercontent.com/l64142139/danmaku/main/index.js
```

## 怎么更新

1. 本地重新构建出 `dist.zip`（内含上面四个文件）。
2. 把 zip 传到一个 GitHub 能访问的直链。
3. 打开 Actions → `publish-bundle` → Run workflow，填入 `zip_url`。
4. 跑完后 raw 链接自动更新，无需改客户端。

> 注意：`index.js.md5` 是按 `index.js` 计算出来的，两个文件必须来自同一次构建，否则客户端 MD5 校验失败。

当前构建 MD5：`42054c58c4b711e31702728e74528d7f`（index.js）
