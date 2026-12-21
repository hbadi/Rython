# Third-party notices

Rython is distributed under its own license (see `LICENSE`). Its installers also ship the
third-party components below, each under its own license. Where a license file ships with a
component, its location is given; paths are relative to the Rython add-in folder
(`%APPDATA%\Autodesk\ApplicationPlugins\Rython.bundle\Contents`, or the folder chosen at install).

These notices describe Rython 0.2.16.6.

## Python and its tools

| Component | Where | License |
|---|---|---|
| [CPython](https://www.python.org) 3.12.13, © Python Software Foundation, with the libraries it bundles (OpenSSL, libffi, SQLite, zlib, bzip2, xz, expat and others) | `python\` | PSF-2.0 and the licenses of the bundled libraries, all in `python\LICENSE.txt` |
| Microsoft Visual C++ runtime (`vcruntime140.dll`, `vcruntime140_1.dll`), © Microsoft Corporation | `python\` | Microsoft Visual Studio redistributable terms |
| [uv](https://github.com/astral-sh/uv) 0.11.7, © Astral Software Inc. | `uv\uv.exe` | MIT or Apache-2.0, at your option |

## .NET libraries

Shipped in `2025\`, `2026\` and `2027\`.

| Component | Files | License |
|---|---|---|
| [Python.NET (pythonnet)](https://github.com/pythonnet/pythonnet) 3.2.1, © the Python.NET contributors | `Python.Runtime.dll` | MIT |
| [AvalonDock](https://github.com/Dirkster99/AvalonDock) 4.74.0 | `AvalonDock.dll`, `AvalonDock.Themes.VS2013.dll` | Ms-PL |
| [AvalonEdit](https://github.com/icsharpcode/AvalonEdit) 6.3.1, © AvalonEdit contributors | `ICSharpCode.AvalonEdit.dll` and its language folders | MIT |
| [MahApps.Metro.IconPacks](https://github.com/MahApps/MahApps.Metro.IconPacks) 6.2.1, © MahApps | `MahApps.Metro.IconPacks.*.dll` | MIT; the icons keep the licenses of their sources (Fork Awesome, Material Design Icons), as listed by the project |
| [YamlDotNet](https://github.com/aaubry/YamlDotNet) 16.3.0, © Antoine Aubry and contributors | `YamlDotNet.dll` | MIT |
| [Microsoft Edge WebView2 SDK](https://aka.ms/webview2) 1.0.3856.49, © Microsoft Corporation | `Microsoft.Web.WebView2.*.dll`, `WebView2Loader.dll` | WebView2 SDK license (BSD-style), reproduced below |

## Web files built into Rython.dll

| Component | License |
|---|---|
| [CodeMirror](https://codemirror.net/5/) 5.35, © Marijn Haverbeke and others | MIT |
| [Codicons](https://github.com/microsoft/vscode-codicons), © Microsoft Corporation | CC-BY-4.0 |
| [dockview-core](https://github.com/mathuo/dockview) 6.3.0, © mathuo | MIT |
| [markdown-it](https://github.com/markdown-it/markdown-it) 14.1.1, © Vitaly Puzrin, Alex Kocharin | MIT |

## Python packages

Installed in `python\Lib\site-packages`. Each package's license text ships in its
`*.dist-info` folder.

| Package | Version | License |
|---|---|---|
| asttokens | 3.0.2 | Apache-2.0 |
| cffi | 2.1.1 | MIT-0 |
| cloudpickle | 3.1.2 | BSD-3-Clause |
| clr_loader | 0.3.1 | MIT |
| colorama | 0.4.6 | BSD-3-Clause |
| comm | 0.2.3 | BSD-3-Clause |
| debugpy | 1.8.21 | MIT |
| executing | 2.2.1 | MIT |
| ipykernel | 7.3.0 | BSD-3-Clause |
| ipython | 9.17.1 | BSD-3-Clause |
| ipython_pygments_lexers | 1.1.1 | BSD-3-Clause |
| jedi | 0.20.0 | MIT |
| jupyter_client | 8.10.0 | BSD-3-Clause |
| jupyter_core | 5.9.1 | BSD-3-Clause |
| matplotlib-inline | 0.2.2 | BSD-3-Clause |
| nest-asyncio2 | 1.7.2 | BSD-2-Clause |
| packaging | 26.3 | Apache-2.0 or BSD-2-Clause |
| parso | 0.8.7 | MIT |
| pip | 26.0.1 | MIT |
| platformdirs | 4.11.7 | MIT |
| prompt_toolkit | 3.0.53 | BSD-3-Clause |
| psutil | 7.2.2 | BSD-3-Clause |
| pure_eval | 0.2.3 | MIT |
| pycparser | 3.0 | BSD-3-Clause |
| pyflakes | 3.4.0 | MIT |
| Pygments | 2.21.0 | BSD-2-Clause |
| python-dateutil | 2.9.0.post0 | Apache-2.0 and BSD-3-Clause |
| pythonnet | 3.2.1 | MIT |
| pyzmq | 27.2.0 | BSD-3-Clause; it bundles libzmq (MPL-2.0) and libsodium (ISC), licenses in its `licenses` folder |
| six | 1.17.0 | MIT |
| stack-data | 0.6.3 | MIT |
| tornado | 6.5.8 | Apache-2.0 |
| traitlets | 5.16.1 | BSD-3-Clause |
| typing_extensions | 4.16.0 | PSF-2.0 |
| wcwidth | 0.8.3 | MIT |
| rvtkit | 0.2.4 | MIT, see below |
| rython-kernel | 0.1.0 | MIT |
| rython-mcp | 0.1.0 | MIT |

## rvtkit and the files it ships

rvtkit is MIT-licensed. It ships third-party files of its own, listed with their licenses in
`python\Lib\site-packages\rvtkit-0.2.4.dist-info\licenses\THIRD_PARTY_NOTICES.md`. Among them:

| Component | License |
|---|---|
| [xeokit-sdk](https://github.com/xeokit/xeokit-sdk) 2.6.83 and [@xeokit/sdk-plugins](https://github.com/xeokit/xeokit-sdk-plugins) 0.1.5, © xeolabs | AGPL-3.0. The files ship unmodified, as published; their source code is at the links given. |
| [elkjs](https://github.com/kieler/elkjs), © Kiel University, inside the mermaid ELK layout | EPL-2.0 |
| three.js r136, mermaid 11.17.2, marked 12.0.2, html2canvas 1.4.1, Bootstrap and Bootswatch 5.3.6, ModernWpf, FilterDataGrid, PyQtDarkTheme | MIT |
| highlight.js 11.9.0 | BSD-3-Clause |
| svg-pan-zoom 3.6.1 | BSD-2-Clause |
| Material Symbols, © Google | Apache-2.0 |
| Fonts of the Bootswatch themes, from Google Fonts | SIL Open Font License 1.1 |
| AvalonDock | Ms-PL |

## Microsoft Edge WebView2 SDK - license

```
Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * The name of Microsoft Corporation, or the names of its contributors
may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Trademarks

Autodesk and Revit are registered trademarks of Autodesk, Inc. Python is a registered trademark
of the Python Software Foundation. Rython is not affiliated with, sponsored or endorsed by
Autodesk or the Python Software Foundation.
