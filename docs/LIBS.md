# YUUCPP — Libraries / Dependencies

Package declares:
  libc6
  libstdc++6

## yuucpp-demo runtime

  libstdc++.so.6
  libm.so.6
  libgcc_s.so.1
  libc.so.6

Six libraries total. C++ runtime stack.

## libyuucpp.a

  Static archive. Contains the compiled ggml tensor library plus
  whatever ggml itself needs (linear algebra, thread stubs,
  memory allocation).

  Link with:
    -lpthread -lm

  The archive is self-contained: it does not pull in any other
  ggml user's shared library.

## Build-time requirements (for downstream users)

  g++ (C++17)
  ar
  -lpthread
  -lm

## Example use

  g++ -O2 -std=c++17 my_app.cpp libyuucpp.a -lpthread -lm -o my_app

## Rebuild requirements (only if you have the source tree)

  gcc, g++, as, ar
  GGML source tree already on disk
  No cmake, no ninja, no git
