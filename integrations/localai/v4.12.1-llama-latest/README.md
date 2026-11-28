# LocalAI v4.12.1 with maintained llama.cpp

This directory preserves the LocalAI source adapter for the maintained
`pi0n00r/llama.cpp` backend. The authoritative build and publication recipe is
the exact `pi0n00r/localai-runtime` commit recorded in `SOURCE.lock`; this
source repository does not publish LocalAI images or aliases.

`latest` is resolved once at preparation time. `SOURCE.lock` records the exact
LocalAI source, upstream runtime image, llama.cpp source, ROCm base, gRPC builder,
platform, and GPU target used by the build. The floating source branch is never
consulted during the build.

LocalAI v4.12.1 carries a score-task patch for its llama.cpp backend. Current
llama.cpp changed the checkpoint container and logits predicate, so the workflow
fetches the source-equivalent rebase from the exact `localai-runtime` commit and
verifies its hash before building. The retired LocalAI TTS patch is likewise
hash-checked and then removed because its feature is native in this llama.cpp
ancestry.

The LocalAI source adapter also follows the current multimodal rerank and
decision signatures, passing empty media for the text-only rerank contract and
the projector's actual audio capability for decision parsing. It includes the
split realtime, prompt-cache, and slot-scheduler implementation files in
LocalAI's guarded single-translation-unit gRPC build.

The authoritative runtime recipe publishes these tags:

- `ghcr.io/pi0n00r/localai:v4.12.1-llama-d14460c1c`
- `ghcr.io/pi0n00r/localai:v4.12.1-llama-latest`

Both tags are mutable aliases for a digest-addressed build. Restore by digest;
changing either alias does not automatically update production.

The image targets ROCm 7.2.1 and `gfx1151`. The backend lives at
`/var/lib/local-ai/backends/llama-cpp`, leaving `/backends` available for
operator-managed backends. User-installed backends retain LocalAI's normal
precedence over the embedded system backend.

This is a build artifact, not a production promotion. Promotion still requires
the established full-context, LocalAI routing, tool-call, structured-output,
authentication, dual-stack, and running-hash gates on the target host.
