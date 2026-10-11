This page takes you through the whole path once: from nothing to a distro called **My Distro** booting in a virtual machine. It uses the GitHub Actions route, so you don't need Linux. Every step links to a page with more detail.

Allow about an hour. Most of that is waiting for GitHub to build.

## What you need

- A **GitHub account** (free).
- **git** and **Python 3.11 or newer** on your computer. Windows, macOS and Linux all work. Python is needed for one step, which creates the reference files the tests compare against. If you'd rather not install anything, open your fork in a [GitHub Codespace](https://docs.github.com/en/codespaces) instead and run the same commands there, skipping `git clone`.
- A **wallpaper**: a PNG of at least 1280×720 (1920×1080 is a good size) with one strong colour, such as green grass, blue sky or an orange sunset. See [why the colour matters](Writing-a-Spec#images).
- A **logo**: a square PNG of exactly 128, 256 or 512 pixels. A transparent background looks best.
- To try the result: **VirtualBox**, or a **USB stick of 8 GB or more** that you don't mind erasing.

## 1. Fork the repository

1. Open [github.com/Eric-Ness/linuxlive](https://github.com/Eric-Ness/linuxlive) and click **Fork**, then **Create fork**. Keep it public: GitHub's build machines are free for public repositories.
2. In your fork, open the **Actions** tab. GitHub turns workflows off in new forks, so click **I understand my workflows, go ahead and enable them**.

## 2. Get the code onto your computer

Replace `YOUR-NAME` with your GitHub user name.

```bash
git clone https://github.com/YOUR-NAME/linuxlive.git
cd linuxlive
python -m venv .venv
. .venv/bin/activate                 # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
```

If PowerShell refuses to run `Activate.ps1`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and try again. On some systems the command is `python3` instead of `python`.

## 3. Add your art

Create a folder for your images and copy them in, named exactly like this:

```
examples/assets/mydistro/wallpaper.png
examples/assets/mydistro/logo.png
```

## 4. Write the spec

Create `examples/mydistro.yaml`:

```yaml
schema_version: 1
name: My Distro
version: "0.1"
base: ubuntu
desktop: cinnamon
apps:
  - firefox
  - libreoffice
  - vlc
branding:
  wallpaper: assets/mydistro/wallpaper.png
  logo: assets/mydistro/logo.png
  accent_color: "#2e7d32"
```

Keep the quotes around `"0.1"` and `"#2e7d32"`. Without them YAML reads the version as a number and treats everything after `#` as a comment, and the spec is rejected. [[Writing a Spec]] lists every option: `base` can be `ubuntu` or `fedora`, `desktop` can be `gnome`, `kde` or `cinnamon`, and there are 20 apps to choose from.

Check it:

```bash
python -m linuxlive validate examples/mydistro.yaml
```

A good spec prints one line, for example `examples/mydistro.yaml: valid (My Distro 0.1, ubuntu, cinnamon, 3 apps)`. A bad one lists every problem it found.

## 5. Create the reference files

The test suite compares what the compiler writes for each example with a saved copy in `tests/golden/`. Your new example has no saved copy yet, so create one:

```bash
LINUXLIVE_UPDATE_GOLDEN=1 python -m pytest tests/test_compiler.py
python -m pytest
```

In Windows PowerShell, set the variable first, then run the tests and clear it again:

```powershell
$env:LINUXLIVE_UPDATE_GOLDEN = "1"; python -m pytest tests/test_compiler.py; Remove-Item Env:LINUXLIVE_UPDATE_GOLDEN
python -m pytest
```

The second `python -m pytest` should finish with every test passed. If you skip this step, the first job on GitHub fails and nothing gets built.

## 6. Tell the workflow to build it

Open `.github/workflows/spike.yml` and find the list under `matrix:` → `include:`. Add a line for your distro. `example` is your spec's file name without `.yaml`, and `base` repeats the spec's base:

```yaml
        include:
          - {example: testos-ubuntu, base: ubuntu}
          - {example: testos-fedora, base: fedora}
          - {example: lawndarts-ubuntu, base: ubuntu}
          - {example: lawndarts-fedora, base: fedora}
          - {example: mydistro, base: ubuntu}
```

You can delete the other four lines so only your distro is built. That makes a run quicker to finish, and the tests still check the other examples.

## 7. Push

```bash
git add examples tests/golden .github/workflows/spike.yml
git commit -m "Add My Distro"
git push
```

The push starts a run. Open the **Actions** tab to watch it: first a `unit` job (tests, a minute or two), then one `build (mydistro)` job that builds the image, makes the ISO, boots it five ways and checks the result. The build job takes roughly 15 to 40 minutes; Fedora takes longer than Ubuntu.

## 8. Download the ISO

A push only keeps the test results, not the ISO, which is several gigabytes. To get the ISO, start a run by hand. You don't have to wait for the run your push started: only one run per branch goes at a time, so the new one cancels it and builds the same code.

1. **Actions** → **spike** (left column) → **Run workflow**.
2. Tick **Upload the ISOs as artifacts (kept for one day)**. This is the `keep_iso` option.
3. Click **Run workflow** and wait for it to finish.
4. Open the finished run and scroll to **Artifacts**. Download **iso-mydistro**. It's a zip with `mydistro.iso` and `mydistro.iso.sha256` inside. You must be signed in to GitHub to download it, and it is deleted after one day.

## 9. Try it

Unzip the download, check the checksum, and boot it in VirtualBox or from a USB stick. [[Testing and Booting]] has every step. The menu that appears first says **Try My Distro 0.1**. After a minute or so you should see your wallpaper, with Firefox, LibreOffice and VLC in the menu.

## Changing it later

Edit the spec or the images, then repeat steps 5, 7 and 8. Changing the art changes the reference files too, so always re-run step 5 before you push. Change `version` when you share a new build, so people can tell builds apart.

## If something goes wrong

- **The `unit` job fails**: open it and read the failing test. The usual cause is a missing or stale step 5. Run it again, commit `tests/golden`, and push.
- **The build job fails at "Verify"**: some check on the booted system failed. The log names it. If it says the wallpaper hue covers too little of the screenshot, or that the screenshot check needs a PNG wallpaper, your wallpaper needs a stronger colour or must be saved as PNG. See [the image rules](Writing-a-Spec#images).
- **The build job fails earlier**: open the failing step's log. Then search the [issues](https://github.com/Eric-Ness/linuxlive/issues) or open one, and paste your spec.

To build on your own Linux machine instead, see [[Building Locally]].
