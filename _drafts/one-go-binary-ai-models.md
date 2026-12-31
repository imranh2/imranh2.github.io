---
layout: post
title: "One Go Binary to Run AI Models on Windows, Linux and macOS"
---

In [You Don't Need Python or CUDA to Run AI Models]({% post_url 2026-12-31-ai-without-python-or-cuda %}) 
I said one of my tools is a single executable that downloads what it needs on first 
run, and then skipped over how that works. This is the how.

The aim: build for every platform from one Linux machine, give someone one file, and 
have it work without them installing anything.

**TL;DR:** load ONNX Runtime with [purego](https://github.com/ebitengine/purego) 
instead of cgo, build with `CGO_ENABLED=0`, and have the program download the 
libraries itself, checking them against checksums baked in to the executable.


# Why not cgo?

ONNX Runtime is a C++ library with a C API. The usual way to call C from Go is cgo, 
which needs a C compiler for every platform you're building for. For Windows that's 
not too bad, I do it for one of my tools:

```bash
CGO_ENABLED=1 GOOS=windows GOARCH=amd64 CC=x86_64-w64-mingw32-gcc go build
```

Then you want ARM, which is another compiler, and macOS, which wants Apple's SDK.

purego doesn't link to the library at build time. It opens it while your program is 
running and calls the functions by address, so all you need is Go.

| | cgo | purego |
|---|---|---|
| C compiler | One per platform | None |
| Cross-compiling | Painful | Set `GOOS` and `GOARCH` |
| Library missing | May not even start | An error you can handle |
| Wrong function signature | Usually a compile error | Crash, or nonsense |

That last row is the price you pay, more on that below.


# Loading the library

Opening a library is the one bit that differs between platforms, so it needs 2 small 
files.

`load_unix.go`

```go
//go:build !windows

package main

import "github.com/ebitengine/purego"

func loadLibrary(path string) (uintptr, error) {
	return purego.Dlopen(path, purego.RTLD_NOW|purego.RTLD_GLOBAL)
}
```

`load_windows.go`

```go
package main

import "syscall"

func loadLibrary(path string) (uintptr, error) {
	h, err := syscall.LoadLibrary(path)
	return uintptr(h), err
}
```

Then you describe the C function as a Go one and call it. This asks ONNX Runtime what 
version it is:

```go
	var getAPIBase func() *struct{ GetAPI, GetVersionString uintptr }
	purego.RegisterLibFunc(&getAPIBase, lib, "OrtGetApiBase")

	var version func() string
	purego.RegisterFunc(&version, getAPIBase().GetVersionString)
	fmt.Println(target, "ONNX Runtime", version())
```

You don't want to do the whole API by hand, it's a few hundred functions. I've used 
[shota3506/onnxruntime-purego](https://github.com/shota3506/onnxruntime-purego) and 
[younland/onnxruntime](https://github.com/younland/onnxruntime). Neither could load 
the WebGPU plugin when I picked them up, and the first didn't build for Windows, so I 
had Claude sort both out in my own copies.


# Building it

```bash
for t in linux/amd64 linux/arm64 darwin/arm64 windows/amd64 windows/arm64; do
  ext=; [ ${t%/*} = windows ] && ext=.exe
  CGO_ENABLED=0 GOOS=${t%/*} GOARCH=${t#*/} go build -trimpath -ldflags "-s -w" -o out/ortdemo-${t%/*}-${t#*/}$ext .
done
```

That's 5 executables of about 7MB each, from one container with nothing but Go in it.


# Getting the libraries

You need 2 things: ONNX Runtime, from its 
[GitHub releases](https://github.com/microsoft/onnxruntime/releases), and the WebGPU 
plugin if you want the GPU, which is 
[on PyPI](https://pypi.org/project/onnxruntime-ep-webgpu/) as a Python wheel.

## A wheel is a zip

So Go's standard library can already open it:

```go
func unzip(path, dir string, files map[string]string) error {
	zr, err := zip.OpenReader(path) // a .whl is just a zip
	if err != nil {
		return err
	}
	defer zr.Close()
	for from, to := range files {
		f, err := zr.Open(from)
		if err != nil {
			return err
		}
		err = save(f, filepath.Join(dir, to))
		f.Close()
		if err != nil {
			return err
		}
	}
	return nil
}
```

`save` just copies it to a file. `files` says which files to take and what to call 
them, everything else in the wheel gets ignored.

To find the download links, PyPI has a JSON API which gives you the checksums too:

```bash
curl -s https://pypi.org/pypi/onnxruntime-ep-webgpu/0.5.0/json | jq -r '.urls[] | .url, .digests.sha256'
```

## Pin everything

I keep a list of what each platform needs in a JSON file:

```json
{
  "linux/amd64": [
    {
      "url": "https://github.com/microsoft/onnxruntime/releases/download/v1.32.0/onnxruntime-linux-x64-1.32.0.tgz",
      "sha256": "bb169b7e374731730d2ae406fb39de7be4b315f413a9132efe896261c31bb503",
      "files": {"onnxruntime-linux-x64-1.32.0/lib/libonnxruntime.so.1.32.0": "libonnxruntime.so"}
    }
  ]
}
```

`go:embed` puts it inside the executable, and `runtime.GOOS + "/" + runtime.GOARCH` 
gets you the right entry:

```go
//go:embed runtime.json
var manifestJSON []byte
```

You're downloading code and then running it, so don't skip the checksum. Download to 
a temporary name, check it, and only then rename it:

```go
	part := dst + ".part"
	f, err := os.Create(part)
	if err != nil {
		return err
	}
	h := sha256.New()
	_, err = io.Copy(io.MultiWriter(f, h), resp.Body)
	if err := errors.Join(err, f.Close()); err != nil {
		return err
	}

	if got := hex.EncodeToString(h.Sum(nil)); got != want {
		os.Remove(part)
		return fmt.Errorf("%s: sha256 is %s, wanted %s", url, got, want)
	}
	return os.Rename(part, dst)
```

If the file has its real name, it's complete and it's the right one. Models work 
exactly the same way, they're just bigger, so for those you'll also want to resume 
with a `Range` header.

This is what gets downloaded before any models:

| Platform | ONNX Runtime | WebGPU plugin |
|---|---|---|
| Linux x64 | 13MB | 7MB |
| macOS (Apple silicon) | 39MB | 5MB |
| Windows x64 | 97MB | 14MB |

The Windows one is a bit silly, the only file you need out of that 97MB is a 21MB DLL.


# Does it work?

| Where | Result |
|---|---|
| Debian Trixie container | `linux/amd64 ONNX Runtime 1.32.0` |
| WSL | `linux/amd64 ONNX Runtime 1.32.0` |
| Windows | `windows/amd64 ONNX Runtime 1.32.0` |
| Alpine container | `No such file or directory` |
| Linux ARM, Windows ARM, macOS | It builds, **I've not run it** |

That's the little example from this post, which only loads the library. My real tools 
run models the same way, on the CPU on Linux and on an Intel Arc A770 on Windows. 
**I don't have a Mac, or an AMD or NVIDIA card**, and I've not tried Linux with a real 
GPU either.


# The catches

* **`CGO_ENABLED=0` doesn't mean static.** It normally does for Go on Linux, so this 
one surprised me. purego needs the system's `dlopen`, so your executable ends up 
dynamically linked to glibc. That's why Alpine says `No such file or directory` about 
a file that's clearly there, what's missing is the glibc loader. It won't work in a 
`FROM scratch` container either. Check yours with `file`.

* **Nothing checks your function signatures.** ONNX Runtime's API is a big table of 
function pointers and you call them by position. I compared one binding with the 
official header and its table was missing 11 functions, so everything after that 
point was off. Luckily I wasn't calling any of those. Check before you bump the 
version.

* **Go's garbage collector doesn't know about C.** If you hand ONNX Runtime a pointer 
to a Go slice, Go can free that slice while it's still being read. I saw this as the 
odd garbage frame, only when the machine was busy. Keep a reference to the slice and 
use `runtime.KeepAlive` after the call.

* **Pinned links can disappear.** I'd pinned a daily build of FFmpeg, and a few 
weeks later it was a 404. The checksum stops you getting the wrong file, it doesn't 
get you the right one. Pin proper releases, or host a copy yourself.

* **Windows needs telling where the DLLs are.** The plugin has DLLs of its own to 
find, so call `SetDllDirectoryW` with your folder before you load anything.

* **Close things before you exit.** On Windows with the GPU plugin loaded, my program 
would sometimes finish its work and then never exit. Closing the sessions and 
unregistering the plugin first mostly sorted it.

* **macOS will complain about your executable.** Unless you pay Apple to sign it, 
people have to run `xattr -d com.apple.quarantine <file>` on it. Again, not something 
I've been able to try.


# Closing Thoughts

* If you only care about one platform, just use cgo. The bindings are more mature and 
the compiler catches your mistakes.

* It's one file to **download**, not one file in total. If it needs to work offline 
you'll want a way to bundle the libraries and models up with it.

* None of this is specific to AI, it'll work for any library with a C API.

If you've got a Mac and fancy trying this let me know how it goes :)
