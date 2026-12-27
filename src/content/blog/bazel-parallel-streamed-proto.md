---
title: Speeding up bazel query on large repos
date: 2026-12-26
description: On a repo with 700,000 targets, most of a bazel query went to writing the output on a single thread. I added an opt-in flag to spread that work across cores, and on a warm server it cut a 90,000 target query from 2 seconds to 0.44.
tags: [bazel, java, open-source]
---

One use for `bazel query` in CI is working out which targets a change affects:

```sh
bazel query --output=streamed_proto //...
```

[Issue #24304](https://github.com/bazelbuild/bazel/issues/24304) is from a repository with about 700,000 targets, where this outputs 6.8 GB. Fetching external repos takes 16 seconds, parsing every `BUILD` file takes 14, and evaluating the query takes another 4. Writing out the result takes 1 minute and 35 seconds, or 74% of the whole run.

It's that slow because everything in the last step happened on one thread. For each target Bazel would build a `Build.Target` proto, serialize it, write it to the output stream, and only then start on the next one.

I picked up where [an earlier PR](https://github.com/bazelbuild/bazel/pull/24305) had left off, and in [#30959](https://github.com/bazelbuild/bazel/pull/30959) added an opt-in flag to serialize the targets in parallel:

```sh
bazel query --output=streamed_proto \
  --experimental_parallel_streamed_proto_output //...
```

## Benchmarks

Take these with a grain of salt given they can vary. I ran them on a 12 core M3 Mac across 10 runs, while the PR was in review:

| Query | Server | Serial | Parallel | Change |
| --- | --- | --- | --- | --- |
| `//...` | warm | 2.03s | 0.44s | -78.3% |
| `//...` | cold | 12.89s | 11.80s | -8.4% |
| `deps(//...)` | warm | 4.07s | 2.00s | -51.0% |
| `deps(//...)` | cold | 20.65s | 19.28s | -6.7% |

For reference `//...` was 90,409 targets, and `deps(//...)` was 358,480. A cold server has to load every package first, and the flag does nothing for that part.

## How it works

Building and serializing a proto can happen on any thread. The writing, however, has to stay on one thread, as whatever is reading the output expects the same bytes in the same order as before.

Targets are split into chunks of 50, and a fixed pool with one thread per available processor turns each chunk into a byte array. The query thread does all of the writing and always takes the oldest chunk first:

```java
for (List<Target> targets : Iterables.partition(partialResult, TARGETS_PER_CHUNK)) {
  if (pendingChunks.size() == MAX_PENDING_CHUNKS) {
    writeChunk(pendingChunks.removeFirst());
  }
  pendingChunks.addLast(executor.submit(() -> serializeChunk(targets)));
}
while (!pendingChunks.isEmpty()) {
  writeChunk(pendingChunks.removeFirst());
}
```

If a later chunk finishes early it sits in the queue until everything ahead of it has been written.

The queue also puts a cap on memory. It holds at most two chunks per worker, and once it's full the loop has to write the oldest one before submitting another. So when the output is slow, Bazel stops reading new targets instead of piling up finished work.

I went with 50 since that comes out to roughly 0.5 MB at the average target size in the issue, which is large enough to be worth scheduling a task for. The earlier PR used chunks of around 5 MB, and a full queue of those would take up ten times the memory. Workers also return bytes rather than finished protos, since that leaves fewer live objects in memory while a chunk waits its turn.

The byte arrays aren't presized either. During the benchmark runs I couldn't find enough overlap in the sizes to warrant it, and any fixed value like 512 KiB would be over-sized in the vast majority of cases.

## Caveats

I left queries with `--proto:rule_classes` running serially. That option attaches the rule class details to the first rule of each class in the stream, so workers building targets at the same time would be racing over which one is first. When it's set the query falls back to the original code.

Most of the PR is tests. They check that the output is byte-identical to the serial version, and cover workers finishing out of order, I/O and serialization errors, interruption, and thread cleanup. If anything does fail, the pending chunks are cancelled and the original error is the one reported.

The flag is off by default. It landed in October 2026 and is available from Bazel 9.4.0.
