[Script Hub](https://github.com/Script-Hub-Org/Script-Hub) 已支持此工具 现可一键导入 Surge(其实是自动下载为可用本工具更新的本地模块)

🆕 macOS 上可使用 Node.js 版的 [https://raw.githubusercontent.com/Script-Hub-Org/Script-Hub/main/SurgeModuleTool_macOS.js](https://raw.githubusercontent.com/Script-Hub-Org/Script-Hub/main/SurgeModuleTool_macOS.js) 批量更新(暂未实现新建)

<details>
<summary>预览</summary>

<img width="320" alt="image" src="https://github.com/Script-Hub-Org/Script-Hub/assets/1210282/5028eab2-1d03-4399-931c-cdb9017d334a">

</details>


<details>


<summary>视频演示</summary>


https://github.com/Script-Hub-Org/Script-Hub/assets/1210282/b955c44b-c6b1-493d-8144-22182f823c85



</details>


# 安装

自行安装 `Scriptable` 并导入 [https://raw.githubusercontent.com/Script-Hub-Org/Script-Hub/main/SurgeModuleTool.js](https://raw.githubusercontent.com/Script-Hub-Org/Script-Hub/main/SurgeModuleTool.js)

> 如何导入请自行搜索(复制粘贴也好, 把文件存到 iCloud 也好...请勿疯狂提问)

名称必须为 `SurgeModuleTool`

<img width="320" alt="image" src="https://github.com/Script-Hub-Org/Script-Hub/assets/1210282/77ffaf81-c308-4b01-92b6-1f50a23d9363">

# 使用

模块文件中必须存在 `#SUBSCRIBED https://foo.com/bar.sgmodule`

▎如何把模块接入自动更新:

新建本地模块或在已有本地模块中加入类似这样结构的部分:

`#SUBSCRIBED https://raw.githubusercontent.com/chavyleung/scripts/master/box/rewrite/boxjs.rewrite.surge.sgmodule`

例如: 你之前安装了一个 BoxJs 的本地模块

你想接入本工具 那就打开它 加入一行 `#SUBSCRIBED https://raw.githubusercontent.com/chavyleung/scripts/master/box/rewrite/boxjs.rewrite.surge.sgmodule`

或者使用本工具的 `从链接下载` 功能, 输入链接, 本工具将自动创建本地模块.

▎如何使用:



Scriptable 内使用界面预览

<img width="320" alt="image" src="https://github.com/Script-Hub-Org/Script-Hub/assets/1210282/3a0fa35c-c286-48fa-9aae-4f3e998d950e">
<img width="320" alt="image" src="https://github.com/Script-Hub-Org/Script-Hub/assets/1210282/2e804836-2985-48de-9e14-212612837ed6">




① 点击三个点进去编辑模式

② 点击右下角的执行

③ 四种方式:

• 更新全部: 选择 iCloud/Surge 里你放模块的文件夹

• 更新单个文件: 选择某个模块文件进行更新

• 从链接下载: 输入名字和链接下载模块到指定目录

• URL Scheme 调用: `scriptable:///run/SurgeModuleTool?url=&name=`

④ 若发现 Surge 里还是旧的模块内容, 关闭代理, 杀掉 Surge 后台, 重新打开.

看控制台日志

<details>


<summary>原理</summary>

读取文件里的链接

获取链接内容 把链接和一些更新信息再写入文件

</details>