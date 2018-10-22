Table of the traces available under `/usr/groups/ctsrd/memory-alloc-tracing/runs`:


Trace dir                                  | Callstacks |     Complete?* | Notes
-------------------------------------------| ---------- | -------------- | -------
20181019_124346-chromium-dlmalloc_nonreuse | hex, full (but not free's) |        Y         | [dlmalloc_nonreuse](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-chromium-dlmalloc_nonreuse-20181022)
20180913_142618-chromium-dlmalloc_nonreuse | symbols, mmap/munmap |       Y        | [dlmalloc_nonreuse](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-chromium-dlmalloc_nonreuse-201809xx)
20180911_164817-chromium-dlmalloc          | symbols, mmap/munmap |       N        | [dlmalloc](https://github.com/Jerryxia32/dlmalloc_nonreuse/tree/6aa2bd4f47ab1ffe7c399cba032359f09590a4f6)
20180911_120726-chromium-jemalloc          | hex, full (but not free's) |        N         | -
20180907_163945-chromium-jemalloc          | caller+depth, full |          Y              | Prebuilt Chromium (fewer allocation calls traced, see [notes](https://github.com/CTSRD-CHERI/memory-alloc-tracing/blob/master/notes/chromium-prebuilt-vs-custom-build.txt))
20180928-coreutils-dlmalloc                | -                  |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20180928-ffmpeg-dlmalloc                | -                  |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20180928-mpv-dlmalloc                | -                  |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20180928-nodejs-dlmalloc                | -                  |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20180928-spec-dlmalloc                | -                  |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)

\* Some traces will exhibit dropped samples due to trace buffer overflows.  Incomplete traces may be missing regions.  I believe such regions can be sparse traces rather than completely vanished trace segments, since the buffers are per-core and I believe that each can overflow independently in multi-threaded workloads.
*Note:* all traces are fixed up, regardless of their completeness.  See the comments in [fixup-trace.py](https://github.com/CTSRD-CHERI/memory-alloc-analysis/blob/master/util/fixup-trace.py) for an explanation of how they are fixed.