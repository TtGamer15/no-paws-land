# How to put out a new version

This is the checklist for getting a build of No Paw's Land onto SideQuest. SideQuest reads the game file straight from this repo's **Releases**, so a new release here = an update on SideQuest.

## Before you release

1. Build the Quest game file (`.apk`) in Unity.
2. Make sure the **Bundle Version Code** in Unity is **higher** than last time (1, 2, 3, ...). SideQuest and the Quest use it to know the file is newer.
3. Set the **Version** in Unity to match the release (for example `0.2.0`).
4. Test it on your Quest by dragging the `.apk` onto the SideQuest app on your PC.

## Make the release

1. On this repo, go to **Releases → Draft a new release**.
2. **Tag:** `v` + the version, for example `v0.2.0`.
3. **Title:** something like `v0.2.0: Be the Monster`.
4. **Notes:** what's new (copy them into `CHANGELOG.md` too).
5. Drag the `.apk` into the files box. Name it like `NoPawsLand-v0.2.0.apk`.
6. Beta build only for testers? Tick **Set as a pre-release**.
7. Click **Publish release**.

SideQuest picks up the new file from the link on the listing. After the first approval, updates go live without waiting.

Publishing also posts the release in the Discord's **#game-updates** channel by itself, with the notes and a download link. Betas get a 🧪 beta post. (This needs the `DISCORD_WEBHOOK` secret; the setup is at the top of `.github/workflows/discord-release.yml`.)

## Don't

- Don't upload a fake or empty `.apk` just to fill the listing.
- Don't put passwords, keys, server secrets (Photon, EOS, the shop) or the Discord webhook link in this repo. It's public. Secrets go in **Settings → Secrets and variables → Actions**.
