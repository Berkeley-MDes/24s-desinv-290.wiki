by GU Mingzhou (Ming) & LIN Yibo
# Resources
Files to be uploaded. 


# Prerequisite
## ComfyUI
Make sure you know the CPU and GPU and your operating system before proceeding to install ComfyUI. 

Detailed instructions are here: [GitHub-ComfyUI](https://github.com/comfyanonymous/ComfyUI#installing)

## Python
Install [Python 3.10.9](https://www.python.org/downloads/release/python-3109/)

## Git
Follow the [Git Installing Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install. 

## Visual Studio
Download and install from [Visual Studio Code download page](https://code.visualstudio.com/Download)

## Kohya's GUI
[Windows installation guide](https://github.com/bmaltais/kohya_ss?tab=readme-ov-file#windows)
> For easy navigation, simply go to the folder you desire, clear the file path in the file explorer, type `cmd`, and press "enter."

[macOS and Linux installation guide](https://github.com/bmaltais/kohya_ss?tab=readme-ov-file#linux-and-macos)

You will encounter some Q&A after installing some packages; user these highlighted options if you don't know the answer, choose these: 
1. In which compute environment are you running: **This machine**
2. Which type of machine are you using: **No distributed training**
3. Do you want to run your training on CPU only: **NO**
4. Do you wish to optimize your script with torch dynamo: **NO**
5. Do you want to use DeepSee: **NO**
6. What GPU(s) should be used for training on this machine as a comma-seperated list? [all]: **Press "Enter"**
7. Do you wish to use FP16 or BF16?: Type `fp16` and press "enter" 