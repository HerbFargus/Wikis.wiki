ESRGAN upscaling uses AI to upscale images into higher resolution while still improving and retaining existing quality, depending on the model you use.

This will be a rough guide on how to upscale an old cartoon using ESRGAN:

Installation:

this roughly follows the guide here: 

https://upscale.wiki/wiki/ESRGAN_Installation_Guide_for_Windows

Pre-Requisites:

Nvidia GPU
Nvidia GPU Drivers
Python
Pip
Torch

Nvidia CUDA Drivers:

https://developer.nvidia.com/cuda-downloads

Nvidia Studio Drivers:

https://www.nvidia.com/Download/index.aspx?lang=en-us

Python Installation:

https://www.python.org/downloads/windows/

Pip Installation:

https://bootstrap.pypa.io/get-pip.py

Git Installation:

https://git-scm.com/download/win

Torch Installation:

pip install torch==1.8.1+cu111 torchvision==0.9.1+cu111 torchaudio===0.8.1 -f https://download.pytorch.org/whl/torch_stable.html

OpenCV:

pip install opencv-python

Cupscale:

https://github.com/n00mkrad/cupscale/releases

FF-Utils:

https://github.com/n00mkrad/ff-utils/releases

Models:

DigitalFrame 2.5

https://icedrive.net/1/b46ZwVaqfh

FFMPEG:

https://ffmpeg.org/download.html#build-windows

Workflow:

Split video into frames using FF-Utils or you can manually use a script for extra modifications like deinterlace, scaling, etc:

```
ffmpeg -i .\test.mkv -vf "yadif=0, fps=23.976, scale=640:480" -c:v libx264 -b:v 8M -c:a copy testyadif.mkv
```

Run Cupscale to upscale the extracted frames

Combine frames back together with Cupscale or use custom ffmpeg script for added options


