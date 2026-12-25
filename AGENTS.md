# AGENTS.md

本仓库用于存放其他项目 README 等使用的 GitHub 静态资源。

## 资源版本与缓存

本仓库的资源会通过 `raw.githubusercontent.com` 被其他项目的 README 直接引用。同一个 URL 存在缓存，因此资源内容有修改时，不要覆盖旧文件，必须换成带新版本号的文件名，并同步更新引用地址。

### 命名

- 路径格式：`<项目名>/<名称>-v<版本>.<扩展名>`
- 示例：`dsh-content-prefix/dialog-v1.png`、`dsh-content-prefix/dialog-v2.png`
- 版本号从 `v1` 开始；每张资源独立递增，不是整个仓库统一版本号。
- 新增资源使用 `-v1`；内容修改后使用下一个版本号，例如 `v1` → `v2`。
- 文件名使用小写字母、数字和连字符。

### 更新资源

1. 将旧文件改名为下一个版本号，例如 `dialog-v1.png` → `dialog-v2.png`。
2. 修改新版本文件，不要覆盖旧 URL。
3. 同步更新引用方 README 中的资源地址。
4. 提交并推送本仓库与引用方仓库。
5. 在确认没有其他引用后删除旧版本，只保留当前版本。

### 引用地址

```text
https://raw.githubusercontent.com/tangjiahui-cn/assets/master/<项目名>/<名称>-v<版本>.<扩展名>
```

示例：`https://raw.githubusercontent.com/tangjiahui-cn/assets/master/dsh-content-prefix/dialog-v1.png`
