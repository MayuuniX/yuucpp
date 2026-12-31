# YUUCPP — Packaging Notes

## What the deb ships

  /usr/bin/yuucpp-demo
  /usr/lib/libyuucpp.a
  /usr/share/doc/yuucpp/PURPOSE
  /usr/share/doc/yuucpp/README.md
  /usr/share/doc/yuucpp/copyright

## What the README mentions but is NOT shipped

  *.s              19 assembly files
  BUILD.sh         rebuild recipe
  LICENSE          README references "See LICENSE" — not in the deb

## Suggested additions (not applied)

  1. Ship BUILD.sh so the rebuild recipe travels with the deb.
  2. Ship the *.s files so the build is reproducible from the deb.
  3. Ship LICENSE — README references it by name.

  Documented here rather than changed, since that is your call.

## Depends line

  Package declares:  libc6, libstdc++6
  Both present on this system.
