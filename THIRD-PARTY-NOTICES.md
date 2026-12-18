# Third-Party Notices

NvpwrControl Pro by LevinAI uses or interoperates with the following components in the reviewed C142 source configuration. Check the actual release contents against this inventory before packaging a new build. The proprietary license applies to original material owned by LevinAI. Each third-party license applies to the material it covers.

| Component | Use and applicable terms |
| --- | --- |
| Iced 1.21.0 | The reviewed build embeds `Iced.dll` and its MIT license as resources. The copyright and permission notice below accompany copies or substantial portions. [Upstream project](https://github.com/icedland/iced) · [NuGet 1.21.0](https://www.nuget.org/packages/Iced/1.21.0). |
| `Panchovix/nvidia-asic-quality` | The reviewed source attributes its VFE fuse layout in `NvidiaSpeedoReader` to this project under MIT. The notice below covers that adapted material. [Upstream project](https://github.com/Panchovix/nvidia-asic-quality). |
| NVIDIA driver interfaces | The reviewed application loads NVIDIA driver libraries from the operating system or installed driver. NVIDIA driver binaries and NVIDIA SDK material remain subject to the applicable NVIDIA terms. NVIDIA, GeForce and RTX are NVIDIA marks. [NVAPI terms](https://docs.nvidia.com/nvapi/legal.html) · [NVML reference](https://docs.nvidia.com/deploy/nvml-api/latest/nvml-api-reference.html). |
| Microsoft Windows and .NET Framework 4.8 | The reviewed application targets Windows and .NET Framework 4.8 and references system assemblies. Microsoft supplies that runtime and its licenses. Microsoft and Windows are Microsoft marks. [Microsoft .NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48). |
| Optional installed utilities | The reviewed source has optional interfaces for NVIDIA tools and the RivaTuner Statistics Server overlay. Any separately installed utility is governed by its provider's terms. The reviewed runtime packaging contains no separate utility executables or installers. |

## Separately licensed source reference

The reviewed internal source archive includes `third-party/vix-format-reference/turing.py`, a GPLv3 reference from `Panchovix/nvidia-vbios-vix-editor`, with its original license, notice and provenance. The reviewed runtime packaging uses compiled C# and treats the Python reference as a separate research artifact. Any distribution of the reference itself must comply with its GPL terms. Compatibility with the file format and licensing of implementation code are distinct questions. [Pinned upstream source](https://github.com/Panchovix/nvidia-vbios-vix-editor/blob/7b8f2f44cba7cd4c3d27a49f4a2a7e590be68471/src/nvidia_vbios/rom/turing.py).

## License texts

### Iced 1.21.0

```text
https://github.com/icedland/iced
Copyright (C) 2018-present iced project and contributors

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

### nvidia-asic-quality

```text
MIT License

Copyright (c) 2026 panchovix

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
