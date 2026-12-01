## Git常用操作
### 初始化
设置用户信息
```bash
git config --global user.name "Soybean"
git config --global user.email "soybeanjs@outlook.com"
```

### 撤销代码
```bash
git add . 
git commit -m "feat:增加xx功能"
```

#### soft模式
撤回commit操作，工作空间代码仍然保留。
```bash
git reset --soft HEAD^
```
> HEAD^的意思是上一个版本，也可以写成 HEAD~1。如果你进行了2次commit，想都撤回，可以使用 HEAD~2


#### mixed模式
撤回commit操作, 不删除工作空间改动代码，并且撤销 `git add .` 操作
> 这个为默认参数, git reset --mixed HEAD^ 和 git reset HEAD^ 效果是一样的。
```bash
git reset --mixed HEAD^
```


#### hard模式
删除工作空间改动代码，撤销commit，撤销 `git add .`，完成这个操作后，就恢复到了上一次的commit状态。
```bash
git reset --hard HEAD^
```

#### 修改提交comment

如果commit注释写错了，只是想改一下注释，只需要输入以下命令，此时会进入默认vim编辑器，修改注释完毕后保存就好了。
```bash
git commit --amend

```
