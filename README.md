# mkv-stereo-downmix

**Downmix 5.1 or 7.1 audio in MKV films to lossless stereo PCM with adjustable channel weights and optional dynamic range compression.** The video and selected original audio tracks are copied without re-encoding.

## Why this exists

This project started with a familiar problem on two speakers: turn the volume up enough to hear the dialogue and the next action scene is far too loud. Turn it back down and you miss the next line.

The goal was to watch a whole film at a comfortable volume without constantly reaching for the remote, while keeping the detail and sense of space in the soundtrack.

The script [mixes the surround channels down to stereo](#how-the-stereo-mix-works) ahead of time instead of leaving that decision to the TV. You can then [choose how much to narrow the gap between quiet and loud passages](#which-mode-should-i-use). Compression is off by default.

The script creates a second MKV with the first video track, **48 kHz, 16-bit stereo PCM** as the default audio track, and the selected original audio tracks after it. The original file stays untouched.

**The new copy has no embedded subtitles or attachments.** That includes forced subtitles for foreign-language scenes. Keep the original if you need them.

For the playback tests behind these choices, see [Why 16-bit PCM?](#why-16-bit-pcm).

## Quick start

You need Linux, Bash, FFmpeg (including `ffprobe`), MKVToolNix (`mkvmerge`), `jq` and standard GNU command-line tools. You don't need a Plex server, Docker or a compiler.

On Linux distributions that use `apt`:

```sh
sudo apt update
sudo apt install ffmpeg mkvtoolnix jq
```

Download [mkv-stereo-downmix](./mkv-stereo-downmix) using GitHub's **Download raw file** button, or use **Code → Download ZIP** and extract it. Open a terminal in the folder containing the script. Run it as your regular user.

```sh
chmod +x mkv-stereo-downmix
./mkv-stereo-downmix --help
```

Replace the example path with your film. Preview the selected tracks, mode and output name first. The dry run reads the input and checks free space without writing a film or contacting Plex.

```sh
./mkv-stereo-downmix --dry-run --mode standard "Film (2025).mkv"
./mkv-stereo-downmix --mode standard "Film (2025).mkv"
```

This writes `Film (2025) - Stereo Lossless.mkv` beside the original. The script never overwrites an existing file.

You don't need to keep both files. Once you've checked playback and audio sync, you can delete the original if you don't need any of the omitted tracks, subtitles or attachments.

**The new MKV keeps the original surround track without re-encoding it.** You can run the script on that file at any time with different downmix or compression settings to find the sound you prefer. Each run builds a fresh stereo mix from the surround audio, not from the previous stereo mix.

For example, try `light` on the file you just created:

```sh
./mkv-stereo-downmix --mode light --label "Light" \
  "Film (2025) - Stereo Lossless.mkv"
```

## Which mode should I use?

`--mode` controls dynamic range, not the balance between channels. After the [stereo fold](#how-the-stereo-mix-works), the compressor varies the gain according to how loud each passage is relative to dialogue. Each compression profile defines three input level ranges:

- **Quiet:** Amplify the signal by up to 6 dB (upward compression).
- **Middle:** Leave the level unchanged.
- **Loud:** Reduce the gain as the signal gets louder (downward compression).

The thresholds between these ranges depend on the mode:

- **`standard`** — Based on Dolby Film Standard. Lifts quiet passages and progressively reduces the gain on louder ones.
- **`wide`** — A custom profile with the same quiet lift as `standard`. It leaves more room above dialogue before compressing loud passages more sharply.
- **`light`** — Based on Dolby Film Light. Leaves a wider range on either side of dialogue unchanged.
- **`off`** (default) — No dynamic range compression. Preserves the dynamics of the stereo mix.

### Reading the compression curves

Read from quiet to loud. **0 is the film's estimated dialogue level**, not digital silence or maximum volume. Each character spans 1 dB of input level. The symbols show what the compressor does in that range, not the size of the gain change.

```text
          -25  -20  -15  -10   -5    0   +5  +10  +15  +20  +25 dB
            |    |    |    |    |    |    |    |    |    |    |
off         --------------------------------------------------
standard    +++++++++++++++++++++++++-----//////////##########
wide        +++++++++++++++++++++++++----------###############
light       +++++++++++++++--------------------//////////#####

+  Lift quiet sounds, up to 6 dB    -  Leave unchanged
/  Compress at 2:1                  #  Compress at 20:1
```

In the `+` region, the script adds 1 dB of gain for every 2 dB below the unchanged range, up to 6 dB. On the loud side, 2:1 means a 2 dB rise in the input becomes a 1 dB rise in the output. At 20:1 it takes a 20 dB rise to get that same 1 dB. That's strong compression, **not a hard limiter**. Short hits can still get through before the gain changes.

For example, a sustained sound 8 dB above dialogue comes out at **+6.5 dB** in `standard` but stays at **+8 dB** in `wide`. That's the difference you might hear in a swelling soundtrack before the loudest effects arrive.

The curves for `standard` and `light` are based on [A Guide to Dolby Metadata](https://professionalsupport.dolby.com/s/article/A-Guide-to-Dolby-Metadata?language=en_US). The level measurement and timing are specific to this script.

### What drives the compressor?

The script estimates dialogue level from the loudness of the centre channel over the whole film, weighted as it contributes to stereo. It's a reference, not speech detection. Music and effects in the centre count too. Use `--dialogue-level -27` with a mode or curve to supply a reference in LUFS instead.

After mixing, the script measures the stereo signal with K-weighting and 50 ms smoothing. It applies **one gain to both channels** across all frequencies, so it doesn't move sounds left or right or boost voices in isolation. Gain falls with a 20 ms time constant and rises with an 800 ms time constant.

To design your own curve, `--curve 6,0,5,10` reproduces `standard`. The numbers are maximum lift, lower and upper edges of the unchanged range relative to dialogue, and width of the 2:1 cut, all in dB. `wide` uses `6,0,10,0`: a zero width skips straight to 20:1.

## Choosing audio tracks

The script looks for at least six channels, preferring English (`eng`) over untagged audio. Within a language it prefers TrueHD, then other recognised lossless codecs, then more channels. Use `--lang` to choose another language. The selected source and other original audio in that language follow the stereo track. `--keep-all-audio` also keeps other languages.

To choose a specific mix, list the tracks with `mkvmerge` and pass its track ID, not the FFmpeg stream number. Set `--lang` to match the source so the stereo track gets the right language tag.

```sh
mkvmerge -i "Film (2025).mkv"
./mkv-stereo-downmix --dry-run --lang jpn --audio-track 2 "Film (2025).mkv"
```

## How the stereo mix works

**`--fold` chooses how the channels combine. `--mode` adjusts the dynamics afterwards.** The defaults are `--fold auto --mode off`. You can change either one without changing the other.

- **`--fold auto`** (default) asks FFmpeg's TrueHD decoder for stereo with `-downmix stereo`. If the decoder returns two channels, the script uses them directly. Otherwise it uses the manual weights below. It doesn't search for a separate stereo track.
- **`--fold standard`** uses the conventional [Dolby Lo/Ro stereo downmix](https://professionalsupport.dolby.com/s/article/How-do-the-5-1-and-Stereo-downmix-settings-work?language=en_US). The centre and surrounds are each 3 dB below the fronts. For 7.1, the script folds the rears into the surrounds first, so their contributions also drop by 3 dB compared with the default manual mix.
- **`--fold custom`** starts from the default manual weights and lets you change individual channels. Both `standard` and `custom` decode the full surround track, even on TrueHD sources.

To try the conventional fold with the `wide` compression curve:

```sh
./mkv-stereo-downmix --fold standard --mode wide --label "LoRo Wide" "Film (2025).mkv"
```

### Adjusting individual channels

Use percentages from **0 to 100**, including decimals. Each weight is independent: 100 means full strength before the script reserves 6 dB of headroom, and 0 mutes that contribution. They don't need to add up to 100. Changing `--front` doesn't rescale the other weights.

| Switch | Contribution | Default (approx.) |
| --- | --- | ---: |
| `--front` | Front on each side | 100% |
| `--centre` | Centre to both sides | 70.8% |
| `--surround` | Surround on each side | 100% |
| `--rear` | Rear to same side (7.1) | 87.1% |
| `--rear-cross` | Rear to opposite side (7.1) | 49% |
| `--lfe` | Effects to both sides | 0% |

For example, bring the centre forward, reduce the surrounds and add a little LFE. Use `--dry-run` to see the effective gains before writing a file.

```sh
./mkv-stereo-downmix --dry-run --fold custom \
  --front 100 --centre 85 --surround 60 --lfe 15 \
  --mode standard --label "Dialogue" "Film (2025).mkv"
```

Any numeric weight selects `custom` automatically. Don't combine percentages with `--fold auto` or `--fold standard`. Omitting a weight keeps its default. `--rear` and `--rear-cross` require 7.1 and are independent of `--surround`. If you mute the centre while using compression, supply `--dialogue-level` because the script can't measure a muted channel.

To compare just the surround level, use `--fold custom` for both copies, including the baseline. That keeps the decoder path the same even on TrueHD. Use distinct labels so the files can sit side by side.

```sh
./mkv-stereo-downmix --fold custom --surround 100 --label "Surround 100" "Film (2025).mkv"
./mkv-stereo-downmix --fold custom --surround 70.8 --label "Surround 71" "Film (2025).mkv"
```

### Where the default weights come from

The default manual weights, used for sources such as **DTS-HD MA**, come from comparing the stereo decoder output with the surround channels in excerpts from 16 TrueHD films. The front, centre and surround balance was consistent across most of them. Rear-channel mixes varied, so the script uses the most common pattern in those samples.

For `5.1` and `5.1(side)`, the left speaker gets the left front, the left surround and a share of the centre. The right speaker gets the mirror image. The centre feeds both speakers equally, placing dialogue in the middle. For `7.1`, each rear also feeds both speakers, more strongly on its own side.

| Input | Left output | Right output |
| --- | ---: | ---: |
| Front left | 0.501 | — |
| Front right | — | 0.501 |
| Centre | 0.355 | 0.355 |
| Surround left | 0.501 | — |
| Surround right | — | 0.501 |
| Rear left (7.1) | 0.437 | 0.245 |
| Rear right (7.1) | 0.245 | 0.437 |
| LFE (optional) | 0.125 | 0.125 |

These are amplitude multipliers, rounded to three decimals. The front and surround on each side have equal weight. The centre sits 3 dB below each front. The rear contributions are 1.2 dB below the surround on the same side and 6.2 dB below it on the opposite side. The numbers already include 6 dB of headroom for summing the channels.

The manual mix omits the low-frequency effects channel (the “.1”) by default. Bass in the main channels stays in the mix. **`--lfe` without a number** adds the LFE signal at the fixed gain shown above without changing your fold, even with TrueHD decoder stereo. **`--lfe 15`** instead selects a custom fold and applies 15% before headroom, about 0.075 per side.

### Peak protection

An early listening test used a peak limiter. The current script instead measures the peak of the finished mix, after any compression. If it exceeds −0.1 dBFS, the script turns down the **entire film by one fixed amount**. This also applies to `off` and preserves the difference between quiet and loud scenes. The script works in 32-bit floating point and applies triangular dither when converting to 16-bit PCM.

## Why 16-bit PCM?

The goal was to send a predictable stereo mix to two speakers without asking Plex to encode it again or the TV to decide how to combine six channels. The following results are from the Plex app on a **Samsung QN90B** running Tizen 6.5. Other TVs and app versions can behave differently.

[Samsung's 2022 TV specifications](https://developer.samsung.com/smarttv/develop/specifications/media-specifications/2022-tv-video-specifications.html) list DTS audio as unsupported. In one test, Plex Media Server converted DTS-HD MA 5.1 to **AAC 5.1 at 774 kbps**, leaving the TV to make stereo.

In separate Direct Stream tests, stereo PCM and 448 kbps AC-3 were delivered as **stereo AAC at approximately 258 kbps**. These results apply to the tested Plex client and server combination. They don't establish a bitrate limit for the TV or the audio formats.

On the two-speaker setup, dialogue sounded buried and action scenes were loud. The TV might tune its downmix for its own speakers, but the tests didn't establish which channel weights or processing it used. Sending stereo removes that unknown without assuming it was the only cause.

### Playback tests

The tests kept the same video and MKV container and changed the audio format, track order and subtitles. With Direct Play allowed but not forced, only one of the three lossless options below played directly.

| Stereo track | Normal playback | Forced Direct Play |
| --- | --- | --- |
| 24-bit FLAC | Converted to AAC | Audio lagged |
| 24-bit PCM | Converted to AAC | Looped, then format error |
| 16-bit PCM | Direct Play | In sync, fast seeking |

The FLAC lag persisted after rebuilding the clip with matching audio and video start times. **FLAC and PCM can reproduce exactly the same samples at the same bit depth.** FLAC compresses them losslessly; PCM stores them uncompressed. The script uses 16-bit PCM for playback compatibility, not because it sounds better than FLAC.

Track order mattered too. With **16-bit PCM first**, the original DTS track could stay in the file. Adding Blu-ray image subtitles (PGS) triggered AAC conversion even with no subtitle selected or marked as default. Removing them restored Direct Play. The script omits all embedded subtitles rather than assuming other subtitle formats will work.

The stereo track has a **fixed bitrate of 1,536 kbps**: 48,000 samples per second × 16 bits × 2 channels. That's 1.536 Mbps in every mode, regardless of the source. The total film bitrate varies. “Lossless” describes how the new stereo samples are stored, not a reversible conversion of surround to stereo or a way to recover detail lost in a lossy source.

## Disk space and checks

Allow space for another copy of the film. The stereo track adds about 690 MB per hour. The script requires more than the input size plus 4 GiB free in the output folder. Use `--out-dir` to choose another existing folder.

Temporary audio goes in `/var/tmp` unless you set `--work-dir`. For each hour of film runtime at 48 kHz, allow roughly 2.1 GB of scratch space with compression off or 2.8 GB with it on. Budget for both scratch and output if they share a disk. Scratch space is not checked separately.

Before giving the copy its final name, the script checks the default stereo track, absence of subtitles, video packet count, audio coverage and how closely audio and video packets are interleaved. This can take time on large files. It doesn't verify HDR metadata or guarantee playback on a particular device.

## Using the copy with Plex

To check whether the stereo PCM track plays without conversion, look for **Direct Play** in the Plex dashboard during playback. Some clients may still transcode the video or audio.

### Optional: Plex playback monitoring

If conversion competes with streaming on the same disk, `--pause-for-plex` pauses the script's media tools during active Plex sessions. It needs `curl`, `procps`, the Docker CLI and existing permission to run `docker exec` in a local Plex container. Docker access is highly privileged. Don't grant it just to run the converter.

```sh
./mkv-stereo-downmix --pause-for-plex "Film (2025).mkv"
```

The guard reads the token from `Preferences.xml` under the container's `/config` directory and checks the local server on port 32400 every 10 seconds. Set `PSL_PLEX_CONTAINER` if the container isn't named `plex`, or `PSL_POLL_S` to change the interval in seconds. If it can't read the token, the build stops. If a playback check fails, the build continues with a warning. The script never triggers a library scan.

## License

[MIT](LICENSE) © 2026 dcur

Plex and Plex Media Server are trademarks of Plex and used under a [license](https://www.plex.tv/about/privacy-legal/plex-trademarks-and-guidelines/).
