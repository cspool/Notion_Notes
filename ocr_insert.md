## 1. 任务背景与目标
用户拥有大量包含图片引用的 Markdown (.md) 笔记。现需要编写一个自动化脚本，批量遍历这些文件，调用已安装的 OCR 工具 marker 提取图片中的文字，并将文字以引用块的形式精准注入到原 .md 文件中图片所在位置的紧邻前一行，作为图片的内容描述。

## 2. 环境与工具栈
开发语言：Python 3 (pathlib, re, subprocess, tempfile, os)

核心工具：marker（已本地安装，通过终端命令 marker_single 调用）

GPU 加速：marker 调用时必须显式设置环境变量 TORCH_DEVICE=cuda，要求使用 CUDA GPU 加速；如当前环境无可用 CUDA/GPU，应打印清晰错误日志，不应静默回退到 CPU。

执行环境：Linux / Ubuntu 终端环境（默认 Shell 为 /bin/bash）

## 3. 核心功能需求
### 3.1 输入与路径解析
路径输入：脚本需支持通过命令行参数 --path 接收目标文件夹路径。

深度遍历：递归遍历目标路径下的所有 .md 文件（包含所有子目录）。

相对路径转换：精准提取 Markdown 图片语法（如 ![alt](src)）中的图片路径。如果 src 是相对路径，必须结合当前 .md 文件所在的绝对路径进行拼装，确保定位到真实的本地图片。

### 3.2 显式 Bash 调用机制 (Subprocess)
命令构建：使用 Python subprocess.run(..., shell=True)，并显式指定 executable='/bin/bash'。

安全转义：对图片路径和临时目录进行严格的单引号转义，防止路径中包含空格、括号等特殊字符时导致 Bash 报错或命令注入。

调用命令格式：

Bash
TORCH_DEVICE=cuda marker_single '<图片绝对路径>' --output_dir '<临时输出目录>' --disable_multiprocessing
超时隔离：为单张图片的 OCR 进程设置 120 秒超时上限，超时则强制终止该子进程，跳过当前图片，防止因单张图片挂起导致整个批处理任务卡死。

### 3.3 断点恢复与幂等机制 (恢复机制)
去中心化标记：脚本在注入 OCR 文本时，必须使用特定的 HTML 注释标签进行包裹，格式如下：

Markdown
> **[图片提取文字 (alt)]:**
> {OCR_TEXT}
![alt](src)
智能识别与跳过：当脚本因意外中断并重新运行时，正则引擎应能识别出 ...  块。如果某张图片前已经存在该标记块，直接跳过，不再重复调用 marker，实现真正的毫秒级断点续传。

### 3.4 安全与文件回写
原地备份：在修改任何 .md 文件前，必须自动在同级目录下生成一个 .bak 备份文件（例如 notes.md 备份为 notes.md.bak）。

开关控制：提供 --no-backup 命令行可选参数，允许高级用户关闭备份功能以节省空间。

## 4. 健壮性与日志要求
异常隔离：单张图片丢失、损坏或 marker 报错时，必须通过 try-except 捕获，打印错误日志并继续处理下一张图片/下一个文件，绝不能中断整体循环。

控制台进度条：实时打印当前处理的文件进度（如 [5/120] 正在处理...），并清晰展示每张图片的 OCR 结果状态（成功、跳过、超时、失败）。

## 5. 交付产物
一个高内聚、无第三方强依赖（除 marker 本身外）的独立 Python 脚本 md_image_ocr_injector.py。

支持标准的 CLI 命令行交互（如 python md_image_ocr_injector.py --path /data/notes）。
