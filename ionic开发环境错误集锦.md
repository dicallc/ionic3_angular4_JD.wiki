最近在公司新电脑有配了一次环境，几乎花了半天，很多错误都找不到解决办法，连蒙带猜搞定的

环境入门错误集锦：

我至今都不知道VSCODE和sass是不是必须要装的，但是装上后又没解决相关的错误

### sass 安装

重点 ruby版本=小与2.5，大于2.0
https://www.w3cplus.com/sassguide/install.html 

### `C:\Program Files (x86)\MSBuild\12.0\bin\msbuild.exe` failed with exit code: 1
使用CNPM 重新安装
cnpm install node-sass --save

### Error: Node Sass does not yet support your current environment: Windows 64-bit with Unsupported runtime (59)
卸载node，重新安装
开发ionic 我建议你是用node 8.9.1 百度一下下载地址就有了，


### events.js:183 throw er; // Unhandled 'error' event

cnpm install ws@3.3.2 --save-dev --save-exact