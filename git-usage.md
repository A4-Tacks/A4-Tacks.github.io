# 记录一些关于 git 的使用
列出我比较常用的操作, 越有用的越在前面 (默认读者稍有 git 相关知识)

配置可拉取分支
-------------------------------------------------------------------------------
git 在一些情况下会默认只拉取部分、单个分支, 或者你想使他仅拉取部分分支

该配置位于 `.git/config` 的 `[remote]` 小节中的 `fetch` 属性

```bash
git remote set-branches origin main      # 改为仅拉取main分支
git remote set-branches origin '*'       # 改为拉取所有分支, 引号是必要的, 避免触发 shell glob
git remote set-branches origin --add dev # 额外拉取 dev 分支
```


慎用 checkout
-------------------------------------------------------------------------------
`git checkout` 是一个较老的命令, 混合了许多功能, 使用时一不小心可能造成未预期的结果

可以使用具有其子功能的更具体的命令, 具有类似的选项

- `git switch`: 创建分支与操作头指针
- `git switch --detach`: 分离头指针
- `git restore`: 还原本地工作区
- `git restore --staged`: 还原暂存区


方便的交互
-------------------------------------------------------------------------------
git 的许多命令都有特殊的交互模式, 通常用 `-i` 参数开启, 例如:

- `git rebase -i`: 编辑器中, 交互的任意重排序、修补、删除、挤压、编辑任意变基中的 commit
- `git add -p`: 交互拣选、切分本地差异添加到暂存区
- `git add -i`: 多功能交互添加 (可能有点复杂)
- `git add -e`: 手动编辑本地差异补丁并添加补丁到暂存区
- `git restore -p`: 交互拣选还原工作区, 添加 `--staged` 用于还原暂存区
- `git clean -i`: 交互选择清除工作区中未跟踪文件
- `git commit -e`: 提交时使用编辑器编辑提交信息 (通常自动启动无需指定 `-e`)
- `git reset -p`: 将暂存区交互拣选至目标 commit, 将工作区保持原样, 可用于分割已有 commit


合并工具 (mergetool)
-------------------------------------------------------------------------------
git 可以使用外部编辑器来更方便的解决合并冲突, 例如使用 vim 进行多窗口比较合并

可以使用的工具使用 `git mergetool --tool-help` 来列出, 可配置至 config

例如可以使用 `vimdiff`, `vimdiff2`

类似的还有 `difftool`


浅克隆 (shallow)
-------------------------------------------------------------------------------
`git clone` 大仓库时, 经常由于仓库过大, 导致克隆时间过长

指定 `--depth=10` 将只克隆十个 commit, 这样不用拉取过于久远的历史 (fetch 也可用该参数)

如果使用过程中需要更深的历史, 可以使用 `git fetch --depth=30`


> [!TIP]
> 对于活跃的项目, 可能频繁发布版本增添 tag, 导致克隆或拉取时会将每个 tag 都拉取一份,
> 可以添加 `--no-tags` 选项, 对于持续更新的仓库可以为远端配置:
> `git config set remote.origin.tagOpt --no-tags` , 其中 `origin` 为远端名称


部分克隆 (部分拉取)
-------------------------------------------------------------------------------
`git clone` 时, 可能只需要少部分 commit 的数据, 但是希望具有完整的提交历史

指定 `--filter=blob:none`, 可以仅获取一些基本的目录结构, 不拉取具体文件内容,
避免历史中大文件更改过多导致克隆时间过长

当需要使用到未拉取的历史 commit 数据时, 才会现场拉取具体文件内容,
例如 `git show` 某个 commit, 就需要拉取该 commit 及其父 commit

> [!TIP]
> 配合稀疏检出, 可以当前 commit 都能部分拉取

> [!WARNING]
> 部分克隆一旦使用很难彻底取消, 想取消则建议重新克隆, 可以使用 `git backfill` 拉取可访问 blob

> [!WARNING]
> 如果你需要 push 的话, 可能在 push 时还是需要拉取完整树对象


稀疏检出 (sparse-checkout)
-------------------------------------------------------------------------------
稀疏检出可以让你在工作区中仅加载少量文件, 配合部分克隆可以仅克隆更少的数据进行开发

稀疏检出由核心命令 `git sparse-checkout` 的子命令来控制, 常用的如下:

- `git sparse-checkout init`: 启用稀疏检出
- `git sparse-checkout disable`: 禁用稀疏检出
- `git sparse-checkout set`: 设置稀疏检出中保留的目录
- `git sparse-checkout add`: 添加稀疏检出中保留的目录
- `git sparse-checkout list`: 列出稀疏检出中保留的目录

> [!IMPORTANT]
> 在克隆时, 使用 `git clone --sparse --filter=blob:none --depth=8`
> 进行 稀疏克隆+部分克隆+浅克隆, 以极少的拉取量进行工作

