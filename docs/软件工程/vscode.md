## 配置Markdown粘贴图片位置

使用VS Code中的 `markdown.copyFiles.destination` 配置项，可以设置粘贴图片的位置。

> 默认情况下，VS Code会将粘贴的图片放在markdown文件的同级目录下，这样会导致markdown文件的目录结构变得非常混乱，不利于管理。

1. 在VS Code中打开设置(或输入`Ctrl + ,`快捷键)，打开设置界面
2. 在搜索框中输入`markdown.copy`, 找到`Markdown> Copy Files:Destination`
3. 新增配置项 key 为 `**/*.md` , `value`为你的目标路径。

上述配置后等价于配置

```json
"markdown.copyFiles.destination": {
  "**/*.md": "assets/${documentBaseName}/${fileName}"
}
```

> 示例
> 比如我想将图片放在`assets`目录下 markdown 文件同名的目录下，那么我就可以设置为 `assets/${documentBaseName}/${fileName}`， 其中 ${documentBaseName} 代表markdown文件的文件名，${fileName} 代表图片的文件名。

![配置Markdown图片粘贴位置](assets/vscode/image.png)




