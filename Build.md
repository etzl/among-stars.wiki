# On windows

As mentioned in the [readme](https://github.com/etzl/among-stars#on-windows), you have two options:

You can use emulated environments (e.g. Cygwin) which the build should resemble linux build instructions. You must install packages [here](https://cygwin.com/cgi-bin2/package-cat.cgi?file=x86_64%2Flibncurses-devel%2Flibncurses-devel-6.1-1.20190727&grep=ncurses) shows such a package is available, in *WSL* also you can install ubuntu and use `apt` to install these packages.

Using *MSYS2* is also available, which can be used to build native windows programs. It uses `pacman` as a package manager and you need *mingw toolchain*, follow [this](https://stackoverflow.com/a/71207932/9085151) instruction. If you couldn't find *ncurses development library*, you can download its MinGW port from [here](https://invisible-mirror.net/archives/ncurses/win32/), but it needs a little modification.

In either case use `make` to build the project and add shared libraries (DLLs) to the path, so the program can use them.