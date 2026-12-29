# Third-party notices / Сторонние компоненты

The repository contains only original launcher sources, original icon art, scripts, tests and small patches. Original Aurora 4X game code and data are not included. Installations use files supplied locally by the player.

- Mono 6.14.1: [upstream project](https://www.mono-project.com/), [source archive](https://dl.winehq.org/mono/sources/mono/mono-6.14.1.tar.xz). The patched WinForms files are MIT-style licensed by upstream; the original copyright notices remain in those source files during build. ListBox.cs and XplatUIX11.cs: Copyright (c) 2004–2006 Novell, Inc., and respective original authors.
- libgdiplus 6.2: [upstream source](https://github.com/mono/libgdiplus), MIT-style license. The tiny path compatibility patch retains the upstream file's original notices.
- SQLite and its managed provider, Svg, ExCSS and System.* assemblies: fetched from the official NuGet registry as pinned, signed packages. See their package license metadata. They are not redistributed here.
- XQuartz and Homebrew libraries are installed separately by the player.

The compatibility launcher is not endorsed by the game developer. No claim is made to any of the game's marks or artwork.

## Русский

В репозитории только исходники нашей оболочки, оригинальная иконка, скрипты, тесты и небольшие патчи совместимости. Код и данные оригинальной игры не распространяются. Пользователь самостоятельно предоставляет локальные файлы игры.

Mono и libgdiplus скачиваются из официальных исходников; исходные авторские уведомления и лицензии сохраняются. NuGet-библиотеки скачиваются непосредственно из официального реестра с проверкой подписей и контрольных сумм. XQuartz и библиотеки Homebrew устанавливаются пользователем отдельно. Проект не является официальной разработкой автора игры.

### License notice for upstream patch context

Mono Windows Forms: Copyright (c) 2004–2006 Novell, Inc. Authors: Jordi Mas i Hernandez, Mike Kestner, Peter Bartok.

libgdiplus image.c: Copyright (c) 2003 Alexandre Pigolkine; Copyright (C) 2007 Novell, Inc. Authors: Alexandre Pigolkine, Sanjay Gupta, Vladimir Vukicevic, Jordi Mas, Jonathan Gilbert, Sebastien Pouliot.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