> [!NOTE]
> 稀疏检出无法仅检出单个文件, 只能检出完整的目录及其子目录、子文件

平时对任意仓库也可以用 `git sparse-checkout set` 来避免工作区占用过多的磁盘空间或 inode,
需要使用时再 disable 来恢复, 因为通常仓库在 git 数据库和本地工作区各储存了一份内容

> [!TIP]
> 可以使用 `set --no-cone` 使用细致的排除规则, 像可以完全排除根目录下的文件等.
> 小心 `'*'` 意外的将被排除目录的子文件重新包含. 检查顺序是从左往右像 `'/*' '!tests'`


自动 stash
-------------------------------------------------------------------------------
当你修改了工作区, 却想切换分支、rebase 等操作时, 可能遇到 blob 冲突,
即 即将操作的文件可能和工作区已修改的文件冲突, 所以操作被提前终止

对于像 `switch` `rebase`, 具有 `switch -m` 和 `rebase --autostash`,
在操作前自动 `stash`, 并在操作后补丁回工作区, 非常方便

> [!WARNING]
> 如果你使用该功能, 最好对 stash 有基本的认识,
> stash 误操作丢失的工作区更改不像 commit 可从 reflog 轻松找回
>
> stash 并不像创建一个临时提交那样明显, 如果没有自定义 shell-prompt 等方式提醒,
> 很容易忘记当前 stash 栈非空, 所以我习惯于将 stash 随时保持空, 只用对应操作的参数进行
>
> 同样的原因, 不建议设置 `rebase.autoStash=true`


手动应用 commit
-------------------------------------------------------------------------------
`git cherry-pick` 将任意的 commit 提交至当前的 HEAD 上, 非常灵活


引用格式
-------------------------------------------------------------------------------
git 用引用指代某个 树对象(commit)、文件对象(blob) 等, 有多种格式来描述

- `HEAD`, `main`, `origin/main`: 名称引用, 常用来表示分支指向的对象等
- `@`: 表示 `HEAD`
- `@{-1}`: 上一次 `HEAD` 指向的对象
- `@{upstream}`: 当前分支的上游
- `branch@{upstream}`: 某个分支的上游
- `a^`: 表示一个对象的父对象, 例如某个 commit 的上一个 commit
- `a^2`: 表示一个对象的第二个父对象, 例如某个合并 commit 中被合并的 commit
- `a~2`: 表示一个对象父对象的父对象, 类似 `a^^`
- `a..b`: 表示一个对象范围, 例如可以 `git show @^^..@` 来查看两个 commit
- `a...b`: 表示一个差异范围, 可以用来对比两个对象及其祖先,
  例如 `git log --graph --oneline --left-right origin/dev...feature`

更多格式可以在 `man git-rev-parse` 的 `SPECIFYING REVISIONS` 章节查看


配置 git
-------------------------------------------------------------------------------
配置一些 git 设置, 使其更方便使用, 配置文件位于 `~/.gitconfig`

### 一些实用的 git 别名

```gitconfig
[alias]
    b  = commit -anm TODO --no-gpg-sign --branch  # 快速将当前修改提交为 TODO, 代替 stash
    cp = cherry-pick
    dt = difftool
    mt = mergetool
    rh = reset --hard
    sc = sparse-checkout
    sparse-clone = clone --depth=1 --filter=blob:none --sparse
    detach = switch --detach
    log-graph = -c log.showRoot=false log --graph --all --oneline
```

