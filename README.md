# ZIP or Folder → APK on Termux

Build a signed, installable APK entirely on an Android phone with Termux. No
Android Studio, no PC, no Gradle wrapper required. The `apk-from` script in
this document accepts a **folder** or a **.zip** and produces a signed `.apk`.

It supports four common inputs:

| Input | What the script does |
| --- | --- |
| Plain Android source folder | `aapt2` → `javac` → `d8` → align → sign |
| `.zip` of a source / decoded / raw folder | extracts it, then applies the matching method |
| `apktool` decoded APK folder (`apktool.yml`) | rebuilds with `apktool` + Termux's `aapt2`, then signs |
| Raw APK contents folder binary `AndroidManifest.xml` + `resources.arsc` | repacks, aligns, signs |

A website folder can also be turned into an APK with the small WebView wrapper
in [section 8](#8-wrap-a-website-folder-in-an-apk).

Tested on Termux (aarch64, Android 16) with OpenJDK 21.0.13, aapt2
2.20-android-16.0.0_r4, d8 9.2.4, apktool 3.0.3, and the API 35 `android.jar`.
The exact commands in this README were run successfully on that setup.

---

## Contents

1. [Quick start](#1-quick-start)
2. [One-time setup](#2-one-time-setup)
3. [Install the builder](#3-install-the-builder)
4. [Usage: folder or ZIP to APK](#4-usage-folder-or-zip-to-apk)
5. [What the script runs](#5-what-the-script-runs)
6. [How input is detected](#6-how-input-is-detected)
7. [Gradle projects](#7-gradle-projects)
8. [Wrap a website folder in an APK](#8-wrap-a-website-folder-in-an-apk)
9. [Install and verify the APK](#9-install-and-verify-the-apk)
10. [Release signing](#10-release-signing)
11. [Troubleshooting](#11-troubleshooting)
12. [Scope and limits](#12-scope-and-limits)

---

## 1. Quick start

```bash
# 1. Packages
pkg update
pkg install -y openjdk-21 aapt2 d8 apksigner zipalign apktool zip unzip termux-tools

# 2. Storage access (once per Termux install, accept the Android prompt)
termux-setup-storage

# 3. Platform jar for source builds (once)
mkdir -p "$HOME/android" "$HOME/.android"
curl -L --fail -o "$HOME/android/android.jar" \
  https://raw.githubusercontent.com/Sable/android-platforms/master/android-35/android.jar
echo 'export ANDROID_JAR="$HOME/android/android.jar"' >> "$HOME/.bashrc"
export ANDROID_JAR="$HOME/android/android.jar"

# 4. Create the builder (full script in section 3)
#    ... copy the apk-from script there ...

# 5. Build
apk-from /path/to/MyApp              # folder
apk-from /path/to/MyApp.zip -o MyApp.apk   # zip
```

The signed APK is written next to your current directory by default. Install it
with `termux-open MyApp.apk` ([section 9](#9-install-and-verify-the-apk)).

---

## 2. One-time setup

### 2.1 Packages

Required:

```bash
pkg update
pkg install -y openjdk-21 aapt2 d8 apksigner zipalign zip unzip
pkg install -y apktool      # only for decoded APK folders
pkg install -y termux-tools # only for termux-open
```

Optional but useful:

```bash
pkg install -y android-tools   # adb, for adb install / logcat
pkg install -y file            # identify binary vs text manifests
```

Check the tools:

```bash
java -version
aapt2 version
d8 --version
apksigner --version
zipalign -h 2>&1 | head -1
apktool --version
```

### 2.2 Storage

Termux cannot read shared storage until storage permission is granted:

```bash
termux-setup-storage
```

After accepting the Android prompt, `~/storage/downloads` points at
`/storage/emulated/0/Download`. Bringing projects into the Termux home
directory avoids most permission and executable-bit problems:

```bash
mkdir -p ~/apkbuild
cp -r /storage/emulated/0/Download/MyApp ~/apkbuild/
cd ~/apkbuild
```

Scripts on shared storage often lose the executable bit or refuse `chmod +x`.
If you keep the builder there, run it as `bash apk-from.sh ...`, or install it
under `$PREFIX/bin` as shown in section 3.

### 2.3 `android.jar` (required for source and WebView builds only)

`javac` and `aapt2 link` need the Android platform stubs. Download the API 35
jar once:

```bash
mkdir -p "$HOME/android"
curl -L --fail -o "$HOME/android/android.jar" \
  https://raw.githubusercontent.com/Sable/android-platforms/master/android-35/android.jar
ls -lh "$HOME/android/android.jar"   # ~27 MB
```

Point the builder at it:

```bash
export ANDROID_JAR="$HOME/android/android.jar"
echo 'export ANDROID_JAR="$HOME/android/android.jar"' >> "$HOME/.bashrc"
```

The mirror above is a copy of the SDK platform jar. If you already have an
Android SDK (on this phone or another machine), use its file instead:

```bash
export ANDROID_JAR=/path/to/sdk/platforms/android-35/android.jar
```

Use the API level matching (or newer than) the attributes your manifest and
resources reference. API 36 is also available in the same mirror:

```text
https://raw.githubusercontent.com/Sable/android-platforms/master/android-36/android.jar
```

Builds from decoded APK folders and raw APK contents do **not** need
`android.jar`; `apktool` and repacking use the resources already inside the
input.

### 2.4 Signing key

The script generates a debug keystore automatically on first run:

```text
$HOME/.android/debug.keystore
store/key password: android
alias:              androiddebugkey
```

That is fine for personal sideloading. For release signing, see
[section 10](#10-release-signing).

---

## 3. Install the builder

Save the following as `$PREFIX/bin/apk-from` (already on `PATH`, writable
without root), then make it executable.

```bash
cat > "$PREFIX/bin/apk-from" <<'SCRIPT'
#!/data/data/com.termux/files/usr/bin/bash
set -euo pipefail

die()  { printf '\033[1;31merror:\033[0m %s\n' "$*" >&2; exit 1; }
log()  { printf '\033[1;32m==>\033[0m %s\n' "$*"; }

usage() {
  cat <<'EOF'
Usage: apk-from <folder | project.zip> [-o out.apk] [--min-api 24]

Builds a signed APK from:
  * a plain Android source folder (AndroidManifest.xml + res/ + java/ or src/)
  * an apktool-decoded APK folder (contains apktool.yml)
  * a folder of raw APK contents (AndroidManifest.xml + resources.arsc)
  * a .zip containing any of the above

Signing uses a debug keystore by default:
  $HOME/.android/debug.keystore  (pass: android, alias: androiddebugkey)
Override with KEYSTORE, KS_PASS, KEY_ALIAS, KEY_PASS env vars.
EOF
}

IN=""
OUT=""
MIN_API="${MIN_API:-24}"

while [ $# -gt 0 ]; do
  case "$1" in
    -o|--out)   [ $# -ge 2 ] || die "--out needs a value"; OUT="$2"; shift 2 ;;
    --min-api)  [ $# -ge 2 ] || die "--min-api needs a value"; MIN_API="$2"; shift 2 ;;
    -h|--help)  usage; exit 0 ;;
    -*)         die "Unknown option: $1 (try --help)" ;;
    *)          [ -z "$IN" ] || die "Only one input allowed"; IN="$1"; shift ;;
  esac
done
[ -n "$IN" ] || { usage; exit 1; }
[ -e "$IN" ] || die "No such file or directory: $IN"

for c in java keytool aapt2 d8 apksigner zipalign zip; do
  command -v "$c" >/dev/null 2>&1 || die "Missing '$c'. Run: pkg install openjdk-21 aapt2 d8 apksigner zipalign apktool zip unzip"
done

ANDROID_JAR="${ANDROID_JAR:-$HOME/android/android.jar}"
KEYSTORE="${KEYSTORE:-$HOME/.android/debug.keystore}"
KS_PASS="${KS_PASS:-android}"
KEY_ALIAS="${KEY_ALIAS:-androiddebugkey}"
KEY_PASS="${KEY_PASS:-android}"

TMP="$(mktemp -d "${TMPDIR:-/tmp}/apk-from.XXXXXX")"
trap 'rm -rf "$TMP"' EXIT
SRC=""

case "$IN" in
  *.zip)
    command -v unzip >/dev/null 2>&1 || die "Missing 'unzip'. Run: pkg install unzip"
    log "Extracting $(basename "$IN")"
    mkdir -p "$TMP/extract"
    unzip -q -o "$IN" -d "$TMP/extract"
    mapfile -t TOP < <(find "$TMP/extract" -mindepth 1 -maxdepth 1)
    if [ "${#TOP[@]}" -eq 1 ] && [ -d "${TOP[0]}" ]; then
      SRC="${TOP[0]}"
    else
      SRC="$TMP/extract"
    fi
    ;;
  *)
    [ -d "$IN" ] || die "Input must be a folder or a .zip: $IN"
    SRC="$IN"
    ;;
esac

if [ ! -f "$SRC/AndroidManifest.xml" ] && [ ! -f "$SRC/apktool.yml" ]; then
  mapfile -t MANIFESTS < <(find "$SRC" -maxdepth 3 \( -name AndroidManifest.xml -o -name apktool.yml \) -print)
  if [ "${#MANIFESTS[@]}" -eq 1 ]; then
    SRC="$(dirname "${MANIFESTS[0]}")"
  fi
fi

[ -d "$SRC" ] || die "Could not find the project root in the input"

if [ -f "$SRC/build.gradle" ] || [ -f "$SRC/build.gradle.kts" ] || \
   [ -f "$SRC/settings.gradle" ] || [ -f "$SRC/settings.gradle.kts" ]; then
  die "Gradle project detected. This builder does not run Gradle/AGP. Use AndroidIDE, or see Method D in README.md."
fi

MODE=""
if [ -f "$SRC/apktool.yml" ]; then
  MODE="apktool"
elif [ -f "$SRC/AndroidManifest.xml" ]; then
  MAGIC="$(od -An -tx1 -N2 "$SRC/AndroidManifest.xml" | tr -d ' \n')"
  if [ "$MAGIC" = "0300" ]; then
    MODE="raw"
  else
    MODE="source"
  fi
else
  die "No apktool.yml or AndroidManifest.xml found in $SRC"
fi

log "Mode: $MODE"

if [ "$MODE" = "source" ]; then
  [ -f "$ANDROID_JAR" ] || die "android.jar not found at $ANDROID_JAR (see README.md setup)"
  [ -d "$SRC/res" ] || die "Source project has no res/ folder"

  WORK="$TMP/build"
  mkdir -p "$WORK/gen" "$WORK/classes" "$WORK/dex"

  log "Compiling resources"
  aapt2 compile --dir "$SRC/res" -o "$WORK/res.zip"

  LINK=(link -o "$WORK/unsigned.apk" -I "$ANDROID_JAR"
        --manifest "$SRC/AndroidManifest.xml" --java "$WORK/gen")
  [ -d "$SRC/assets" ] && LINK+=(-A "$SRC/assets")
  log "Linking resources"
  aapt2 "${LINK[@]}" "$WORK/res.zip"

  SRCDIRS=()
  [ -d "$SRC/java" ] && SRCDIRS+=("$SRC/java")
  [ -d "$SRC/src" ]  && SRCDIRS+=("$SRC/src")
  [ "${#SRCDIRS[@]}" -gt 0 ] || die "No java/ or src/ folder found in $SRC"
  find "${SRCDIRS[@]}" "$WORK/gen" -name '*.java' > "$WORK/sources.txt"
  [ -s "$WORK/sources.txt" ] || die "No .java files found"

  CP="$ANDROID_JAR"
  for j in "$SRC"/libs/*.jar; do [ -f "$j" ] && CP="$CP:$j"; done

  log "Compiling Java (Java 8 bytecode)"
  javac -source 8 -target 8 -Xlint:-options \
        -bootclasspath "$ANDROID_JAR" -classpath "$CP" \
        -d "$WORK/classes" @"$WORK/sources.txt"

  log "Dexing"
  D8_INPUTS=()
  while IFS= read -r -d '' f; do D8_INPUTS+=("$f"); done \
    < <(find "$WORK/classes" -name '*.class' -print0)
  for j in "$SRC"/libs/*.jar; do [ -f "$j" ] && D8_INPUTS+=("$j"); done
  d8 --min-api "$MIN_API" --lib "$ANDROID_JAR" \
     --output "$WORK/dex" "${D8_INPUTS[@]}"

  for dex in "$WORK"/dex/classes*.dex; do
    [ -f "$dex" ] && zip -qj "$WORK/unsigned.apk" "$dex"
  done
  cp "$WORK/unsigned.apk" "$TMP/unsigned.apk"

elif [ "$MODE" = "apktool" ]; then
  command -v apktool >/dev/null 2>&1 || die "Missing 'apktool'. Run: pkg install apktool"
  AV="$(apktool --version 2>/dev/null || true)"
  log "Building decoded APK (apktool ${AV:-unknown})"
  if printf '%s' "$AV" | grep -q '^2\.'; then
    apktool b -f --use-aapt2 -a "$(command -v aapt2)" "$SRC" -o "$TMP/unsigned.apk"
  else
    apktool b -f --aapt "$(command -v aapt2)" "$SRC" -o "$TMP/unsigned.apk"
  fi

elif [ "$MODE" = "raw" ]; then
  [ -f "$SRC/resources.arsc" ] || die "Raw APK folder is missing resources.arsc"
  log "Repacking raw APK contents"
  ( cd "$SRC" && zip -q -r -X "$TMP/unsigned.apk" . \
      -x 'META-INF/*' -n '.arsc:.so' )
fi

[ -f "$TMP/unsigned.apk" ] || die "Build produced no APK"

if [ ! -f "$KEYSTORE" ]; then
  log "Creating debug keystore at $KEYSTORE"
  mkdir -p "$(dirname "$KEYSTORE")"
  keytool -genkeypair -keystore "$KEYSTORE" -storepass "$KS_PASS" \
    -keypass "$KEY_PASS" -alias "$KEY_ALIAS" -keyalg RSA -keysize 2048 \
    -validity 10000 -dname "CN=Android Debug,O=Android,C=US" >/dev/null
fi

if [ -z "$OUT" ]; then
  BASE="$(basename "$(realpath "$IN")")"
  BASE="${BASE%.zip}"
  BASE="${BASE%.apk}"
  OUT="$(pwd)/$BASE.apk"
  [ -e "$OUT" ] && OUT="$(pwd)/$BASE-signed.apk"
fi
mkdir -p "$(dirname "$OUT")"

log "Aligning"
zipalign -p -f 4 "$TMP/unsigned.apk" "$TMP/aligned.apk"

log "Signing"
apksigner sign --ks "$KEYSTORE" --ks-pass "pass:$KS_PASS" \
  --key-pass "pass:$KEY_PASS" --ks-key-alias "$KEY_ALIAS" \
  --out "$OUT" "$TMP/aligned.apk"

log "Verifying"
apksigner verify --verbose "$OUT" | grep -E '^(Verifies|Verified using v[23] scheme)' || true

log "APK ready: $OUT"
SCRIPT

chmod +x "$PREFIX/bin/apk-from"
apk-from --help
```

(`$PREFIX` is `/data/data/com.termux/files/usr`.)

---

## 4. Usage: folder or ZIP to APK

```bash
apk-from <input> [--out output.apk] [--min-api 24]
```

Examples:

```bash
apk-from ~/apkbuild/MyApp                       # → ./MyApp.apk
apk-from ~/apkbuild/MyApp -o ~/MyApp-signed.apk
apk-from ~/storage/downloads/MyApp.zip          # → ./MyApp.apk
apk-from ~/apkbuild/decoded                     # apktool folder
apk-from ~/apkbuild/raw-apk -o ~/patched.apk    # raw contents
```

Options:

| Option / variable | Default | Meaning |
| --- | --- | --- |
| `-o`, `--out FILE` | `./<input-name>.apk` | output path; `-signed.apk` is appended if the name exists |
| `--min-api N` | `24` | `d8` minimum API for source builds |
| `ANDROID_JAR` | `~/android/android.jar` | platform stubs for `javac` / `aapt2 link` |
| `KEYSTORE` | `~/.android/debug.keystore` | signing keystore (auto-created if missing) |
| `KS_PASS` | `android` | keystore password |
| `KEY_ALIAS` | `androiddebugkey` | key alias |
| `KEY_PASS` | `android` | key password |

### 4.1 A source folder

The input must be a **plain Java Android project**, not a Gradle project:

```text
MyApp/
├── AndroidManifest.xml      (text XML, not binary)
├── res/                     (required)
│   ├── layout/
│   └── values/
├── java/                    (or src/, required)
│   └── com/example/myapp/MainActivity.java
├── assets/                  (optional; copied into the APK)
└── libs/                    (optional; *.jar added to classpath and dexed)
```

The manifest must contain a launcher activity and `uses-sdk`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.myapp"
    android:versionCode="1"
    android:versionName="1.0">

    <uses-sdk android:minSdkVersion="24" android:targetSdkVersion="35" />

    <application
        android:label="@string/app_name"
        android:theme="@android:style/Theme.Material.Light">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

Build:

```bash
cd ~/apkbuild
apk-from MyApp -o MyApp.apk
```

The result is zipaligned, signed with the debug key, and verified. Activities
with intent filters must declare `android:exported="true"` on Android 12+.

### 4.2 A `.zip`

The script extracts the archive to a temporary directory, unwraps a single
top-level folder, locates the project root (up to three levels deep), detects
the type, builds, and deletes the temporary copy.

```bash
apk-from ~/storage/downloads/MyApp.zip
apk-from ~/storage/downloads/MyApp-source.zip -o MyApp.apk
```

A zip can contain any of the folder layouts below. A zip that contains only an
already-built `.apk` file is **not** a project; extract the APK instead:

```bash
mkdir -p ~/apkbuild/fromzip
unzip -j ~/storage/downloads/MyApp.zip '*.apk' -d ~/apkbuild/fromzip
```

### 4.3 An apktool-decoded APK folder

If you decompiled an APK with `apktool`, the folder has `apktool.yml`,
`AndroidManifest.xml`, `res/`, and possibly `smali*/`:

```bash
# Resource/manifest-only changes: keep the original dex untouched
apktool d -f --no-src -o ~/apkbuild/decoded original.apk

# ...edit files in ~/apkbuild/decoded...

apk-from ~/apkbuild/decoded -o patched.apk
```

Using `--no-src` keeps the original `classes*.dex`, which is the stable choice
when you are not editing Java/smali. If you *do* edit smali, decode without
`--no-src`; `apktool` will re-encode the dex, which is slower and can rarely
upset newer ART verifiers.

The script handles both apktool command-line generations:

- apktool **2.x**: `apktool b --use-aapt2 -a "$(command -v aapt2)"`
- apktool **3.x**: `apktool b --aapt "$(command -v aapt2)"`

Pointing `apktool` at Termux's native `aapt2` is required on aarch64; the
binary bundled inside apktool may be x86-64 and fail with `ELF: not found`.

### 4.4 A raw APK contents folder

If a folder is an unzipped APK (`AndroidManifest.xml` is binary,
`resources.arsc` and `classes*.dex` are present), the script repacks it. This
works only when the binary manifest, resources, and dex files are unchanged:

```bash
mkdir -p ~/apkbuild/raw-apk
unzip -q original.apk -d ~/apkbuild/raw-apk
rm -rf ~/apkbuild/raw-apk/META-INF    # drop old signatures

# replace/add assets, images referenced by name, etc., but do not edit
# AndroidManifest.xml or res/ binaries in this mode

apk-from ~/apkbuild/raw-apk -o rebuilt.apk
```

The repack stores `resources.arsc` and `.so` files uncompressed (`zip -n`), so
`zipalign -p 4` can align them for Android 11+. `META-INF/` is excluded because
it holds the old signature; `apksigner` creates a new one. If the app depends on
`META-INF/services` entries, use apktool mode so those files are preserved.

To **edit** a binary manifest or resources, use `apktool d` and method 4.3
instead (or a dedicated APK/resource editor), not this repack shortcut.

### 4.5 A website folder

See [section 8](#8-wrap-a-website-folder-in-an-apk) for the wrapper files, then
build it like any source folder:

```bash
apk-from ~/apkbuild/WebApp -o WebApp.apk
```

---

## 5. What the script runs

These are the same steps the script performs. They are useful for debugging a
failure manually or for customizing the build.

### 5.1 Source folder

```bash
ANDROID_JAR="$HOME/android/android.jar"
mkdir -p build/gen build/classes build/dex

aapt2 compile --dir res -o build/res.zip

aapt2 link -o build/unsigned.apk \
  -I "$ANDROID_JAR" \
  --manifest AndroidManifest.xml \
  --java build/gen \
  -A assets \
  build/res.zip

find java build/gen -name '*.java' > build/sources.txt

javac -source 8 -target 8 -Xlint:-options \
  -bootclasspath "$ANDROID_JAR" \
  -classpath "$ANDROID_JAR" \
  -d build/classes @build/sources.txt

find build/classes -name '*.class' > build/classes.txt

d8 --min-api 24 --lib "$ANDROID_JAR" \
  --output build/dex $(cat build/classes.txt)

zip -qj build/unsigned.apk build/dex/classes.dex

zipalign -p -f 4 build/unsigned.apk build/aligned.apk

apksigner sign \
  --ks "$HOME/.android/debug.keystore" \
  --ks-pass pass:android \
  --key-pass pass:android \
  --ks-key-alias androiddebugkey \
  --out MyApp.apk build/aligned.apk

apksigner verify --verbose MyApp.apk
```

Notes:

- `-A assets` is omitted if there is no `assets/` directory.
- Java is compiled to Java 8 bytecode because Termux's `d8` is reliable with
  class-file version 52. Do not compile app sources with Java 17/21 targets.
- Sign **after** zipalign. Signing modifies the archive, so re-aligning or
  re-zipping a signed APK breaks the signature.
- `d8` may emit `classes2.dex`, `classes3.dex`, etc.; the script adds all of
  them.

### 5.2 apktool folder

```bash
apktool d -f --no-src -o decoded original.apk     # optional decode step

apktool b -f --aapt "$(command -v aapt2)" decoded -o unsigned.apk   # apktool 3.x

# apktool 2.x instead:
# apktool b -f --use-aapt2 -a "$(command -v aapt2)" decoded -o unsigned.apk

zipalign -p -f 4 unsigned.apk aligned.apk

apksigner sign --ks "$HOME/.android/debug.keystore" \
  --ks-pass pass:android --key-pass pass:android \
  --ks-key-alias androiddebugkey --out patched.apk aligned.apk
```

### 5.3 Raw APK contents

```bash
cd raw-apk
zip -q -r -X ../unsigned.apk . -x 'META-INF/*' -n '.arsc:.so'
cd ..
zipalign -p -f 4 unsigned.apk aligned.apk

apksigner sign --ks "$HOME/.android/debug.keystore" \
  --ks-pass pass:android --key-pass pass:android \
  --ks-key-alias androiddebugkey --out rebuilt.apk aligned.apk
```

---

## 6. How input is detected

The builder makes these checks in order:

1. `.zip` extension → extract to a temp directory. A single top-level folder is
   treated as the project root. Otherwise, the script searches up to three
   levels deep for a unique `AndroidManifest.xml` or `apktool.yml` and uses its
   directory.
2. `build.gradle`, `build.gradle.kts`, `settings.gradle`, or
   `settings.gradle.kts` at the root → stop with a Gradle message (section 7).
3. `apktool.yml` present → **apktool mode**.
4. `AndroidManifest.xml` starts with bytes `03 00` → **raw mode** (binary XML).
5. `AndroidManifest.xml` starts with text (for example `<?xml`) → **source
   mode**.
6. Nothing matches → error describing what is missing.

The binary-manifest check is exactly:

```bash
od -An -tx1 -N2 AndroidManifest.xml | tr -d ' \n'   # binary → 0300
```

---

## 7. Gradle projects

Projects with `build.gradle` / `settings.gradle` (the normal Android Studio
layout) need Gradle and the Android SDK. This Termux-native pipeline
intentionally does **not** ship Gradle or AGP. Options:

1. **AndroidIDE** (Android app) — open the project, let it install the SDK, and
   build `assembleDebug` on-device.
2. **proot-distro + Android SDK** — a full Linux userland:

   ```bash
   pkg install proot-distro
   proot-distro install ubuntu
   proot-distro login ubuntu
   # inside Ubuntu: install a JDK, Android command-line tools,
   # platform + build-tools, set ANDROID_HOME, then:
   ./gradlew assembleDebug
   ```

3. **Port a tiny app to the plain layout** — only practical when the app has no
   Gradle dependencies, no Kotlin, no Compose, and no NDK code. Copy the
   manifest/resources/Java sources into the layout from section 4.1 and remove
   Gradle-only constructs.

The `apk-from` script is best for small pure-Java apps, patched APKs, and
WebView wrappers. It is not a replacement for a full Gradle build system.

---

## 8. Wrap a website folder in an APK

A folder containing `index.html` can become a standalone offline APK with a
`WebView`. Create this minimal project:

```bash
mkdir -p ~/apkbuild/WebApp/res/values
mkdir -p ~/apkbuild/WebApp/java/com/example/webapp
mkdir -p ~/apkbuild/WebApp/assets

# Copy the site into assets (index.html must exist there)
cp -r /path/to/website/. ~/apkbuild/WebApp/assets/
```

`~/apkbuild/WebApp/AndroidManifest.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.webapp"
    android:versionCode="1"
    android:versionName="1.0">

    <uses-sdk android:minSdkVersion="24" android:targetSdkVersion="35" />
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:label="@string/app_name"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|keyboardHidden">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

`~/apkbuild/WebApp/res/values/strings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">My Web App</string>
</resources>
```

`~/apkbuild/WebApp/java/com/example/webapp/MainActivity.java`:

```java
package com.example.webapp;

import android.app.Activity;
import android.os.Bundle;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;

public class MainActivity extends Activity {
    private WebView web;

    @Override
    protected void onCreate(Bundle state) {
        super.onCreate(state);
        web = new WebView(this);
        WebSettings s = web.getSettings();
        s.setJavaScriptEnabled(true);
        s.setDomStorageEnabled(true);
        s.setAllowFileAccess(true);
        web.setWebViewClient(new WebViewClient());
        web.loadUrl("file:///android_asset/index.html");
        setContentView(web);
    }

    @Override
    public void onBackPressed() {
        if (web.canGoBack()) {
            web.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
```

Build:

```bash
apk-from ~/apkbuild/WebApp -o WebApp.apk
```

Notes:

- Use relative paths inside the site (`src="app.js"`), not absolute filesystem
  paths or `file:///sdcard/...`.
- The `INTERNET` permission allows remote APIs. Plain `http://` requests are
  blocked by default on Android 9+; use HTTPS or add
  `android:usesCleartextTraffic="true"` to `<application>` for local testing.
- CORS restrictions apply to `file://` pages. For a production web app, use an
  HTTPS URL or `WebViewAssetLoader` from `androidx.webkit` (that requires a
  dependency jar/Gradle build).
- The app is fully offline if the site and its assets are self-contained.

---

## 9. Install and verify the APK

Verify the signature and metadata:

```bash
apksigner verify --verbose --print-certs MyApp.apk
aapt dump badging MyApp.apk | head -3
```

Install:

```bash
termux-open MyApp.apk            # opens Android's package installer
```

If Android says installing unknown apps is blocked:
**Settings → Apps → Termux → Install unknown apps → Allow**. The same applies
to the file manager used to tap the APK.

With adb (USB or wireless debugging):

```bash
pkg install android-tools
adb install -r MyApp.apk
adb logcat | grep -iE 'AndroidRuntime|com.example.myapp'
```

To install from shared storage, copy it out first:

```bash
cp MyApp.apk /storage/emulated/0/Download/
```

---

## 10. Release signing

Create a release keystore once and keep it safe; every future update must be
signed with the same key:

```bash
mkdir -p ~/keys
keytool -genkeypair -v \
  -keystore ~/keys/release.keystore \
  -alias release \
  -keyalg RSA -keysize 4096 \
  -validity 10000
```

Build with it:

```bash
KEYSTORE="$HOME/keys/release.keystore" \
KS_PASS='your-store-password' \
KEY_ALIAS='release' \
KEY_PASS='your-key-password' \
apk-from ~/apkbuild/MyApp -o ~/MyApp-release.apk
```

`apksigner` automatically selects v1/v2/v3 signature schemes based on the APK's
minimum SDK. For `minSdkVersion` 24+ you will normally see v2 and v3. Verify:

```bash
apksigner verify --verbose --print-certs MyApp-release.apk
```

A debug-signed APK is fine for sideloading on your own device. It cannot be
uploaded to Google Play, and switching to a different key requires uninstalling
the old app (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`).

---

## 11. Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `Missing 'aapt2'` (or `d8`, `apksigner`, `zipalign`, `zip`) | Install the package set from section 2.1. |
| `android.jar not found at ...` | Source builds only. Download it (2.3) or export `ANDROID_JAR`. |
| `failed to load include path` / `error loading android.jar` | The jar is truncated or wrong. Re-download; it should be about 27 MB. |
| `No resource identifier found for attribute ...` | An attribute from a newer API than the jar. Use `android-35`/`android-36`, or remove the attribute. |
| `package R does not exist` | Resource linking failed earlier; scroll up for the first `aapt2` error. |
| `package com.example... does not exist` at `javac` | Source tree is not under `java/` or `src/`, or a dependency jar is missing from `libs/`. |
| `Unsupported class file major version` from `d8` | A prebuilt jar was compiled for Java 17/21. Rebuild that library for Java 8/11, or use a Gradle build. The script itself compiles app sources to Java 8. |
| `No java/ or src/ folder found` | The project is not in the expected plain layout. See 4.1. |
| `Source project has no res/ folder` | Add at least `res/values/strings.xml`; `aapt2` needs a resource directory. |
| `Gradle project detected` | Build with AndroidIDE/proot (section 7). |
| `Unrecognized option: --use-aapt2` | apktool 3.x renames the flag to `--aapt`. The script auto-detects; if building manually, use `--aapt "$(command -v aapt2)"`. |
| `apktool` says `could not exec ... ELF` | It is trying to run its bundled x86-64 `aapt2`. Pass Termux's `aapt2` explicitly (`--aapt` or `-a`). |
| App installs via apktool but freezes/black-screens | Re-decode with `--no-src` if you did not edit smali; rebuilding untouched dex can confuse newer ART versions. |
| `INSTALL_PARSE_FAILED_NO_CERTIFICATES` or “problem parsing the package” | Always `zipalign` then `apksigner sign`; do not modify the APK after signing. Verify with `apksigner verify`. |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The installed app uses a different signing key. Uninstall it, then install the new APK. |
| `Permission denied` running the script from Download | Shared storage may not honor `chmod +x`. Run `bash apk-from.sh ...` or install to `$PREFIX/bin`. |
| App has no launcher icon | Add `android:icon="@mipmap/ic_launcher"` and provide the mipmap PNGs in `res/`; the build works without one but shows the default icon. |
| `App not installed` on Android 14+ | Check `uses-sdk`; very old `targetSdkVersion` values can be refused by the installer. Use target 34/35. |
| ZIP build says “Could not find the project root” | The archive has multiple top-level folders or a manifest deeper than three levels. Extract it, `cd` into the real project root, and pass that folder. |
| Raw folder repack installs but crashes | Editing binary `AndroidManifest.xml`/`resources.arsc` is not supported by repacking; decode with `apktool` instead. |
| APK contains stale signature files | Sign the aligned unsigned APK from a clean build; never zip over an existing signed APK. `apk-from` always starts from the temporary unsigned build. |

---

## 12. Scope and limits

What this README covers:

- Pure Java Android source projects with XML resources.
- `apktool` decoded APKs and resource/manifest patches.
- Raw APK content repacking when binaries are untouched.
- Static website folders wrapped in a `WebView`.
- Debug and custom-key signing, zipalignment, and verification, fully offline
  after the initial package and `android.jar` downloads.

What it does not cover:

- Gradle/AGP projects, Kotlin sources, Jetpack Compose, AndroidX dependencies
  that are not provided as `libs/*.jar`, NDK/native builds, AAB output, or Play
  Store publishing. Use AndroidIDE or a full SDK/Gradle setup for those.
- Building on non-Termux Linux: the commands are standard Android build-tools
  and will mostly work, but paths such as `$PREFIX/bin` are Termux-specific.

A folder or zip only becomes a *working* app if it contains a valid Android
project (or a site wrapped as in section 8). Packaging unrelated files produces
an APK that installs but has nothing to run.
