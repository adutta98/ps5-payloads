# PS5 payload source

Two PS5 payloads served straight from `raw.githubusercontent.com`, so a jailbroken console
can fetch them with **no redirect and no gzip** — the form `elfldr`'s HTTP fetch handles
correctly. GitHub Pages and the release-asset CDN both fail it (Pages gzips the `.elf`, and
release assets answer `302`), so the files live in the repo rather than in a release.

| File | Version | Size | sha256 | Built from |
|---|---|---|---|---|
| `payloads/kstuff-14xx.elf` | Kstuff-NG v1.06 | 2,173,752 B | `4774ca67f714d2ea2e26b7cd24f59ea949ecf51ecd3545908e84b903046df002` | `EchoStretch/kstuff-ng` v1.06 release asset, unmodified |
| `payloads/tailscale-0.7.6-fw14.elf` | ps5-tailscale v0.7.6 (14.42 rebuild) | 25,197,184 B | `faa18e636b0f3ea9a4d8c542aa5352ba785bcdcfbdbebd651342a9af7093a461` | `stilton2/ps5-tailscale-fw14` @ `5b44f41`, variant `arreglado` |

## The kstuff file

`kstuff-14xx.elf` is the 14.xx build. The plain `kstuff.elf` in the same upstream release
(2,094,664 B, sha `6dc551d6…`) is **13.60-and-below**, and the built-in Payload Manager
catalogue ships that one under the name `kstuff-ng` — it installs cleanly, verifies cleanly,
and then patches a 14.42 console at the wrong offsets, which takes the console down mid
sequence. Match on the filename, not on the display name.

## The Tailscale file

`holdmysocks/ps5-tailscale` v0.7.6 does not start on 14.42: it was built against an SDK that
predates the firmware (upstream issue #17). `stilton2/ps5-tailscale-fw14` is the rebuild —
SDK master `ca939c8` plus PR #16, because unpatched `getrandom` returns zeros, which drops
direct connections and weakens key material. It publishes no binary, so it was built here
(`docker build -f Containerfile`, then `docker run … bash /build-inside.sh arreglado`, ~6 min)
and the result is **byte-identical to the author's own published `SHA256SUMS`**:

```
faa18e636b0f3ea9a4d8c542aa5352ba785bcdcfbdbebd651342a9af7093a461  tailscale.elf
```

So this file is not a local artifact of unknown origin; it reproduces the fork's checksum.

## Using it

**As a Payload Manager source** (preferred — the manager downloads and verifies the checksum,
and writes `/data/pldmgr/payloads/repo/<id>@<hash>/meta.json` as the provenance record):

1. Settings → **Manage Sources → Add Source** → `https://raw.githubusercontent.com/adutta98/ps5-payloads/main/payloads.json`
2. **Multi-source support must be on**, or the repository silently returns only the official catalogue.
3. Refresh, then install `kstuff-14xx` and `ps5-tailscale-fw14`.

**Directly to the loader**, from a phone browser on the same network:

```
http://<console-ip>:9021/?uri=https%3A%2F%2Fraw.githubusercontent.com%2Fadutta98%2Fps5-payloads%2Fmain%2Fpayloads%2Ftailscale-0.7.6-fw14.elf
```

## Two things worth knowing after installing Tailscale

- Put `docs/tailscale-config.example.json` at `/data/tailscale/config.json`. The status page on
  `:8090` ships with **no password**, and every TCP port the console listens on becomes reachable
  from the tailnet — the ELF loader on `9021` and anonymous FTP included. That config blocks 9021/8084.
- The status page's **Install button replaces this rebuild with the official 0.7.6**, which
  re-breaks 14.42. Re-install from this source if that ever happens.
- In an autoload sequence Tailscale goes **last**, after nanoDNS — it starts a resolver before
  the DNS layer exists otherwise.

## Chain order that goes with these

```
kstuff-14xx  ->  wait 15 s  ->  ShadowMountPlus  ->  wait 5 s  ->  nanoDNS  ->  ps5-tailscale
```