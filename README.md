# specme

记录代码为什么改、做过哪些取舍，以及后续修改要遵守的约束。

在目标 Git 仓库中使用：

- `$specme load` 读取 `.specme/metadata/`，恢复项目背景。
- `$specme save` 将上次记录以来的已提交变更总结到 `.specme/metadata/`，供随代码提交。
- `$specme stash` 将未提交变更总结到 `.specme/stash/`，留作本地交接。

命令后可追加自然语言指导，例如 `$specme save 说明为什么保留旧接口`。
