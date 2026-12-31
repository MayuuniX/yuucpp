# YUUCPP — Architecture

MayuuniX ggml build. Assembly-first. CPU-only. Static library.

This is not an application. It is a library plus a reference demo.

## What the package ships

  /usr/lib/libyuucpp.a            the static archive
  /usr/bin/yuucpp-demo            reference binary (proves matmul works)

## What the package does NOT ship

  - *.s files (19 assembly files per README)
  - BUILD.sh (the rebuild recipe)
  - The original ggml source tree

  The deb gives you the built artifact, not the build inputs.

## Build model (from PURPOSE and README)

  Source .c/.cpp  →  gcc -S  →  .s  →  as  →  .o  →  ar  →  libyuucpp.a

  Tooling required: gcc, g++, as, ar. Nothing else.
  No cmake. No ninja. No meson. No git. No internet.

  To rebuild:
    GGML_SRC=~/Downloads/ggml-master-extracted/ggml-master ./BUILD.sh

  BUILD.sh is not in this package. Source tree must already be on disk.

## Targets

  -DGGML_CPU_GENERIC   scalar fallback path

  No AVX2, no FMA, no F16C. Runs on the floor machine (i3-380M).

## What it is

  - The ggml tensor library, built with the local toolchain
  - A static archive (libyuucpp.a) linkable into any C/C++ app
  - A reference demo (yuucpp-demo) proving matmul works
  - The AI floor for the MayuuniX personal layer

## What it is not

  - Not llama.cpp (no runner, tokenizer, sampler)
  - Not a chatbot
  - Not a wrapper
  - Not cloud, no account, no telemetry

## Related

  YuuCPU   — CPU controller (one P, unrelated)
  YuuFan   — thermal controller
  YuuDB    — source pool

## Version

1.0.0-1
