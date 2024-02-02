## How to compile for WASM

The cartesi machine emulator library can be compiled for WASM and used in the frontend of web applications. Here we will guide step-by-step on how to do this.

1. Prerequisites

First make sure you have:

- Git, wget, and other build utilities.
- [Emscripten](https://emscripten.org/docs/getting_started/downloads.html) toolchain installed and ready for use

You can install them on Ubuntu with:

```sh
apt-get install git wget build-essential emscripten
```

If you are not downloading `uarch/uarch-pristine-hash.c` and `uarch/uarch-pristine-ram.c` files for your Emulator release, you will need Docker to build them.

2. Clone:
```sh
git clone --branch fix/cross-compiling --recurse-submodules https://github.com/cartesi/machine-emulator.git
cd machine-emulator
```

3. Download boost and other dependencies:
```
make downloads bundle-boost
```

4. Compile `libcartesi.a`
```sh
make CC=emcc CXX=em++ AR="emar rcs" release=yes libcartesi.a
```

5. Generate a WASM package
```sh
make STRIP=emstrip EMU_TO_LIB_A=src/libcartesi.a DESTDIR=wasm-pkg install-headers install-static-libs
```

Now you should have a directory with all required files in `wasm-pkg` for building C applications targeting WASM with the Emscripten toolchain:

```
$ tree wasm-pkg
wasm-pkg/
└── usr
    ├── include
    │   └── cartesi-machine
    │       ├── grpc-machine-c-api.h
    │       ├── htif-defines.h
    │       ├── jsonrpc-machine-c-api.h
    │       ├── machine-c-api.h
    │       ├── machine-c-defines.h
    │       ├── machine-c-version.h
    │       ├── pma-defines.h
    │       ├── rtc-defines.h
    │       └── uarch-defines.h
    └── lib
        └── libcartesi.a
```

You should use `libcartesi.a` to link to your WASM application, and the `cartesi-machine/machine-c-api.h` header for using the cartesi machine C API.

## Small example using in a web page

TODO
