---
title: Fixing Bazel's exclusive-if-local on remote execution
date: 2026-12-26
lastmod: 2026-12-30
description: The exclusive-if-local tag is documented to run tests in parallel when they're remote. In practice it ran them one at a time, same as exclusive, so I opened a PR to fix it.
tags: [bazel, java, remote-execution, open-source]
---

Bazel has a tag for tests that can't share a machine, whether that's because they bind to a fixed port, need a GPU, or use up most of the memory:

```python
sh_test(
    name = "foo_test",
    srcs = ["foo_test.sh"],
    tags = ["exclusive"],
)
```

An `exclusive` test runs by itself, and always on the local machine. With remote execution that's a waste, since each test can be given its own worker and there's nothing left to conflict with. `exclusive-if-local` is supposed to cover this. Per the [docs](https://bazel.build/reference/be/common-definitions), it runs the test exclusively if it's executed locally, but in parallel if it's executed remotely.

In practice it ran them one at a time in both cases. [Issue #17834](https://github.com/bazelbuild/bazel/issues/17834) had been open for this since March 2023, with an example where a test using `--runs_per_test 10000` ran 16 at a time remotely, then dropped to 1 as soon as the tag was added.

## Impact

It's most noticeable when an invocation includes a lot of targets, ie a `//...` in CI. TLDR on the wall time, given enough remote workers:

- With the fix: `max(all tests)`
- Without the fix: `max(other tests) + sum(exclusive-if-local tests)`

Anecdotally, implementing the fix in one repository made build and test 2.6 times as fast in wall time, although it varies dramatically based on usage. My argument on the PR was that if it couldn't be merged then the tag should be removed entirely, given that the docs described something it didn't do.

## What was wrong

Before running tests Bazel splits them into three groups: parallel, exclusive, and exclusive if local. A method named `forceExclusiveIfLocalTestsInParallel()` then decides if the last group can run along with the parallel one. There was only a single implementation of that method and it returned `false`, so these tests ran one at a time regardless of whether remote execution was configured.

## The fix

Bazel was only asking the test strategy, which has no idea where a test is going to run. The spawn strategies do, since they're what runs an action in a local sandbox, on a remote worker, or both. EdSchouten had opened [a PR](https://github.com/bazelbuild/bazel/pull/17854) back in 2023 to push the decision down into them, and I built on that in [#29758](https://github.com/bazelbuild/bazel/pull/29758).

By default a spawn strategy answers `false`. The remote strategy answers `true`, but only if there's a remote executor configured, as with just a remote cache the tests are still running locally. One yes from any strategy that could run a test is enough, and that includes the remote side of dynamic execution (where Bazel races a local run against a remote one). The standard test strategy now always says `true`, which leaves it up to the spawn strategies.

The caveat is that this answer applies to the whole build, whilst some of the tests in it can't run remotely at all. A test with both `exclusive-if-local` and `no-remote-exec` always runs locally, so in the parallel group it would be sharing the machine with everything else. Bazel already treated `exclusive-if-local` with `local` as `exclusive`, so I did the same for `no-remote` and `no-remote-exec`:

```java
if (TargetUtils.isLocalTestRule(rule) || TargetUtils.isNoRemoteExecTestRule(rule)) {
  exclusiveTests.add(configuredTarget);
} else {
  exclusiveIfLocalTests.add(configuredTarget);
}
```

There was also some code that would have warned about forcing these tests to run in parallel. I took that out, given that running in parallel on remote workers is what the tag is for.

My fix landed in November 2026 and is in Bazel 8.9.0 and 9.4.0. Earlier 8.x and 9.x releases, 9.3.3 included, still run these tests one at a time.
