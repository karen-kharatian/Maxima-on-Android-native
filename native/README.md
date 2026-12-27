# Native binaries and bundled web content

The app runs three native programs, shipped as `lib*.so` files so that the
package installer extracts them into `nativeLibraryDir` (the only place an app
targeting API 29+ may execute files from):

| File            | Program                                             |
|-----------------|-----------------------------------------------------|
| `libmaxima.so`  | Maxima, compiled with ECL and linked statically     |
| `libgnuplot.so` | Gnuplot, canvas (HTML5) terminal only               |
| `libqepcad.so`  | QEPCAD B with SACLIB (used by Maxima's `qepmax`)    |

plus two data archives the app's installer unpacks into its files directory:
`maxima-<version>.zip` (Maxima's `share/`, `demo/`, and `lisp-utils/` trees)
and `additions.zip` (Gnuplot's canvas JavaScript, QEPCAD B data files, and the
`qepmax` package), and two asset trees the app's web views load directly: the
Maxima manual (`maxima-doc/`) and MathJax.

Everything is built here from pinned upstream sources for `arm64-v8a` and
`x86_64`; none of it is committed to the repository. Nothing in this directory
is needed to build the app itself.

## Layout

```
versions.env           pinned versions, URLs and checksums of all sources;
                       NDK version/SHA-1, ANDROID_API, ABIS and manual languages
Dockerfile             build environment (Ubuntu 24.04 + NDK)
docker-build.sh        runs build.sh in that environment
build.sh               the build, in stages
lisp/                  driver that cross compiles Maxima with ECL
patches/<project>/     our changes to upstream sources, applied in order
additions/             files shipped in additions.zip that come from neither
                       upstream archive (qepmax, GPL v2)
```

Build output goes to `.build/` (work tree, cached between runs) and `out/`.

## Building

Requires Docker.

```sh
native/docker-build.sh all            # everything, all ABIs -> native/out/
native/docker-build.sh maxima x86_64  # one stage for one ABI
native/docker-build.sh clean
```

`all` produces `native/out/moa-native.zip`:

```
jniLibs/<abi>/libmaxima.so, libgnuplot.so, libqepcad.so
assets/maxima-<version>.zip
assets/additions.zip
assets/maxima-doc/<lang>/index.html   manual: en de es ja pt pt_BR
assets/maxima-doc/figures/
assets/MathJax-<version>/
```

## Using a build in the app

The app build (`app/build.gradle.kts`, `prepare<Variant>NativeBundle`) unpacks
`moa-native.zip` into generated `jniLibs`/`assets` source directories.

* By default it downloads the GitHub Release configured by `nativeTag` and
  `nativeSha256` in `app/build.gradle.kts`, verifies its SHA-256 and caches it
  in `~/.gradle/caches/moa-native/`.
* To use a local build: `./gradlew assembleDebug -Pmoa.nativeDir=<dir>`
  (or put `moa.nativeDir=<dir>` in `~/.gradle/gradle.properties`), where `<dir>`
  contains `moa-native.zip`.

## Publishing a release

1. Push a tag matching `r*`, e.g. `r1`, `r2`; bump the tag number whenever
   anything changes (a component, a patch, the build scripts or the NDK). The
   `native` workflow builds everything and creates a release with
   `moa-native.zip`, its checksum and the upstream source archives.
   (It can also be run manually via `workflow_dispatch` to produce a build
   artifact without publishing a release.)
2. Update `nativeTag` and `nativeSha256` in `app/build.gradle.kts` in the
   `Maxima-on-Android` repository using the values from the release notes, and
   commit.

## How the pieces are built

**ECL** is built twice: for the build machine, and statically for the target
(bundled GMP and Boehm GC, no shared libraries). The target build writes
`target-info.lsp`, which lets the host ECL cross compile Lisp code (ECL ≥ 26).

**Maxima** is configured for the host ECL, then `lisp/cross-build-maxima.lisp`
lets Maxima's own `maxima.system` drive the compilation in dependency order,
but compiles every file for the target (`compile-file :target`) and loads the
source into the host so that macros are available to later files. The objects
are linked into one static program with `c:build-program`. ECL's `sockets`
modules are linked in because `server.lisp` requires them at load time.

**Gnuplot** is a plain autotools cross build with optional dependencies,
plugins, and GUI/interactive terminals disabled for canvas-only use in the app.
The C++ runtime is linked statically.

**The manual** is built from the same Maxima sources with Maxima's own
`build_html.sh` (makeinfo, plus the category pages generated with the host
ECL), one directory per language. Its formulas use the app's local MathJax 4
instead of a CDN, `tex2jax_ignore` is stripped from `<body>` so MathJax
processes Maxima's bare formulas, Texinfo's `skipHtmlTags` override for `<pre>`
is removed so literal `tex()` examples stay untouched, the menu and SRE
accessibility features are disabled for offline WebView use,
`loader.paths.fonts` points at the bundled `mathjax-newcm` font chunks, and
the figures are shared by all languages.

**MathJax** uses `tex-mml-svg.js` together with the TeX/MathML extensions and
UI helpers (`no-dark-mode`, `safe`) from `mathjax/MathJax`, and the dynamic SVG
glyph chunks from `@mathjax/mathjax-newcm-font` (default MathJax 4 font,
offline).

**SACLIB/QEPCAD B** use their own makefiles; `build.sh` passes the NDK
compilers and archiver. Both are compiled with `-fsigned-char` because they
assume signed `char` (arm64's is unsigned). QEPCAD B is compiled with
`-std=gnu++14` (since C++17 removed `register`) and linked with
`-static-libstdc++`.

All binaries depend only on Android system libraries (`libc`, `libm`, `libdl`,
`libz`) and are linked with 16 KB page alignment.

## Patches

* `gnuplot/0001-android-no-setuid.patch`: Gnuplot calls `setuid()` at start;
  Android's seccomp filter kills apps for that (Android 8+). Same fix as Termux.
* `gnuplot/0002-canvas-jsdir-from-env.patch`: the canvas terminal takes its
  JavaScript directory from `$GNUPLOT_JS_DIR`, which the app sets; otherwise it
  would be a path compiled into the binary.
* `saclib/0001-android-sysdep.patch`: adds an Android system-dependent
  configuration using `<fenv.h>` instead of glibc-only `<ieee754.h>`. Its
  `GC()` saves registers with `__builtin_unwind_init()`; bionic mangles
  registers stored by `setjmp()`, and the dummy-register trick of the Linux
  port fails with current compilers (it crashes under GC pressure even on
  Linux/x86_64).
* `qepcad/0001-android-no-readline.patch`: the NDK has no readline; QEPCAD B
  only uses it for terminal input, which the app never provides.
* `qepcad/0002-fix-chained-comparison.patch`: Fix chained comparison in BEGINQEPCAD.c.
