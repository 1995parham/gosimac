# gosimac

<p align="center">
<img alt="gosimac: a new wallpaper whenever you want. A panda on a ladder smooths a picture of a mountain lake onto a giant monitor." src=".github/assets/banner.webp" width="100%">
</p>

[![release](https://img.shields.io/github/v/release/1995parham/gosimac?style=flat-square&logo=github&color=FF6B5E)](https://github.com/1995parham/gosimac/releases/latest)
[![lint](https://img.shields.io/github/actions/workflow/status/1995parham/gosimac/lint.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=lint)](https://github.com/1995parham/gosimac/actions/workflows/lint.yaml)
[![Go version](https://img.shields.io/github/go-mod/go-version/1995parham/gosimac?style=flat-square&logo=go&logoColor=white&color=00ADD8)](go.mod)
[![License: GPL-2.0](https://img.shields.io/badge/license-GPL--2.0-F7A072?style=flat-square)](LICENSE)

Go Si Mac downloads beautiful photos from Bing, Unsplash and Pexels, and can set one as your wallpaper. I wrote it for fun, and to help a friend who is no longer with us.

- 🌄 **Three sources.** The daily pictures of Bing, and any search on Unsplash or Pexels.
- 🖥️ **Every screen and every space.** On macOS, `--set` changes the wallpaper on all of them, not only the one you are looking at.
- 🗂️ **Your own collection.** The pictures stay in one folder, and a picture you already have is not saved twice.
- 📦 **One file.** It runs on macOS, Linux and Windows with nothing else to install.

## Quick start

**1. Install it** with Go, or take the file for your system from the [latest release](https://github.com/1995parham/gosimac/releases/latest).

```bash
go install github.com/1995parham/gosimac@latest
```

**2. Get some pictures.** They go to the `GoSiMac` folder inside your pictures folder; `--path` names another one.

```bash
gosimac bing                      # the latest pictures of Bing
gosimac unsplash -q Tehran -n 10  # ten photos of Tehran
```

**3. Put one on your desktop** (macOS only, for now).

```bash
gosimac bing --set
```

`--set` picks one of the new pictures at random. When nothing new came, it picks from the ones it already had.

## Commands

| Command | Short | What it gets | Its own options |
| --- | --- | --- | --- |
| `gosimac bing` | `b` | the daily pictures of [Bing](https://bing.com) | `--index` of the first picture |
| `gosimac unsplash` | `u` | photos from [Unsplash](https://unsplash.com) | `--query`, `--orientation`, `--size`, `--token` |
| `gosimac pexels` | `p` | photos from [Pexels](https://pexels.com) | `--query`, `--orientation`, `--size` |

Every source takes `--number` (10 by default), `--path` and `--set`. `gosimac <command> --help` lists the values of each option.

To use your own API keys, set `GOSIMAC_UNSPLASH_TOKEN` or `GOSIMAC_PEXELS_API_KEY`.

<details>
<summary><b>Behind a proxy</b></summary>

Some of these sites are blocked in Iran. gosimac uses the usual proxy variables:

```bash
export http_proxy="http://127.0.0.1:1080"
export https_proxy="http://127.0.0.1:1080"
gosimac unsplash -q Tehran -n 10
```

In PowerShell:

```powershell
$env:HTTP_PROXY = "http://127.0.0.1:1080"
$env:HTTPS_PROXY = "http://127.0.0.1:1080"
gosimac unsplash -q Tehran -n 10
```

</details>

<details>
<summary><b>How it sets the wallpaper on macOS</b></summary>

macOS keeps a separate wallpaper for every space, and for every display in a space. gosimac writes them all. On macOS Sonoma and later it rewrites `~/Library/Application Support/com.apple.wallpaper` and restarts `WallpaperAgent`; on older releases it uses `osascript`. On other systems `--set` only says that it is not supported.

</details>

<details>
<summary><b>Add a source</b></summary>

1. Write the source in `internal/<name>/source.go`. It asks its site for a list of `source.Image` (a name and a URL) and gives the list to `source.Download`, which saves the files and sets the wallpaper.
2. Add its command in `internal/cmd/<name>/main.go`, with a `Register` function like the others.
3. Call that `Register` in `internal/cmd/root.go`.

</details>

## License

[GPL-2.0](LICENSE). The illustration in the banner was made with an image model.
