Table of the traces available under `/usr/groups/ctsrd/memory-alloc-tracing/runs`:


Trace dir                                  | Callstacks |     Complete?* | Notes
-------------------------------------------| ---------- | -------------- | -------
20190411_190400-iTunes-steady_short        | symbols    |        Y       | Mac OS X iTunes
20190411_161811-Mail-steady_short          | symbols    |        Y       | Mail.app
20190411_162325-Mail-steady_long           | symbols    |        Y       | Mail.app
20190411_175142-Mail-work_long             | symbols    |        Y       | Mail.app
20181031_145221-chromium-dlmalloc_nonreuse | hex, full (but not free's) |        Y         | [dlmalloc_nonreuse](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-chromium-dlmalloc_nonreuse-20181022)
20180913_142618-chromium-dlmalloc_nonreuse | symbols, mmap/munmap |       Y        | [dlmalloc_nonreuse](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-chromium-dlmalloc_nonreuse-201809xx)
20180911_164817-chromium-dlmalloc          | symbols, mmap/munmap |       N        | [dlmalloc](https://github.com/Jerryxia32/dlmalloc_nonreuse/tree/6aa2bd4f47ab1ffe7c399cba032359f09590a4f6)
20190110_135528-chromium-jemalloc          | hex, full            |       Y        | -
20180907_163945-chromium-jemalloc          | caller+depth, full |          Y              | Prebuilt Chromium (fewer allocation calls traced, see [notes](https://github.com/CTSRD-CHERI/memory-alloc-tracing/blob/master/notes/chromium-prebuilt-vs-custom-build.txt))
20181102-coreutils-dlmalloc                | caller             |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20181102-ffmpeg-dlmalloc                   | caller             |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20181102-mpv-dlmalloc                      | caller             |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20181102-nodejs-dlmalloc                   | caller             |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)
20181102-spec-dlmalloc                     | caller             |  Y             | [dlmalloc](https://github.com/CTSRD-CHERI/dlmalloc_nonreuse/releases/tag/for-traces-x-dlmalloc-20180928)

\* Some traces will exhibit dropped samples due to trace buffer overflows.  Incomplete traces may be missing regions.  I believe such regions can be sparse traces rather than completely vanished trace segments, since the buffers are per-core and I believe that each can overflow independently in multi-threaded workloads.
*Note:* all traces are fixed up, regardless of their completeness.  See the comments in [fixup-trace.py](https://github.com/CTSRD-CHERI/memory-alloc-analysis/blob/master/util/fixup-trace.py) for an explanation of how they are fixed.