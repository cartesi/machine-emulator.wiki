## How to compile for WASM

The cartesi machine emulator library can be compiled for WASM and used in the frontend of web applications.

First make sure you have:

- Git
- [Emscripten](https://emscripten.org/docs/getting_started/downloads.html) toolchain installed and ready for use
- Docker (for building uarch related files)

1. Clone:
```
git clone --branch fix/cross-compiling --recurse-submodules -j3 https://github.com/cartesi/machine-emulator.git
cd machine-emulator
```

2. Download boost and other dependencies:
```
make downloads bundle-boost
```

3. Compile `libcartesi.a`
```
make CC=emcc CXX=em++ AR="emar rcs" release=yes libcartesi.a
```

4. Generate a cartesi machine package:
```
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
