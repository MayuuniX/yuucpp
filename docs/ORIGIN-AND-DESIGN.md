# YuuCPP — Origin and Design Philosophy

## Inspired by GGML. Built for legacy hardware.

YuuCPP was inspired by the work of the GGML project and its approach to tensor computation for machine learning.

We recognised the value of that work, but we also recognised a growing problem in the AI era: older computers were increasingly being left behind by software that depended on newer processor instruction sets.

We disagreed with the idea that useful AI-era computing should require owning the latest hardware.

## Why we built YuuCPP

MayuuniX wanted a different approach.

We took inspiration from GGML and pursued a native, assembly-first build philosophy, prioritising generic CPU compatibility instead of making AVX-family instructions a requirement.

Our objectives:

- Support legacy x86-64 processors without requiring AVX or AVX2.
- Keep execution native and CPU-based.
- Avoid unnecessary frameworks and heavyweight dependencies.
- Support offline operation.
- Provide a reusable static library.
- Make distribution straightforward.

## Our engineering philosophy

We believe legacy hardware deserves a place in modern computing.

An older processor should not automatically disqualify a computer from participating in the AI era.

Performance matters, but accessibility matters too. Software should make practical use of the hardware available rather than unnecessarily excluding machines because they lack newer instruction sets.

YuuCPP represents that decision.

## Distribution

YuuCPP is distributed as ready-built software:

- Debian package (`.deb`).
- AppImage for portable Linux use.

The distribution provides the static library `libyuucpp.a` and the `yuucpp-demo` demonstration program.

Users who want the original GGML project can obtain its source separately from its upstream project.

YuuCPP is a MayuuniX project inspired by GGML. It is not an official GGML release.

Upstream attribution, copyright notices and applicable licence obligations must be respected.

## Our position

We did not want legacy computers watching the AI era from the sidelines.

We wanted them to participate.

**MayuuniX — Build apps by rules, not by code.**
