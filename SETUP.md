# Building a Ghostgram IPA on GitHub Actions

The workflow is `.github/workflows/ghostgram-build.yml` ("Ghostgram IPA (fake-signed)"). It only runs when you start it by hand. The upstream `.github/workflows/build.yml` is Telegram's own CI, which targets `master` on macos-13. It has nothing to do with this workflow.

## What you do

1. **Fork** `ichmagmaus111/ghostgram` to your account (`efigueras`) and push this branch to the fork. On the fork, go to **Actions** and enable workflows, which GitHub turns off on new forks.
2. **Add two repository secrets** under Settings → Secrets and variables → Actions → New repository secret:
   - `GG_API_ID`: your api_id from <https://my.telegram.org> → API development tools (digits only).
   - `GG_API_HASH`: the api_hash from the same page.
3. **Run it** from Actions → "Ghostgram IPA (fake-signed)" → Run workflow. Pick the branch that has the workflow file.
4. **Download the result**: on the finished run's page, under Artifacts, get **Ghostgram-ipa**. It's a zip with `Ghostgram.ipa` inside, and it's kept for 14 days. If the run failed, the **gg-build-release-log** artifact has the full build log.
5. Install `Ghostgram.ipa` with AltKeeper, the same way as your other sideloaded IPAs.

## Fake signing: why it's done this way

You have no Apple distribution certificate or profiles for Ghostgram, and you don't need them here. The workflow uses the self-signed identity and provisioning profiles that Telegram ships in `build-system/fake-codesigning/` (team `C67CF9S4VU`, bundle id `ph.telegra.Telegraph` plus its extensions). That's why the configuration uses `bundle_id: ph.telegra.Telegraph`: Make.py only uses a profile whose `application-identifier` is `<team_id>.<bundle_id>[.<extension>]`.

The IPA therefore comes out **fake-signed**. The bundle is complete and correctly laid out, but no device accepts its signature. AltKeeper re-signs the app and its extensions with your own Apple ID at install time, which is the normal path for any sideloaded IPA. It may also rewrite the bundle id and app groups.

There's one extra step on the runner. The fake profiles **expired on 2026-10-30**, and rules_apple refuses to build with an expired profile. The workflow re-dates its *copies* in `build-system/ghostgram-codesigning/` to one year from the run date and re-signs them with the same self-signed certificate. The committed `fake-codesigning/` files are left alone. This doesn't affect the device, since AltKeeper replaces the profiles anyway.

Telegram's own iCloud, Apple Pay, CarPlay, push and Siri entitlements are in the profile. Under a sideloading Apple ID most of them won't be granted, so expect no push notifications. iCloud and Siri are already off in the configuration.

## Known risks

- **Runner size.** The standard `xcode-27` runner has 3 cores, 7 GB of RAM and about 14 GB of free disk. A full Telegram Bazel release build is far heavier than that:
  - **Out of memory**: Swift whole-module compiles of TelegramUI and TelegramCore and the final links can exceed 7 GB, and the runner kills the compiler.
  - **Out of disk**: the sources with submodules, Bazel's output tree, the disk cache, and downloads such as the 562 MB Lean release add up fast. The workflow deletes the Xcodes it doesn't use first, to make room.
  - **Time cap**: the job stops at 355 minutes, and the build step at 310, leaving time to save the cache. A cold build on 3 cores may well not finish in one run.
- **Retries add up.** The Bazel disk cache (`~/telegram-bazel-cache`) is restored at the start of every run and saved at the end, **even when the build failed or timed out**. Each new run of the same commit picks up where the last one stopped. If a run times out, just run it again. Runs on a new commit start from the newest saved cache, which still saves most of the work.
  - GitHub keeps at most **10 GB of cache per repository** and evicts the oldest entries. A full Telegram cache may be bigger than that, and then saving fails or keeps only part of the progress. Watch the "Save Bazel disk cache" step.
  - Bazel's downloaded external repositories are not in that cache, so each run downloads them again.
- **Larger runners.** If the standard runner keeps failing on OOM or disk space, a GitHub larger runner (paid, e.g. a macOS large or xlarge image) is the fix. Change `runs-on:` to that runner's label.
- **Runner image.** The workflow selects `/Applications/Xcode_27.1.app`, the version in `versions.json`. If the image ever drops 27.1, the "Select Xcode" step fails and lists the Xcodes that are installed.
