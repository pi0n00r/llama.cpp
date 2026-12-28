<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=MIT
AI-NOTICE:Project=llama.cpp-pi0n00r
AI-NOTICE:Repository=https://github.com/pi0n00r/llama.cpp
-->

# LocalAI integration

LocalAI should consume this fork as its llama.cpp source. The operator does not
apply the gfx1151 patch separately.

The current LocalAI backend pins this fork at
`a1798caa4710c4e0a59bdad63f2e8aae69e1b65f` in its Makefile. LocalAI applies
its ordered backend patches, including LRU cache isolation and the gfx1151
host-buffer guard, to that exact commit. Record the effective repository,
commit and patch set in the build manifest.

From the current LocalAI source tree:

```sh
make -C backend/cpp/llama-cpp \
  BUILD_TYPE=hipblas \
  AMDGPU_TARGETS=gfx1151 \
  llama-cpp-fallback
```

`resolve-source.sh` belongs to the older v4.12.1 integration recipe. Its
moving-master resolution does not select a compatible backend for the current
LocalAI patch series.

## Acceptance

### Current upstream catch-up compatibility

LocalAI upstream `a983a1d4a117be3d4e90cdf99d950795f672039a` pins its
backend series to llama.cpp `a1798caa4710c4e0a59bdad63f2e8aae69e1b65f`.
That series is not interchangeable with the llama.cpp catch-up through
`fd36a77cf9f29abaabf0ab43dbd0667110077e15`: its first score-task patch
already rejects, and a diagnostic continuation encounters further rejects.
Keep the backend source pinned until the complete series and hardware checks
pass at a newer commit.

A candidate is not qualified merely because it compiles. Before promotion on
gfx1151 it must pass:

- split-versus-unsplit long-prompt correctness;
- a full-context generation through the resulting worker;
- LocalAI-routed model discovery and generation;
- tool calling and representative structured-output cases;
- authenticated access and IPv4/IPv6 listener checks; and
- readback of the exact running source and library hashes.

If upstream implements an equivalent correction, retain this fork delta until
the upstream implementation passes the same hardware tests. If the patch no
longer applies cleanly during an upstream catch-up, stop the build rather than
silently falling back to upstream host-buffer behavior.
