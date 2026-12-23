# OMK-update

OMK 合并修改版云更新通道（作者 kimi3.2，模块版本 1.0）。

## 发新版步骤
1. 修改模块版本号后重新打包成 `release/OMK-x.y.zip`。
2. 更新 `update.json` 的 `version`（与模块版本一致）和 `zipUrl`，并更新 `changelog.txt`。
3. 推送到 main 分支，管理器会自动提示更新。

注意：zipUrl 必须指向合并修改版包，不能指向原版 OMK。
