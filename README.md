# sox-ng

Container images with [SoX_ng](https://codeberg.org/sox_ng/sox_ng), the maintained fork of SoX. `sox` converts audio files from one format to another and runs effects on them on the way: resampling, normalizing, trimming, mixing channels, filtering, and analysis such as statistics, loudness and spectrograms. `soxi` shows a file's sample rate, channels, length and encoding. Both are compiled from the release tag on Ubuntu and Alpine. The default image also contains FFmpeg, through which sox reads AAC, M4A, video files and other formats it cannot read itself. The images are rebuilt when SoX_ng publishes a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by the SoX_ng project. Report problems with the image in this repository and problems with SoX_ng itself [upstream on Codeberg](https://codeberg.org/sox_ng/sox_ng/issues).

## Quick start

Convert a file in the current directory:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/sox-ng input.wav output.flac
```

sox recognizes the input format from the first bytes of the file, falling back to the extension, and picks the output format from the extension. `-t <type>` before a file name sets its format. Effects go after the output file and run in the order given. This normalizes the peak level to -1 dBFS, resamples to 16 kHz and mixes the channels down to mono:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/sox-ng input.flac output.wav norm -1 rate 16k channels 1
```

For Opus, `-C` before the output file sets the bit rate of the whole stream in kbit/s. `-C 96` is a constant bit rate and `-C -96` a variable one:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/sox-ng input.wav -C -96 output.opus
```

With `-n` in place of the output file, sox runs the effects and writes no audio. `stat -e` prints statistics and the EBU R 128 loudness, and `spectrogram` draws a PNG image:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/sox-ng input.wav -n stat -e
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/sox-ng input.wav -n spectrogram -o spectrogram.png
```

The entrypoint runs `sox` under `tini`. For `soxi`, override it:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint soxi \
  ghcr.io/randomcontainers/sox-ng input.flac
```

`sox -h` lists every format and effect the image supports, and `sox -h <name>` describes one of them. The man pages are not in the image. [sox_ng.1](https://codeberg.org/sox_ng/sox_ng/src/branch/main/sox_ng.1), [soxeffect_ng.7](https://codeberg.org/sox_ng/sox_ng/src/branch/main/soxeffect_ng.7) and [soxformat_ng.7](https://codeberg.org/sox_ng/sox_ng/src/branch/main/soxformat_ng.7) on Codeberg describe every option, effect and format. They follow the development branch, so they can describe some that the released version in the image does not have.

## Program names

SoX_ng is one program, `sox_ng`, that acts according to the name it is started with. The images are built with its `--enable-replace` option, which also installs every name without `_ng`, as the `sox` packages of Debian and Ubuntu do:

| Name | Same as | What it does |
|---|---|---|
| `sox` | `sox_ng` | Converts files and runs effects |
| `soxi` | `soxi_ng` | Shows a file's sample rate, channels, length and encoding |
| `play` | `play_ng` | Plays files on a sound device |
| `rec` | `rec_ng` | Records from a sound device |

`play` and `rec` use ALSA and need the host's sound device, so they work on Linux hosts only. Docker Desktop has no sound device to pass on.

```sh
docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  --device /dev/snd --group-add "$(getent group audio | cut -d: -f3)" \
  --entrypoint play ghcr.io/randomcontainers/sox-ng input.flac
```

`-e AUDIODEV=<device>` selects another ALSA device, such as `hw:1,0`. If PipeWire or PulseAudio is using the card at that moment, ALSA reports `Device or resource busy`.

## Formats FFmpeg reads

For AAC, M4A, MP4, MKV, WMA, AC-3 and the other formats that `sox -h ffmpeg` lists, sox starts `ffmpeg`, which decodes the file, and reads the audio from it. sox fails if `ffmpeg` does. This needs the default image, since `slim` has no FFmpeg. `-t ffmpeg` sends any input through FFmpeg. These formats can be read but not written:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/sox-ng input.m4a output.flac
```

To write AAC or another format sox has no writer for, pipe sox's output to `ffmpeg`, which is also in the default image:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint sh \
  ghcr.io/randomcontainers/sox-ng -c \
  'sox input.flac -t wav - norm -1 | ffmpeg -loglevel error -i - -c:a aac -b:a 160k output.m4a'
```

## What is in the image

| Area | Details |
|---|---|
| Programs | `sox`, `soxi`, `play` and `rec`, also with `_ng` after the name (see [Program names](#program-names)) |
| Read and write | WAV, AIFF, AU, FLAC, MP3 (libmad and LAME), Ogg Vorbis, Opus (opusfile and libopusenc), WavPack, GSM, LPC-10, raw PCM and the other formats built into SoX_ng; CAF, W64, MAT, PAF, XI and more through libsndfile |
| Read only | MP1 and MP2; in the default image, AAC, M4A, MP4, MKV, WMA and the other formats FFmpeg decodes |
| Effects | Every built-in effect, including `spectrogram` (libpng and FFTW), `dolbyb` (Dolby B decoding and encoding), `speexdsp` (noise reduction and automatic gain control) and `stat -e` (EBU R 128 loudness, libebur128). `--multi-threaded` runs the channels of an effect in parallel with OpenMP |
| Default image | FFmpeg (`ffmpeg` and `ffprobe`), for the formats above and for writing formats sox cannot |

Not included:

- Sound drivers other than ALSA, such as PulseAudio and libao.
- `--magic` file type detection, which needs libmagic.
- LADSPA plugins and loading formats as modules: every format is built into the library.
- AMR-NB and AMR-WB: opencore-amr is Apache-2.0 licensed, which cannot be combined with the GPL-2.0-only parts of SoX_ng.
- Writing MP2, which needs twolame. Alpine does not package it, so it is left out on both distros.
- Reading `http://`, `https://` and `ftp://` URLs: sox runs wget, wget2 or curl for them, and the images have none of them (sox does not use the BusyBox `wget` in the Alpine images). Download the files first.
- The man pages, headers and pkg-config files.

The configure options, the configure summary and the commit are in `/usr/local/share/randomcontainers/sox-ng/buildinfo`.

## Default or slim

Use the default image (`latest`) for general work. It adds FFmpeg, so sox reads AAC, M4A and video files (see [Formats FFmpeg reads](#formats-ffmpeg-reads)), and `ffmpeg` can encode sox's output into formats sox cannot write. `slim` has SoX_ng and the libraries it needs, without FFmpeg. Use it to build your own image, or when your files are WAV, FLAC, MP3, Ogg, Opus or another format sox reads itself.

The default image is also published as `ghcr.io/randomcontainers/sox-ng-ffmpeg`, built in the [sox-ng-ffmpeg](https://github.com/randomcontainers/sox-ng-ffmpeg) repository with the same contents and a different digest.

## Tags

`<version>` is a SoX_ng release such as `14.9.0.1`. `<minor>` and `<major>` are its shorter forms, `14.9` and `14`, and follow the newest release in that series. SoX_ng gives patch releases a fourth number: `14.9.0.1` is the first patch release of `14.9.0`. A patch release also has the tags of the release it patches, so `14.9.0`, `14.9.0-slim`, `14.9.0-alpine` and the other `14.9.0` tags without a distro version are `14.9.0.1` now and move to `14.9.0.2` if there is one. Tags ending in `ubuntu26.04` or `alpine3.24` have the exact version only.

| Default (with FFmpeg) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current SoX_ng version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

`norm`, `reverse` and `repeat` keep the whole input in a temporary file in `/tmp`. `--temp <directory>` puts these files somewhere else.

## Untrusted files

sox parses several dozen audio formats with readers written in C, and SoX_ng releases often fix crashes and memory errors in them. sox chooses the reader from the first bytes of an input file and uses the extension only when it does not recognize them, so a file named `upload.wav` can still be read as VOC or AIFF. Put `-t <type>` before the input file to accept only the format you expect. For uploads and other files from unknown sources, also mount the input read-only, write to a separate directory and take away what the container does not need:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/uploads:/in:ro" -v "$PWD/out:/work" \
  --network none --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges \
  --memory 512m --pids-limit 16 \
  ghcr.io/randomcontainers/sox-ng -t wav /in/upload.wav output.flac
```

sox runs FFmpeg without a shell, so file names reach it unchanged. An input name that starts with `|` is different: sox runs the rest of it as a shell command and reads the command's output. A script that passes file names from elsewhere should give them as paths, such as `./name` or `/in/name`. sox also expands `*`, `?` and `[...]` in file names itself, which `--no-glob` before each name turns off, and it opens a name ending in `.m3u` or `.pls` as a playlist even after `-t`. Entries of `.m3u` and `.pls` playlists cannot run commands; sox stops at one that starts with `|`.

## Extending the slim image

Use a `slim` tag as the base for your own image. It has no FFmpeg, so FFmpeg updates do not rebuild it. The packages SoX_ng needs are listed in `/usr/local/share/randomcontainers/sox-ng/runtime-deps`. This image adds a script that prepares recordings for speech recognition:

```dockerfile
FROM ghcr.io/randomcontainers/sox-ng:slim-alpine@sha256:...
COPY --chmod=755 to-16k.sh /usr/local/bin/to-16k
ENTRYPOINT ["tini", "--", "to-16k"]
```

```sh
#!/bin/sh
# to-16k.sh: write a 16 kHz mono copy of each file given, as <name>.16k.wav
set -eu
for f in "$@"; do
  sox "$f" "${f%.*}.16k.wav" norm -1 rate 16k channels 1
done
```

The image runs as UID 1000, so switch to `USER root` to install distro packages, then back to `USER 1000:1000`. The entrypoint of the slim image is `["tini", "--", "sox"]`. To pick up new SoX_ng releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/sox-ng:latest \
  --repo randomcontainers/sox-ng --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/sox-ng:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/sox-ng
```

Images from `ghcr.io/randomcontainers/sox-ng-ffmpeg` are built in [randomcontainers/sox-ng-ffmpeg](https://github.com/randomcontainers/sox-ng-ffmpeg), so use `randomcontainers/sox-ng-ffmpeg` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/sox-ng:latest --format '{{ json .SBOM }}'
```

SoX_ng is compiled here, so it is not in the SBOM and image scanners do not check it. Its version and commit are in `/usr/local/share/randomcontainers/sox-ng/buildinfo`. The codec libraries and ALSA are distro packages and are in the SBOM.

SoX_ng's release tarballs on Codeberg are not signed and their checksums are only in the text of the release notes, its release tags are lightweight and its commits are not signed, so each version is pinned to the commit of its tag. The build clones the `sox_ng-<version>` tag of [sox_ng/sox_ng](https://codeberg.org/sox_ng/sox_ng) and stops unless the tag points to the commit recorded in `package.yml`, so a tag that is moved after the version was picked up fails the build. It also stops when `configure` leaves out one of the formats, effects or libraries listed above.

## Updates

The project checks the `sox_ng-<version>` tags of [sox_ng/sox_ng](https://codeberg.org/sox_ng/sox_ng/tags) on Codeberg several times a day. A release is picked up once its tag is 24 hours old. The new version and the commit of its tag are then committed to `package.yml` and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built. SoX_ng sometimes releases fixes for older series on the same day as a new release, such as 14.7.2 and 14.6.3 next to 14.8.1; those are not built, and neither are snapshot tags such as `sox_ng-14.9.0+git20261201`.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new FFmpeg image is published, and all of them at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_COMMIT=<commit from package.yml> \
  -t sox-ng:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs. The default image is generated from the `combos` entry in `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci).

## Licenses

SoX_ng is distributed under the GNU General Public License, version 2 (GPL-2.0-only). Its source files are under GPL-2.0-only, GPL-2.0-or-later or the GNU Lesser General Public License 2.1 or later (LGPL-2.1-or-later); most of libsox_ng is LGPL-2.1-or-later. The MOD reader is LGPL-2.0-or-later and `keymap.c` LGPL-2.0-only. libsox_ng also contains libdolbyb (GPL-2.0-only), the LPC-10 codec and a libmad decoding loop from madlld (both BSD-3-Clause), the G.711 tables (SPDX `HPND-Pbmplus`) and WAV format codes from mingw-w64 (ZPL-2.1). The license label of the slim image is `GPL-2.0-only AND GPL-2.0-or-later AND LGPL-2.0-only AND LGPL-2.0-or-later AND LGPL-2.1-or-later AND BSD-3-Clause AND HPND AND HPND-Pbmplus AND ZPL-2.1 AND LicenseRef-SoX-notices`.

Older code under short permissive notices is compiled in as well. In the label, `HPND` is the last item below and `LicenseRef-SoX-notices` stands for the others:

- the SoX files marked "freely redistributable" by Lance Norskog, Guido van Rossum and other contributors
- Takuya Ooura's FFT
- Sun's G.721 and G.723 code
- Apple's conversion to IEEE 754 numbers in the AIFF code
- Stephan M. Bernsee's pitch shifter in the `bend` effect (Wide Open License)
- the ADPCM framing from Stichting Mathematisch Centrum in the Psion `prc` format

`/usr/local/share/randomcontainers/sox-ng/licenses/` has SoX_ng's `COPYING` with the GPL-2.0 text, libdolbyb's `COPYING`, and a `NOTICE` file for each piece of third-party code named above, copied from its source file. `NOTICE.sox` collects the notice of each freely redistributable SoX file. The SoX_ng source tree has no copy of the LGPL or of the BSD-3-Clause license the LPC-10 files refer to, so `LGPL-2.0` and `LGPL-2.1` there are the texts published by the Free Software Foundation and `BSD-3-Clause` the SPDX text, all from [`licenses/`](licenses/) in this repository. GSM and libebur128 are linked from the distro, not compiled from the copies in the SoX_ng tree. libsndfile, libmad, LAME, FLAC, libvorbis, opusfile, libopusenc, WavPack, libgsm, libebur128, FFTW, SpeexDSP, libpng, ALSA and the other libraries from Ubuntu or Alpine keep their own licenses; the SBOM lists them.

The corresponding source for each image:

- SoX_ng: every version has a GitHub release in this repository, named `v<version>`, with `sox_ng-<version>.tar.gz`, a `git archive` of the commit that was compiled. The build applies no patches. `/usr/local/share/randomcontainers/sox-ng/source` lists that release and the commit on Codeberg.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every configure option.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The default image adds FFmpeg, licensed under GPL-3.0-or-later; its license files and corresponding source are described in the [ffmpeg](https://github.com/randomcontainers/ffmpeg#licenses) repository.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
