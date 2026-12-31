# YUUCPP — Usage

## Run the reference demo

  yuucpp-demo

Expected output (from README):

    mul mat (4 x 3) (transposed result):
    [ 60.00 55.00 90.00 54.00 42.00 29.00 ...
      ... ]

The exact numbers are the ggml reference values. If you see them,
the library is working.

## Link the library into your own C++ project

  g++ -O2 -std=c++17 my_app.cpp \
      /usr/lib/libyuucpp.a \
      -lpthread -lm \
      -o my_app

Include the ggml headers that match the version of ggml that was
built. They are not shipped in this deb.

## Rebuild from source (if you have the ggml tree)

  GGML_SRC=~/Downloads/ggml-master-extracted/ggml-master \
      /path/to/BUILD.sh

BUILD.sh and the *.s files are not in this package; they live
in the source repo. The deb ships the built artifact only.
