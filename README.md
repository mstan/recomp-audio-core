# recomp-audio-core

Current licensing and the grant for existing owner contributions are documented in [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

Shared portable C99 host audio clock bridge extracted from qualified NES and
Genesis implementations. It consumes interleaved S16 native PCM and produces
interleaved S16 device-rate PCM through a persistent polyphase resampler, bounded
ring, normalized-fill controller, startup gate and stall concealment. No guest
instruction execution, console synthesis or mixer is included.

## Consumer contract

Link `recomp-audio::core` and include `recomp_audio.h`. Call
`rab_config_defaults`, set channels/source_rate/host_rate and choose
`delivery_profile` before `recomp_audio_create`:

- `RECOMP_AUDIO_GENESIS` (0): bounded coarse/refined stall-loop search and queue
  refill before recovery, matching the pinned Genesis donor.
- `RECOMP_AUDIO_LEGACY_NES` (1): exhaustive stall-loop search and immediate
  recovery, matching the pinned NES donor.
- `RECOMP_AUDIO_GBA` (2): the qualified GBA bounded-stall concealment/fade profile.

Profiles stay fixed for an instance. They describe existing device delivery
behavior, not guest execution backends. There is no silent runtime fallback.
Push source blocks with `recomp_audio_push`; the device callback requests its
exact output frame count with `recomp_audio_pull`. Observe fill and counters
with `recomp_audio_fill_ms` and `recomp_audio_stats`. Reset when pausing/loading
requires discarded history; destroy only after stopping the callback.

**The caller must serialize push, pull, reset, observation and destruction.**
The inherited queue is not lock-free: overflow advances the consumer cursor.
Use the existing device lock or an equivalent exclusion primitive. The API adds
no per-sample callbacks, worker threads, SDL dependency or device/window.
Each instance owns its buffers and controller state. The host owns its source
clock, device lifecycle, device locking, pause/resume policy and capture sink.
Capture the producer PCM or returned output blocks at the same observation
point used previously; this extraction does not move capture across mixing,
gain or resampling.

`recomp_audio_drc.h` also exposes the donor-compatible direct `rab_*` block API
for source consumers. `rab_reset` reuses the allocated filter/ring;
`rab_try_push_prepared` copies normalized F32 blocks only when it can prove
scalar overflow handling unnecessary, and reports refusal without mutation.
On refusal use the original S16 block with `rab_push`. Config layout adds a
profile field; initialize with defaults instead of positional initializers.
Raw serialized `rab_bridge` structures are not a stable file format.

## Build and checks

`recomp-audio::session` and `recomp_audio_session.h` separately provide native
PCM delivery and output-session ownership. The packet profile retains a bounded
single-producer/single-consumer queue, drop-new overflow, timestamp pruning that
keeps the last block, and one device pull plus 20 ms of PCM for paced startup.
It allocates its fixed store once and copies each accepted producer block once;
consumption borrows that slot directly until release. Clear restores startup
priming and resets recovery. The consumer calls `recomp_audio_packet_finish_pull`
once after each completed device pull; only measured unit-rate shortages start
reserve collection for following pulls. The shortage itself remains counted;
unpaced or unobserved pulls do not initiate recovery.

The output owner opens a paused stream, sets saved gain before resume, preserves
the prior playback on failed replacement, serializes clear against callbacks,
and detaches/destroys the device before discarding and destroying source data.
Source/destination frame units and sticky resampling uncertainty remain distinct
in pull observations. Backend callbacks supply system calls; observer callbacks
retain diagnostic identity and clock bindings. No worker or second queue is
created. `rust/` supplies the matching C ABI, packet endpoints and SDL3 bindings;
the caller supplies its subsystem context, gain and diagnostic observer.

Existing resampler/delivery, PlayStation, GBA and NDS profiles retain their
separate contracts and interfaces. The native session has no SDL or GPL source
dependency. Optional backends retain their own licenses and must remain separate
from this MIT target.

Already-produced native PCM can use the same output lifecycle with
`RecompAudioSource.fill == NULL`. The backend then receives no pull callback;
the caller feeds its native stream in its existing format, including F32,
without introducing S16 conversion, a queue, resampling or clock correction.
Only pull sources require `sink.info` and `sink.put`; all lifecycle callbacks,
ownership transfer and failed-replacement behavior are unchanged. The caller
serializes stream writes with clear/replacement/close.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure --timeout 0
```

The tests compile frozen, unmodified donor implementations in separate
translation units and compare every output sample, ring hash, controller and
concealment state, cursor and diagnostic counter. Scenarios cover two profiles,
mono/stereo, five source rates, two device rates, startup, sustained irregular
blocks, starvation/recovery, overflow, wrapping, reset and nonfinite dimensions.
Additional checks cover prepared-F32 refusal above exact-double counts and C++
linkage of the opaque C interface. The core uses portable scalar math; no
assembly or platform-specific intrinsics are required.

Component checks do not establish game integration, live device latency,
speaker quality, netplay compatibility or a runtime performance improvement.
The original system consumers and their production pins are unchanged.

## Provenance and licensing

Exact donor revisions and byte hashes are in `PROVENANCE.json`. Frozen headers
under `tests/oracles` are test-only originals, not production implementations.
The shared implementation retains the pinned Genesis code except for the
explicit legacy-NES policy, config validation and extraction wrapper. No
previously rejected synthesis-to-device pipeline replacement is included.

The default core and session targets are MIT; see `LICENSE` and
`LICENSE-SCOPE.md`. Optional Aurora GPL-profile sources retain their separate
terms and are excluded from those targets. Donor permission grants remain in
`licenses/`. No game images, assets,
firmware, captures or generated guest source are distributed here.

## Used by

Public repositories that pin this core as a submodule today:

- [ndsrecomp](https://github.com/RetroPortingToolKit/ndsrecomp) — Nintendo DS
- [psxrecomp](https://github.com/RetroPortingToolKit/psxrecomp) — Sony PlayStation
- [gbarecomp](https://github.com/mstan/gbarecomp) — Game Boy Advance
- [segagenesisrecomp](https://github.com/mstan/segagenesisrecomp) — Sega Genesis / Mega Drive
- [smsggrecomp](https://github.com/mstan/smsggrecomp) — Sega Master System / Game Gear

---

<p align="center">
  <sub><b>R.A.I.D. — Retro AI Development</b> · a Discord for AI-assisted retro reverse-engineering, decomp &amp; recomp</sub>
</p>

<p align="center">
  <a href="https://discord.gg/Ad9BwSzctP"><img src=".github/raid-discord.png" alt="Join the Retro AI Development (R.A.I.D.) Discord" width="200"></a>
</p>

The PSX bridge keeps its existing priming behavior with `fast_resume_ms = 0`
(the default). A positive reserve below `target_ms` applies only after a real
underrun; startup and a depleted intentional sink still prime at the full
target, using the existing fade-in. The optional `diagnostic` callback observes
pull, overflow, underrun and resume events on their caller threads. It is null
by default; consumers own clocks, formatting and rate limiting. An observer
must not re-enter or modify the bridge.
