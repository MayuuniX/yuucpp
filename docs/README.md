# YuuCPP

MayuuniX ggml build. Assembly-first, offline, CPU-only.

## What it is

The ggml tensor library compiled to assembly, assembled to objects,
and archived as `libyuucpp.a`. Includes a working matmul demo
(`yuucpp-demo`) that runs on the floor machine (i3-380M, no AVX).

## What's in here

| File | What |
|---|---|
| `libyuucpp.a` | The static library (2 MB) |
| `yuucpp-demo` | Reference binary (stripped) |
| `*.s` | 19 assembly files, one per ggml source |
| `BUILD.sh` | Full rebuild recipe |

## Build

Source must already be on disk. Yuucpp never downloads.

    GGML_SRC=~/Downloads/ggml-master-extracted/ggml-master ./BUILD.sh

Needs only `gcc`, `g++`, `as`, `ar`. No cmake. No git.

## Use the library

    g++ -O2 -std=c++17 my_app.cpp libyuucpp.a -lpthread -lm -o my_app

## Run the demo

    ./yuucpp-demo

Expected output:

    mul mat (4 x 3) (transposed result):
    [ 60.00 55.00 90.00 54.00 42.00 29.00 ...
      ... ]

The exact numbers are the ggml reference values. If you see them,
the library is working.

## Hardware

Built and tested on:

    Dell Inspiron One 2310
    Intel i3-380M (no AVX)
    MX Linux 25 / Debian 13 Trixie
    Kernel 6.12

Uses `-DGGML_CPU_GENERIC` for the scalar fallback path. No AVX2,
no FMA, no F16C required.

## What YuuCPP is not

- Not llama.cpp. No model runner, tokenizer, or sampler.
- Not a chatbot. No UI beyond the reference demo.
- Not cloud. No account. No telemetry.

## Licence

MayuuniX Open Licence v1.0 — South Africa governing law.
See LICENSE. Must stay open source. No telemetry. No military.
No Big Tech (>$10B revenue). Attribution required.

## Creator

Mayuuej (Mayuu)
mayuujay@gmail.com
+27 78 595 4277
