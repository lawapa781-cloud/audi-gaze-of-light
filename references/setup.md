# 把电脑准备好

**只要分镜和豆包提示词，跳过这一页。** 只用手机也能拿到提示词和图片。下面的步骤供准备在电脑上导出 MP4 的人使用。

如果 DeepSeek 能操作你的电脑，把这句话发给它即可。

> 请按仓库里的 references/setup.md 检查我的设备。能用现有环境就复用。缺东西时先告诉我要装什么、装在哪里，再帮我准备。每次只让我做一个动作，最后告诉我视频测试有没有通过。

## 需要准备什么

- 一台可以运行 Python 3 的电脑。普通短片可以先用 CPU 做低分辨率预演。第一次下载安装包时要联网。
- 用豆包制作的场景图，或者你已经有的图片。环境测试不用图片，也不用填写任何平台密钥。
- 如果手边有品牌标志，可准备 SVG 或透明背景 PNG。没有也可以先让 DeepSeek 设计概念轮廓。

如果 DeepSeek 已经把仓库下载到电脑上，直接打开它告诉你的文件夹。否则请[下载 ZIP](https://github.com/lawapa781-cloud/audi-gaze-of-light/archive/refs/heads/main.zip)，解压后进入同时能看到 `prepare.py` 和 `requirements.txt` 的那一层。不要在压缩包预览窗口里操作。

## Windows

1. 在刚才的文件夹中，点资源管理器顶部的地址栏，输入 `powershell`，按回车。
2. 输入 `py --version`，按回车。看到 Python 3 的版本号就可以继续。如果提示找不到 py，试试 `python --version`。两者都没有时，从 [Python 官网](https://www.python.org/downloads/windows/) 安装 Python 安装管理器，按提示安装稳定版 Python 3，重新打开窗口。[Windows 官方安装说明](https://docs.python.org/zh-cn/3/using/windows.html)
3. 复制下面这一行，按回车。如果上一步只有 python 能用，把开头的 py 换成 python。

```powershell
py prepare.py
```

## Mac

1. 打开「终端」。输入 `cd` 后按一次空格，把解压后的项目文件夹从访达拖进终端，按回车。
2. 输入 `python3 --version`，按回车。没有可用的 Python 3 时，从 [Python 官网](https://www.python.org/downloads/macos/) 下载稳定版的 macOS 安装包，双击安装。按安装器提示运行 `Install Certificates.command`，重新打开终端并重复第 1 步。[macOS 官方安装说明](https://docs.python.org/zh-cn/3/using/mac.html)
3. 复制下面这一行，按回车。

```bash
python3 prepare.py
```

## 看到什么算成功

出现 **「环境就绪，已写入并读回 12 帧 MP4。」** 就可以把「环境就绪」发给 DeepSeek。让它继续制作当前主题的脚本，并使用自检最后一行显示的 Python 运行。自检会清理临时测试视频，成片要等合成脚本运行后才有。

第一次运行 [prepare.py](../prepare.py) 会在项目里创建一个叫 `.venv` 的独立文件夹，四个工具装在里面。已有可用的项目环境会继续沿用。它们的名称和版本范围见 [requirements.txt](../requirements.txt)。[Python 独立环境说明](https://docs.python.org/zh-cn/3/library/venv.html)

| 工具 | 用途 |
|---|---|
| Pillow | 读取背景图、裁切、画线、叠字幕 |
| NumPy | 计算每帧的位置、亮度和颜色 |
| svg.path | 沿标志的弧线和直线取点，控制光尖位置 |
| imageio-ffmpeg | 提供视频编码和解码工具。常见平台的 pip 安装包已经附带 FFmpeg。[项目说明](https://github.com/imageio/imageio-ffmpeg#installation) |

## 遇到问题，先看最后一行

| 看到的提示 | 先做这一件事 |
|---|---|
| 找不到 prepare.py 或 requirements.txt | 确认已经解压，回到同时能看到这两个文件的文件夹，重新打开终端。 |
| 下载超时或连接失败 | 检查网络后重试同一条命令。Mac 如果提示证书错误，先检查安装器里的证书步骤。 |
| No matching distribution found | 把系统类型、Python 版本和提示缺少的包名告诉 DeepSeek，让它核对版本是否兼容。 |
| 已经自检通过，运行成片脚本却说找不到模块 | 让 DeepSeek 改用自检输出的 Python 路径。无需再装一遍。 |
| 其他错误 | 把最后几行报错发给 DeepSeek。先隐去用户名、密钥和私人路径。 |

## 给 DeepSeek 的运行约定

先看当前环境里能否直接运行 `python prepare.py --check`，其中 python 替换为实际可用的解释器。此模式只检测当前环境，不下载安装包。通过便直接用同一个解释器继续。

若需创建环境，在用户允许的范围内运行上面对应的准备命令。Windows 后续使用 `.venv\Scripts\python.exe`，Mac 或 Linux 用 `.venv/bin/python`。合成程序通过 `imageio_ffmpeg.get_ffmpeg_exe()` 找到 FFmpeg。不要要求用户手工编辑系统 PATH。按本次工程文件的实际位置给出可直接复制的一条运行命令。只有文字聊天能力时，给出完整代码、保存文件名和操作顺序，等待用户回报执行结果。

[返回制作工作流](../README.md)
