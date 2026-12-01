## GitHub SSH key配置

### 检查SSH Key是否存在
查看.ssh下是否有id_rsa、id_rsa.pub文件，如果有表示可能已生成，如果没有则需要重新生成。
<!-- tabs:start -->
#### **Windows**
```cmd
cd /d %USERPROFILE%/.ssh
```
![windows目录示例](assets/github-key/image.png)

#### **Linux**
```bash
cd ~/.ssh
```
<!-- tabs:end -->

### 生成SSH Key
<!-- tabs:start -->

#### **Windows**
```cmd
ssh-keygen -t rsa -C "mypc" -f %USERPROFILE%/.ssh/github_id_rsa
ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -f %USERPROFILE%/.ssh/id_rsa_new_source


-t 来指定密钥类型，这里使用的是rsa
-C 来指定在密钥中的一个注释字段，方便用户标识这个密钥的用途或其他有用的信息
-f 用来指定秘钥文件的存储路径(可不传递)
如未指定-f参数，则默认生成的文件如下
-t rsa表示生成rsa密钥，-C表示注释，后面跟上注释内容
公钥：id_rsa.pub
私钥：id_rsa

生成过程：
C:\Users\用户名\.ssh>ssh-keygen -t rsa -C "test"
Generating public/private rsa key pair.
Enter file in which to save the key (C:\Users\用户名/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\用户名/.ssh/id_rsa
Your public key has been saved in C:\Users\用户名/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:C5FY5YfNMjVeajQJqXsxrjFsXYDblqz8Li46tlOg9Hs test
The key's randomart image is:
+---[RSA 3072]----+
|      .ooo=..    |
|     o.ooB.=     |
|    . o==oB      |
| ..   o.B=.      |
|.... o.*S+       |
|.  .. O.+.       |
|   ... *.        |
|  +..Eo .        |
| .o=.o.o.        |
+----[SHA256]-----+

```

#### **Linux**
```bash
ssh-keygen -t rsa -C "mypc" -f ~/.ssh/github_id_rsa
```
<!-- tabs:end -->

1. **Enter file in which to save the key：** 输入生成秘钥文件路径,可直接按回车,默认为用户目录下.ssh目录，文件名为id_rsa.
![指定秘钥文件路径](assets/github-key/image-5.png)
2. **Enter passphrase (empty for no passphrase)：**输入秘钥对应的密码，可直接按回车跳过
![指定秘钥文件密码](assets/github-key/image-6.png)
3. **Enter same passphrase again：** 确认上一步的密码，可回车跳过
4. 秘钥生成成功
![秘钥生成结果](assets/github-key/image-7.png)
下面是指定文件名生成秘钥成功结果
![秘钥生成结果](assets/github-key/image-1.png)

### 上传git密钥
在用户目录下找到 .ssh/id_rsa.pub，打开，将内容复制到git代码平台的ssh keys中

### 配置公钥到GitHub
打开公钥文件并赋值其中内容，将其粘贴到GitHub的？

1. 打开Github的秘钥配置
![打开Github的秘钥配置](assets/github-key/image-8.png)
2. 新建并保存SSH Key
![alt text](assets/github-key/image-4.png)



### 根据多个GIT源指定秘钥配置
如果生成公钥时未通过-f去指定秘钥文件，而是使用默认的id_rsa.pub和id_rsa私钥则可跳过此配置

1. 切换到.ssh目录创建config文件
```bash
# windows
cd /d %USERPROFILE%
# linux
cd ~/.ssh
```
2. config文件配置如下，其中XXXXX替换为你的用户名
```text
# github
Host github.com
HostName github.com
PreferredAuthentications publickey
IdentityFile C:/Users/XXXXX/.ssh/github_id_rsa
IdentitiesOnly yes
```

### 测试SSH Key
<!-- tabs:start -->

#### **Windows**
```cmd
ssh -T git@github.com
```
连接github成功
![alt text](assets/github-key/image-2.png)

#### **Linux**
```bash
ssh -T git@github.com
```

<!-- tabs:end -->


> 参考
[Git 配置多个 SSH-Key](https://help.gitee.com/repository/ssh-key/configure-multiple-ssh-keys)
[SSH 公钥设置](https://help.gitee.com/base/account/SSH%E5%85%AC%E9%92%A5%E8%AE%BE%E7%BD%AE)