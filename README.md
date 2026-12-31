# Spout Releases

This repository hosts packaged Spout release binaries for macOS.

No Spout source code is stored here. GitHub adds automatic Source code (zip/tar.gz) links to every release; those archives contain only this README.

## 首次打开 / First Launch

从 GitHub 下载 DMG 后，先将 `Spout.app` 拖入「应用程序」文件夹。首次打开如果提示「无法验证开发者」或「Apple 无法验证此 App 是否包含恶意软件」，任选一种方式打开：

1. 右键点击 `Spout.app` →「打开」→「仍要打开」。
2. 打开「系统设置 → 隐私与安全性」，在安全性区域点「仍要打开」。
3. 终端执行（只清 quarantine，不要用 `xattr -cr`）：

```sh
xattr -dr com.apple.quarantine /Applications/Spout.app
open /Applications/Spout.app
```

`xattr -cr` 会清掉 Spout 的代码签名扩展属性，导致签名校验和自动更新失败，不要使用。
