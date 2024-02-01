## How to compile for WASM

The cartesi machine emulator library can be compiled for WASM and used in the frontend of web applications.

First make sure you have:

- Git
- Emscripten toolchain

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
make -C src release=yes CC=emcc CXX=em++ AR="emar rcs" libcartesi.a
```

4. Generate a cartesi machine package:
```
make STRIP=emstrip EMU_TO_LIB_A=src/libcartesi.a DESTDIR=wasm-pkg install-headers install-static-libs
```

Now you should have a directory with all required files in `wasm-pkg` for building C applications targeting WASM with the Emscripten toolchain.

## Example using in a web page

TODO
