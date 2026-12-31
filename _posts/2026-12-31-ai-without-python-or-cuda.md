---
layout: post
title: "You Don't Need Python or CUDA to Run AI Models"
date: 2026-12-31 12:00
---

Pick pretty much any AI project on GitHub and the install instructions go 
something like: install Python (not that version), make a venv, install a 
several GB build of PyTorch, install the CUDA toolkit, own an NVIDIA GPU.

I have an Intel Arc A770, so I fall over at the last step.

Over the last couple of months I've been using Claude to write a bunch of tools 
in Go that run AI models locally: speech recognition, translation, voice 
cloning, object detection, image segmentation, even a bit of video generation. 
What the tools do isn't important here. What I found interesting is that none 
of them need Python or CUDA to run, and nothing in them is specific to one 
make of GPU.


# A model is just a file

Python and CUDA are how most models get **made**. Once a model is trained it's 
a big pile of numbers plus a description of what maths to do with them. 
Anything that can read the file and do the maths can run it.

There's 2 file formats that cover most things:

* **ONNX** - Run by [ONNX Runtime](https://github.com/microsoft/onnxruntime). 
Good for vision and audio models.
* **GGUF** - Run by [llama.cpp](https://github.com/ggml-org/llama.cpp) and 
others built on the same library (ggml). Good for LLMs. 
[whisper.cpp](https://github.com/ggml-org/whisper.cpp) (speech) and 
[stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (images 
and video) are from the same family.

These are all C/C++ with a plain C API or a ready-made executable, so you can 
use them from whatever language you like.


# The GPU bit

Your GPU driver already ships with a way to run compute work, it's the same 
stuff games use:

| API | Where | Used via |
|---|---|---|
| Vulkan | Windows, Linux | llama.cpp, whisper.cpp, stable-diffusion.cpp |
| DirectML (DirectX 12) | Windows | ONNX Runtime |
| WebGPU | Windows (DirectX 12), Linux (Vulkan), macOS (Metal) | ONNX Runtime plugin |

Despite the name, WebGPU doesn't need a browser. The 
[plugin](https://pypi.org/project/onnxruntime-ep-webgpu/) is a normal shared 
library that sits next to ONNX Runtime. Slightly ironically it's published as a 
Python package, but a wheel is just a zip file, so you can download it, pull 
the library out and never go near `pip`.


# Doing it from Go

## Option 1: Load the library

With [onnxruntime_go](https://github.com/yalue/onnxruntime_go) running a model 
on the GPU looks like this (error handling removed to keep it short):

```go
ort.SetSharedLibraryPath("onnxruntime.dll")
ort.InitializeEnvironment()

in, _ := ort.NewEmptyTensor[float32](ort.NewShape(1, 3, 640, 640))
out, _ := ort.NewEmptyTensor[float32](ort.NewShape(1, 8400, 85))

opts, _ := ort.NewSessionOptions()
opts.SetMemPattern(false) // DirectML needs this and sequential mode
opts.SetExecutionMode(ort.ExecutionModeSequential)
opts.AppendExecutionProviderDirectML(0) // 0 = first GPU, any vendor

session, _ := ort.NewAdvancedSession("yolox_s.onnx",
	[]string{"images"}, []string{"output"},
	[]ort.Value{in}, []ort.Value{out}, opts)

// put your image in in.GetData()
session.Run()
// boxes are in out.GetData()
```

That one uses cgo so you need a C compiler to build it. For a couple of others I 
went with bindings based on [purego](https://github.com/ebitengine/purego) 
instead, which loads the library at run time. That means `CGO_ENABLED=0` and 
being able to cross-compile for Windows, Linux and macOS from one machine.

## Option 2: Run it as a child process

llama.cpp comes with `llama-server`, and there's official Vulkan builds. Start 
it, talk HTTP to it, kill it when you're done:

```go
cmd := exec.Command("llama-server", "-m", "model.gguf",
	"--host", "127.0.0.1", "--port", "8080",
	"--device", "Vulkan0", "-ngl", "999") // 999 = put every layer on the GPU
cmd.Start()
```

It's not clever but I like this one. If the GPU driver has a wobble it takes 
out the child process and not your program, so you can restart it or try again 
on the CPU.

## What you end up with

One of the tools is a single ~9MB executable. On first run it downloads ONNX 
Runtime and the WebGPU plugin (~20MB for both on Linux, more on Windows), then 
the models. No venv, no containers, no toolkit.


# Is it any good?

Some numbers from my desktop, lower is better:

| Model | API | CPU | Arc A770 | UHD 730 (integrated) |
|---|---|---|---|---|
| Whisper large-v3-turbo, 129s of speech | Vulkan | 55.9s | 8.2s | 60.9s |
| RF-DETR-Seg small, one frame | DirectML | 207ms | 18.8ms | 330ms |
| SAM 2 tiny encoder, one frame | WebGPU | 788ms | 279ms | - |
| LaMa inpainting, one frame | WebGPU | 1742ms | 510ms | - |

Whisper got exactly the same word error rate (7.3%) on all 3. The object 
detector is quick enough to draw on my screen in real time.

Also worth noting the integrated GPU is **slower** than the CPU here. "Has a 
GPU" doesn't mean "should use the GPU", so time both and pick the winner.


# The catches

* **I've only tested on Intel GPUs.** It should work on AMD and NVIDIA as 
nothing in it is Intel specific, but I don't have either to try. Same goes for 
Macs, and for Linux with a real GPU.

* **It can be wrong without telling you.** This is the big one. With DirectML 
one segmentation model gave me garbage masks until I turned graph optimisation 
off, no error, just wrong. WebGPU got a different model wrong, and another was 
fine on the first run then output noise on later ones until I changed a cache 
setting (`storageBufferCacheMode`). Run every model on both the CPU and GPU and 
compare the output.

* **No single API wins.** DirectML was 2-4x faster than WebGPU on the models it 
got right, but it's Windows only and newer ONNX Runtime releases don't come 
with a DirectML build. LaMa wouldn't run on DirectML at all but was fine on 
WebGPU.

* **Device 0 might not be the one you want.** llama.cpp and friends list my 
integrated GPU first. Look at the device list, don't assume.

* **It's not always the fastest.** For one big voice model, PyTorch's Intel 
build was about 3x faster than WebGPU on the same card.

* **Drivers.** I've had a few blue screens during long GPU runs.

* **You have to write the glue.** Python has a library for resizing the image, 
making the spectrogram, tokenising the text and so on. In Go you'll be porting 
some of that yourself, or getting Claude to do it. Having the original Python 
version to compare against is a massive help.


# So is Python dead?

No. If you're training or fine-tuning then stick with Python, I did. Some models 
also aren't published as ONNX or GGUF, so you need to convert them, which is a 
Python script. I do that once in a throwaway container and then it's just a 
file.

The way I see it Python is a build dependency, not a runtime one. The person 
using your tool shouldn't need to care what the model was trained with, or what 
colour their GPU box was.


# Closing Thoughts

* If someone's already converted the model you want, use theirs. Check Hugging 
Face for ONNX and GGUF versions before you go converting anything.

* Pin the version and checksum of everything you download, runtimes and models. 
This stuff moves quickly.

* Always have a CPU fallback. It's slow but it works everywhere.

If you've got an AMD or NVIDIA card and try any of this let me know how it 
goes :)
