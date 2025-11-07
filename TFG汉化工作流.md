## Github

我们加入 [TerraFirmaGreg-Translation-CN](https://github.com/TerraFirmaGreg-Translation-CN) 组织共同维护一个Github仓库。同时每个人自己也有一个fork。

仓库主要使用2个分支：`dev`, `translate/zh_cn`

- `translate/zh_cn` 分支是我们日常提交译文的分支，每个人各自完成的翻译之后，git push 或者 PR 到这个分支中。
- `dev` 是保护分支，不接受其它仓库的PR，只允许从本仓库的 `translate/zh_cn` 提交Merge Request。我会对所有的MR进行审查（包括进入游戏检查）
- 翻译完、校对完的内容，最后提交PR到上游仓库 `dev` 分支。
- 我们使用 [pull](https://github.com/wei/pull) 来同步上游仓库的内容，这一步不需要经过审核。

## Paratranz

我们使用一个Paratranz项目作为合作翻译的工具。并开发了一个名为 [TransSync](https://github.com/TerraFirmaGreg-Translation-CN/TransSync) 的Java桌面应用程序来进行双向同步，目前是手动的。但它也支持命令行模式来实现自动同步。

- 把 [Tools-Modern](https://github.com/TerraFirmaGreg-Translation-CN/Tools-Modern) 和 [Modpack-Modern](https://github.com/TerraFirmaGreg-Translation-CN/Modpack-Modern) 仓库 clone/pull 到本地。
- 上传原文。把 `translate/zh_cn` 分支下的英文(en_us)文件上传到 `Paratranz`，这一步通常在上游仓库有更新后进行。
- 在 `Paratranz` 中进行翻译工作，这一步分为 "Translate, Checked, Reviewed" 三个状态。我们一般在 "Checked" 状态下才会把 Paratranz 的内容下载到本地仓库。
- 下载译文。把 `Paratranz` 翻译、检查好的文件下载到本地仓库的 `translate/zh_cn` 分支，然后提交到远程。
- 将 `translate/zh_cn` 分支提交 MR 到 `dev` 分支。

在 TransSync 工具的配置中，我们会设置一些 ignores，这样下载的时候就会跳过那些还没翻译完的文件。

## 游戏内检查

当贡献者把 Paratranz 译文下载到本地后，可以利用 [LanguageSync](https://github.com/TerraFirmaGreg-Team/Tools-Modern/tree/dev/LanguageSync) 工具来进行游戏内检查。

它是个命令行工具，需要 Java 17 以上运行环境。用途是把 Tools-Modern 仓库下指定语言（例如 zh_cn ）文件全部拷贝到游戏的 `kubejs/assets/*/lang/` 目录下

在 Windows 系统中，我会写一个批处理文件，每次进行游戏内检查前就双击执行一次。在MacOS上则是写一个shell，没有太大区别。

```batch
java -jar E:\repo\Tools-Modern\LanguageSync\langsync-1.0.0-jar-with-dependencies.jar assembly -l zh_cn -w E:\repo -o E:\HMCL-3.6.12\.minecraft\versions\TerraFirmaGreg-Modern-0.11.7
```

参数说明：
```
-w --workspace: The folder where you put Tools-Modern in.
-l --language: The target language you want to upgrade or assembly.
-o --output: The folder you want to write in.
```

## 最后

当提交到 `dev` 分支的一切内容都审核完毕、检查完毕后。提交一个 PR 到官方仓库。等待 2 位管理员审核，如果文件没什么问题，这就完成了。