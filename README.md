# specme

记录代码为什么改、做过哪些取舍，以及后续修改要遵守的约束。

在目标 Git 仓库中使用：

- `$specme load` 读取 `.specme/metadata/` 下的 `000_` 全局 spec 和正式记录清单，普通记录按需查阅，避免一次载入全部历史。
- `$specme save` 将上次记录以来的已提交变更总结到 `.specme/metadata/`，并维护 `000_` 全局 spec。
- `$specme stash` 将未提交变更总结到 `.specme/stash/`，供交接使用。

检索较多记录时，可以考虑使用独立子 agent 等方式隔离临时上下文。

`.specme/` 下的所有文件默认纳入 Git 版本管理，包括正式记录和草稿。

命令后可追加自然语言指导，例如 `$specme save 说明为什么保留旧接口`。

`$specme save` 记录关键决策及其原因；影响方案的任务量级、性能目标和复杂度估算也会一并保留。