> [!NOTE]
> 关于为什么不用 shell 的别名, 因为我使用 bash, 而经过了 bash 别名补全就很麻烦了,
> 而 git 的别名通常能识别补全
>
> 高频 git 操作我会使用 [short-git](https://github.com/A4-Tacks/my-bash-utils) 完成

### 其它配置

```gitconfig
[core]
    pager = less -FRXS      # less 查看时处理过长的行, 防止其破坏预览
    quotePath = false       # 中文路径等情况必备
[interactive]
    singleKey = true        # 使交互拣选时无需回车, 提高效率, 如果想防止手滑可以不使用
[log]
    date = iso8601          # 使用标准时间显示, 而不是英语的月、星期
                            # 类似的, 你还可以使用 relative , 将显示例如 '16 分钟前'
```


引用日志 (reflog)
-------------------------------------------------------------------------------
`git reflog` 记录了每次 git 操作时 HEAD 指向的对象, 所以只要将代码进行了 commit, 通常就不会丢失

例如可以找到 git 误操作之前指向的 commit 对象, 然后使用 `git reset --hard` 将 HEAD 重新指向对象

> [!WARNING]
> 使用 `git reset --hard` 时请注意本地、暂存区没有未提交的文件, 否则可能会被覆盖或删除


工作区 (worktree)
-------------------------------------------------------------------------------
通常 git 只需要默认的单个工作区就足够了

工作区可以在多个目录中同时位于多个分支上, 并共用同一个 git 数据库,
也就是能访问相同的 本地分支、远端、commit 等

而多个工作区不同的部分例如伪引用 (即 `HEAD` `FETCH_HEAD` 等)

常用的工作区命令有:

- `git worktree add`: 创建一个目录作为新工作区, 默认将目录名称与分支名称关联
- `git worktree remove`: 删除一个工作区
- `git worktree list`: 列出工作区
- `git worktree move`: 移动工作区

> [!WARNING]
> 根据 `git-worktree` 手册, 这个功能稍有不完善, 可能对于 "超级项目" 会出现一些 bug, 需要谨慎使用


垃圾收集 (gc)
-------------------------------------------------------------------------------
通常, 长期使用 git 开发一个项目可能导致 `.git` 目录所占空间越来越大, 可以使用 gc 来减小占用

- `git gc --no-prune`: 打包、优化、压缩对象, 减小占用空间
- `git gc`: 打包、优化、压缩对象, 并删除一些未使用对象, 减小占用空间

可以使用 `git gc --auto` 标记仓库在一些操作后自动进行 `git gc`


邮件补丁
-------------------------------------------------------------------------------
`git format-patch` 可以以廉价的方式将一些 commit 转移到别的设备上, 例如发送至邮件

例如 `git format-patch HEAD~3` 将会把当前三个 commit 制作成补丁文件,
而在其它的设备上收到这些补丁文件后, 使用 `git am` 一次性利用这些补丁文件创建 commit


拉取远端
-------------------------------------------------------------------------------
这通常是饱受争议的一个话题, 可用的方式较多, 我只讨论我使用的工作流的简化

仅更新远端:

- `git remote update`: 一次性更新所有远端 (也可以指定具体远端与分支)
- `git fetch`: 拉取具体的远端或远端分支, 可以更精细的操作拉取细节

同步方式, 当远端提交了新 commit, 而我提交了少许本地 commit:

1. 使用 '仅更新远端' 的方式拉取 commit
2. 使用 `git rebase @{upstream}` 将我的本地 commit 放在远端修改之后

> [!TIP]
> 也可以使用 `git pull --rebase`, 更加方便, 但是可能隐藏一些流程细节,
> 且我早年使用 pull 时遇到了一些微妙的坑, 所以不再使用

同步方式, 当远端提交了巨量新 commit, 而我提交了极少本地 commit:

1. 使用 '仅更新远端' 的方式浅拉取部分 commit, 这样可以避免拉取太多内容
2. 由于使用浅拉取, 本地与远端新 commit 不具备共同祖先, 无法直接 rebase,
   先使用 `git reset --hard` 设置到远端,
   再使用 `git cherry-pick` 将极少的本地 commit 应用


禁止推送
-------------------------------------------------------------------------------
有时希望避免手滑推送到主仓库而不是fork, 可以对仓库设置:

```
git config set remote.origin.pushurl invalid
```

这用于设置对 origin 进行 push 时使用的 url, 设置为无效 url 可以避免意外 push, 而 pull fetch 则正常


二分查找
-------------------------------------------------------------------------------
在长历史中查找某个提交产生了 bug 用, `git bisect start` 启动, `git bisect reset` 还原

通常可以在约 log2 次内查找到引入 bug 所在的提交, 通过持续标记某些版本 有/无 bug 搜索


跟踪修改
-------------------------------------------------------------------------------
有时希望使用 git 跟踪某些具体的修改, 可以使用以下方式

- `git blame`: 显示某个文件中每行都由哪个 commit 进行最后更改
- `git log --grep=xxx`: 仅显示 commit 信息中与 xxx 匹配的 commit
- `git log -u`: 显示出每个 commit 进行的更改补丁, 方便查找内容
- `git log src/main.rs`: 仅显示涉及某个文件的 commit (使用 `-u` 输出补丁时也仅输出该文件)
- `git log -L1,8:foo.md`: 显示出涉及指定文件某些行的 commit
- `git log -L:check_path:src/util.c`: 显示指定文件中涉及该函数的 commit 及函数内容,
  (通常适用于 c 语言, 似乎需要匹配无缩进)


一些我基本没用过, 但很有用的
-------------------------------------------------------------------------------
- `git bundle` : 似乎备份、传输仓库可用
- `git filter-repo` : 更加精确的高性能大面积历史重写, 相比 `rebase -m`
- `git fast-export` : 可以用来迁移 sha1 仓库, 见其手册
- `git rerere` : 再遇到当前合并冲突将自动解决, 可以用配置自动开启
- `git maintenance` : 后台服务持续维护仓库状态, 加速 git 操作减少占用等
