---
name: Build & Push Docker Image
description: Rebuild the private arm64 Open WebUI image and push it to ghcr.io/freshy86/open-webui, tagged with the current branch. Use when the user asks to (re)build the Docker image, publish it to ghcr, ship a new image for the current branch, or asks to check/free Docker disk space (what can be pruned).
---

Build and publish the private arm64 image to `ghcr.io/freshy86/open-webui`,
tagged with the **currently checked-out branch name** (whatever
`git branch --show-current` returns). CI does this automatically for
`main`/`dev`/`v*` tags; for other branches this skill is the way.

## 1. Pre-flight (check, don't assume)

```sh
git branch --show-current                                   # the image tag
free -h | head -2                                           # need ~15 GB RAM
docker buildx version                                       # docker + buildx plugin
grep -A2 credsStore /root/.docker/config.json 2>/dev/null   # expect credsStore: pass
```

### Disk space check (always run before building)

```sh
df -h / | tail -1                                  # need ~15 GB free (cache cap + image)
sudo docker system df                              # quick breakdown
sudo docker builder du 2>/dev/null | tail -2       # cache total + reclaimable
```

- **< 15 GB free → run the cleanup step (section 4) before building.** The
  build cache is already auto-capped at **12 GB** by the LRU GC policy in
  `/etc/docker/daemon.json` (`builder.gc.policy`), so the cache cannot be the
  thing that ate the disk — look at stale images/containers instead.
- **Phantom "Images … 100% reclaimable" row**: `docker system df` may claim
  GBs of reclaimable images while `docker images -a` is empty. That is
  containerd image-store accounting for the last ghcr push's content blobs,
  already inside the build cache total — not extra disk. Verify with
  `sudo du -sh /var/lib/containerd`: if it is roughly the cache size
  (≤ ~13 GB), there is nothing left to free. Cache lives there, not in
  `/var/lib/docker`.
- DNS needs no fix on this machine (OrbStack VM): no systemd-resolved stub
  exists, and `/etc/docker/daemon.json` deliberately has no `dns` key --
  OrbStack's built-in resolver (0.250.250.200) works for builds and
  containers. If resolution ever fails inside a build, check
  `/etc/resolv.conf` and OrbStack itself first.
- This machine is **arm64**; no QEMU emulation is involved for the native build.

## 2. Build

From the repo root. On this machine the full cold build takes **~3 minutes**
([buildx history]: 2m 59s, frontend stage + pip stages genuinely executed;
the 'tens of minutes' figure was the old multipass setup). Run it **in the
background** with the log redirected:

```sh
sudo docker buildx build --platform linux/arm64 --load \
  --build-arg BUILD_HASH=$(git rev-parse --short HEAD) \
  --build-arg BUILD_BRANCH=$(git branch --show-current) \
  --build-arg BUILD_CHANNEL=unknown \
  -t ghcr.io/freshy86/open-webui:$(git branch --show-current) \
  /home/sven/open-webui > /tmp/opencode/docker-build.log 2>&1
```

- **`--load` is required** or the finished image never lands in the local store
  (buildx completes "successfully" without it and the later push fails with
  "manifest unknown").
- Optional build args for variants: `USE_SLIM=true`, `USE_CUDA=true`,
  `USE_OLLAMA=true` (see the Dockerfile header).
- When the background job finishes, confirm success from the **log tail**, then
  verify the image actually exists locally:

```sh
tail -5 /tmp/opencode/docker-build.log
sudo docker images ghcr.io/freshy86/open-webui
```

- Heap OOM inside the frontend stage → the box lost RAM headroom; close other
  heavy processes (dev servers count) and rebuild. This machine is an OrbStack
  VM whose memory is dynamic (16 GiB cap in vmconfig.json); if OOM persists,
  raise `memory_mib` on the host (orb config set memory_mib ...) or grow the
  OrbStack-managed swap.img -- no manual swapfile needed.

## 3. Push

```sh
sudo docker push ghcr.io/freshy86/open-webui:$(git branch --show-current)
```

- **A first-ever push of a new tag may fail once with a transient `denied` —
  just retry the same push.** Retry once before investigating anything else.
- If auth fails persistently, credentials live in a GPG-encrypted `pass` store
  (`docker-credential-pass` + `credsStore: pass` in `/root/.docker/config.json`).
  No plaintext token anywhere. Have the **user** re-login in their own terminal
  (token typed by them, never in chat):

  ```sh
  read -rs TOKEN && echo "$TOKEN" | sudo docker login ghcr.io -u freshy86 --password-stdin
  ```

- The package is **private** — target machines must
  `docker login ghcr.io -u freshy86` (a `read:packages` token suffices) before
  pulling.

## 4. Cleanup (always, right after a successful push — or whenever asked to free Docker disk space)

Free everything that is not needed, while keeping exactly the build cache that
speeds up the next build. Measure before and after:

```sh
df -h / | tail -1
```

Free, in order of value:

```sh
# 1. the local image — ~6 GB, it lives on ghcr now and is not needed locally
sudo docker rmi ghcr.io/freshy86/open-webui:$(git branch --show-current)

# 2. stopped containers and dangling images
sudo docker container prune -f
sudo docker image prune -f

# 3. build cache excess — keeps the 12 GB most-recently-used entries (the
#    warm set) regardless of age, evicts only stale duplicates/excess;
#    same reserve as the daemon GC cap, so this is a no-op unless the
#    cache exceeded the cap between builds
sudo docker builder prune -f --reserved-space=12GB
```

Hard rules:

- **Never a plain `docker builder prune -f`** (no reserve): it wipes the warm
  cache and turns the next build into a ~15+ min cold rebuild. The warm set is
  ~8 GB (frontend stage 3.9 GB, pip venv 2.34 GB, base/apt ~1.5 GB).
- **Never use an age filter** (`--filter until=…`) for cache pruning: it keys
  on last-use time, so after any build gap longer than the filter window it
  deletes the *entire* warm set. Only `--reserved-space` (LRU,
  age-independent) or the daemon GC cap are safe.
- **Never `docker volume prune` or `docker system prune --volumes`** — that can
  delete app data (`backend/data` volumes). Anything beyond the three commands
  above: ask the user first.
- Do not remove the local image until the push has succeeded. If the user wants
  to run the image on this machine, keep it (or re-pull it later) — that is
  ~6 GB by choice, not waste.
- The phantom "Images … 100% reclaimable" row (section 1) is not freed by
  `image prune` and not extra disk to begin with — ignore it; the cache GC cap
  handles cache eviction automatically.

## 5. Report

A small table: step (build / push / cleanup), status (✅/❌), image tag, disk
freed, and the actual error plus fix for anything red. Verify by log content,
`sudo docker images`, and `df -h /`, not by the absence of an error message.

## 6. Do not run the image automatically

This skill ends at build + push + cleanup + report. **Never start the container
as part of this flow** — not locally, not anywhere. Running the image is a
manual step done by the user on target machines (the reference command lives
in the "Run" section of `AGENTS.md`).
