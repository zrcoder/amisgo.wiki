本文客户端指terminal、手机、pc桌面及浏览器web应用，凡涉及用户交互的地方， 或称前端。

客户端并非 Go 擅场， 这里仅分享个人相关经历体会。

## TUI

Terminal UI，终端上的 UI，也就是命令行客户端。

1. 命令行求一个简洁高效，如 kubectl、hugo 这样的工具：

```sh
kubectl get namespace
hugo serve
```

这类工具的编写，go 标准库有 flag 包，另有 spf13/cobra 和 urfave/cli 两个库，个人用 cobra 和 cli 写过小工具， 都很好用，cobra 的作者同时也是 hugo 工具的作者。

2. 带上色彩，较复杂的 TUI，经典的如 vim/neovim 编辑器， 实际 neovim 加上插件就可以组成一个不错的 IDE。

不得不提 go 现在有了 bubbletea 系列库，确实不错，个人也用其写过一些小游戏和应用：

- [rdor](https://github.com/zrcoder/rdor)
- [yaq](https://github.com/zrcoder/yaqs)
- [leetgo](https://github.com/zrcoder/leetgo)

观感如下：

![codestar-hanoi](https://github.com/zrcoder/yaqs/blob/main/hanoi.png?raw=true)
![ballsort](https://github.com/zrcoder/rdor/blob/main/ballsort.png?raw=true)
![leetgo](https://raw.githubusercontent.com/zrcoder/leetgo/main/example.gif)

## GUI

手机、平板、电脑等桌面UI，基本一种操作系统就有一种编程语言和框架来做。如 iOS/MacOS 的 objective-c/swift 语言和cocoas框架，Android 的 Java/Kotlin 语言与 SDK，windows 我只知道古早的 mfc 框架，学生时代在图书馆的书上看到的（书籍并不太合适传承编程知识，效率太低，不过不影响当时的探究热情，当时都没有自己的电脑）。

也有一些框架试图统一，如 Flutter、Qt、React Native等，实际上并不怎么成功，没普及起来，各种系统的差异给类似的框架带来巨大挑战。Go 语言方面有两个库值得一提：fyne 和 wails，可以在这里看下这两个库的 star 趋势：https://star-history.com/#fyne-io/fyne&wailsapp/wails&Date 。fyne 可类比 Qt，wails 可类比 Electron，但没有Qt和Electron成熟。比如 fyne 中并没有类似 monaco-editor （js 生态编辑器库，vscode就用该组件）的组件，如果从头写一个，就太费劲了。wails 是把 js 和 go 合并了，是个小小创新，但这样的意义可能并不大，首先不比前后分离的主流做法强多少，其次也不比 Electron 强多少。

## Web UI

狭义上的前端。这里基本是 js 的天下。

待续。。。

