The repository's workflow, `.github/workflows/spike.yml`, builds every example distro, boots each one in QEMU five ways, and checks the result against its spec. In your own fork it does the same for your distro, on GitHub's machines. You need no Linux, and it is free in a public repository.

[[Getting Started]] walks through this once with an example. This page is the reference.

## Set up your fork

1. Fork [Eric-Ness/linuxlive](https://github.com/Eric-Ness/linuxlive). Keep the fork **public**: GitHub-hosted runners cost nothing for public repositories, and public repositories also get faster runners.
2. Open the fork's **Actions** tab and click **I understand my workflows, go ahead and enable them**. Forks start with workflows turned off.
3. Clone the fork and install the Python requirements, as in [[Getting Started]] step 2. You need them for one command below.

A fork of a public repository can't be made private. If you need a private copy, create a new private repository and push the code to it instead. Workflows there use your account's included Actions minutes; GitHub Free includes 2,000 a month. A build job takes about 15 to 40 minutes, and each example is a separate job.

## Add your distro

A distro in CI is four things:

| What | Where |
| --- | --- |
| The spec | `examples/<name>.yaml` |
| Its art | anywhere under `examples/`, by convention `examples/assets/<name>/` |
| The compiler's reference output | `tests/golden/<name>/`, made by the command below |
| A build entry | one line in the matrix in `.github/workflows/spike.yml` |

### The reference output

The `unit` job runs the test suite, and one test compares the compiler's output for every `examples/*.yaml` with a saved copy in `tests/golden/`. A new or changed example fails that test until you save its output:

```bash
LINUXLIVE_UPDATE_GOLDEN=1 python -m pytest tests/test_compiler.py
python -m pytest
```

In Windows PowerShell:

```powershell
$env:LINUXLIVE_UPDATE_GOLDEN = "1"; python -m pytest tests/test_compiler.py; Remove-Item Env:LINUXLIVE_UPDATE_GOLDEN
python -m pytest
```

Do this again **every time you change the spec or the art**, and commit `tests/golden/` with your change. If `unit` fails, no distro is built.

### The build entry

Build jobs come from the `matrix:` → `include:` list, one line per distro. `example` is the spec's file name without `.yaml`, and `base` must match the spec's `base`:

```yaml
    strategy:
      fail-fast: false
      matrix:
        include:
          - {example: mydistro, base: ubuntu}
```

Every spec in `examples/` is compiled and tested by `unit`, but only the distros listed here are built and booted. Delete the lines for the project's examples if you only want yours; the runs finish sooner.

### The wallpaper

CI checks that your wallpaper really shows on the booted desktop, by finding its main colour in screenshots. For that the wallpaper must be a **PNG** (8-bit, non-interlaced) with one dominant colour; see [Writing a Spec: Images](Writing-a-Spec#images). A JPEG builds and boots, but fails the "Verify" step.

## What a run does

A push to `main` starts a run, unless it only changes `README.md`, `GATES.md` or `NOTES.md`. You can also start one by hand (see below). A new run on the same branch **cancels** one still in progress, so don't push while you wait for an ISO.

**`unit`** (a minute or two): runs the tests, checks the shell scripts with shellcheck, and compiles every example.

**`build (<example>)`**, one per matrix line, in parallel, after `unit` passes:

1. **Compile spec**: `python -m linuxlive compile` writes the build context.
2. **Build image**: `podman build` installs the base system, desktop and kernel.
3. **Assemble ISO**: `scripts/assemble-iso.sh` installs the Flatpak apps and writes the hybrid ISO.
4. **Inspect ISO**: `python -m linuxlive inspect-iso` records its boot structures.
5. **Boot tests**: `scripts/boottest.py` boots the ISO in QEMU in five modes, using KVM. The first mode waits for the desktop and takes screenshots. If the first boot never reaches the running system, the other four are skipped.
6. **Verify**: `python -m linuxlive verify-results` checks the results against the spec. The ISO must have both boot catalogs, the USB partition tables and the boot files. Every boot must reach the running system with the right firmware, Secure Boot on only in the Secure Boot mode, and your distro's name. The desktop must start with the right desktop shell, name, id, version and boot splash, your Flatpak apps must be installed, and your wallpaper's colour must be on screen.

| Mode | Firmware | Started from |
| --- | --- | --- |
| `uefi-usb` | UEFI | USB stick (this boot also checks the desktop) |
| `uefi-sb-cd` | UEFI with Secure Boot on | DVD |
| `uefi-cd` | UEFI | DVD |
| `bios-cd` | BIOS | DVD |
| `bios-usb` | BIOS | USB stick |

## Get the ISO

A push keeps only the test results, not the multi-gigabyte ISO. To get one:

1. **Actions** → **spike** → **Run workflow**, on branch `main`.
2. Tick **Upload the ISOs as artifacts (kept for one day)**, the `keep_iso` input.
3. Run it, and wait for the build job to finish.
4. In the finished run, under **Artifacts**, download `iso-<example>`. It's a zip holding `<example>.iso` and `<example>.iso.sha256`.

Artifacts can only be downloaded while signed in to GitHub, and `iso-*` artifacts are deleted after **one day**. Save the ISO somewhere of your own if you want to keep it. GitHub releases are no help here: a release file must be under 2 GiB, and the example ISOs are 2.7 to 4.5 GiB. Then follow [[Testing and Booting]].

## Read the results

Every run uploads these artifacts, whether it passed or not:

| Artifact | Kept | Contents |
| --- | --- | --- |
| `unit-summary` | your repository's default (90 days unless changed) | test counts and the list of compiled examples |
| `results-<example>` | 14 days | `meta.json` (commit and base), `iso.json` (the inspect report), and for each boot mode `modes/<mode>/`: `result.json`, the serial console log and, for `uefi-usb`, screenshots of the desktop |
| `iso-<example>` | 1 day | the ISO and its checksum (only with `keep_iso`) |

The screenshots in `results-<example>/modes/uefi-usb/` are the quickest way to see your distro without booting it.

You can run the verifier on your own computer, on any OS, against a downloaded results artifact. Unzip it and point `--results` at the folder:

```bash
python -m linuxlive verify-results --spec examples/mydistro.yaml --results results-mydistro
```

It prints a `PASS` or `FAIL` line for each check (about 45 of them) and ends with `VERIFY OK` when all pass. Add `--check iso,boot` to skip the desktop checks, or `--expect-commit <sha>` to confirm the results come from a particular commit.

## Keep your fork up to date

On your fork's main page, click **Sync fork** to bring in new versions of linuxlive. If GitHub reports a conflict, it is almost always the matrix in `spike.yml`: keep the project's version of the file and add your line again. After syncing, regenerate the reference output (above), since compiler changes alter it, and push.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `unit` fails in `test_examples_match_golden_output[<name>]` | Regenerate the reference output and commit `tests/golden/`. |
| `unit` fails in another test | Something in the spec or the code is wrong; run `python -m pytest` on your computer to see it. |
| Warning "No /dev/kvm on this runner" | QEMU falls back to emulation, which is very slow. Re-run later; standard GitHub-hosted Linux runners normally have KVM. |
| "The first boot never reached userspace" | The ISO didn't boot. Open `results-<example>/modes/uefi-usb/` and read the serial log for the last thing that happened. |
| "Verify" fails on the wallpaper | Use a PNG with a stronger single colour. |
| "Verify" fails on something else | The message says which check failed. If it's not about your art, open an issue and link the run. |
| The run was cancelled | A newer push or run on the same branch replaced it. |
| No "Run workflow" button | The workflow file must be on the default branch, and Actions must be enabled for the fork. |

Please keep your own distro in your fork. `examples/` in the main repository holds the project's test distros. Fixes, new catalog apps and new features are welcome as pull requests; see [CONTRIBUTING.md](https://github.com/Eric-Ness/linuxlive/blob/main/CONTRIBUTING.md).
