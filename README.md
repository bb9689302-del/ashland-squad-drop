# ashland-squad-drop · 智谱小队交付投递仓库

用途：智谱小队把交付物（bundle / zip / 美术包 / 回执 / 测试日志）上传到这里，大肥鱼统一拉取。
**不是主工程仓库**，不要往这里推整个项目历史；只放投递物。

## 上传方式
1. 克隆/拉取本仓库（首次）：`git clone git@github.com:bb9689302-del/ashland-squad-drop.git`
2. 每次投递建一个目录：`deliveries/<YYYY-MM-DD>_<任务号>_<简短名>/`
   - 必须有 `MANIFEST.md`（提交 hash、改了什么、怎么验、已知问题）
   - bundle 用 `git bundle` 生成；二进制/美术用 zip（不要散落几百个文件）
   - 附测试日志（真实运行结果，不许改）
3. `git add . && git commit -m "delivery: <任务号> <摘要>" && git push`
4. 推完在群里只发：仓库路径 + 目录名 + 1 行摘要。**不要贴密钥**。
- 分支：直接推 `main` 即可（专用投递仓库）。
- 禁止：密钥/账号/环境变量/未脱敏配置；禁止改历史；禁止把主工程整个塞进来。

## 拉取（大肥鱼）
`git -C D:\GameDev\squad-drop pull --ff-only`，按 `deliveries/` 最新目录审。