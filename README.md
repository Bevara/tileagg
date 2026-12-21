# tileagg

This filter puts the tiles of an HEVC picture, carried in tracks of their own (hvt1) next to a base track (hvc2), back into one stream that any HEVC decoder reads.

## Modules to go with it

It takes the tile tracks that `isobmff_1` reads, from a file or, with
`dashin_1`, from a DASH session, and feeds a HEVC decoder:
`isobmff_1;dashin_1;tileagg_1;libde265_1`. It needs `mm_solver_1.0.11`, and
`libde265` 1.0.12: earlier versions took the base track, which holds no picture,
before this filter could.

## Sources

`tileagg.c` is GPAC's, unchanged but for its registration.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute tileagg_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
