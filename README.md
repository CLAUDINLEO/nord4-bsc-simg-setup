# nord4-bsc-simg-setup

[![Bash 4.4+](https://img.shields.io/badge/bash-4.4%2B-4EAA25?logo=gnubash&logoColor=white)](nf-core-simg-setup.run)
[![Nextflow / nf-core](https://img.shields.io/badge/nf--core-pipelines-24B064)](https://nf-co.re/)
[![HPC: Nord4 at BSC](https://img.shields.io/badge/HPC-Nord4%20%C2%B7%20BSC-662383)](https://www.bsc.es/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Get the Singularity images of an nf-core pipeline onto **Nord4**, the HPC cluster of the **Barcelona Supercomputing Center (BSC)**, which has no internet access.

`nf-core-simg-setup.run` is a single Bash script with a full-screen terminal interface. You run it **on your laptop**: it reads the pipeline on Nord4 over SSH, downloads the images the pipeline needs, and copies them into the shared images folder on Nord4. A second mode checks that folder for images that waste storage.

## Contents

- [Requirements](#requirements)
- [Install](#install)
- [Download mode: images for one pipeline](#download-mode-images-for-one-pipeline)
- [Check mode: find images that waste storage](#check-mode-find-images-that-waste-storage)
- [Options](#options)
- [Use the images with Nextflow](#use-the-images-with-nextflow)
- [Safety](#safety)
- [Licence](#licence)

## Requirements

| Where | Needed | Recommended |
| --- | --- | --- |
| Laptop (Linux or WSL) | `bash` 4.4+, `whiptail`, `ssh`, `tar`, `curl`, `python3` | `rsync`; `singularity` or `apptainer` for [registry-only images](#registry-only-images) |
| Nord4 | `ssh`, `tar`, `find` | `rsync` |

You also need a BSC account with SSH access to a Nord4 login node, and enough free disk on the laptop for the images (the app warns you if there is not).

`whiptail` is in the `whiptail` package on Debian/Ubuntu and in `newt` on Fedora/RHEL. macOS has not been tested: it would need a recent Bash and GNU coreutils from Homebrew.

## Install

```bash
curl -fLO https://raw.githubusercontent.com/CLAUDINLEO/nord4-bsc-simg-setup/main/nf-core-simg-setup.run
chmod +x nf-core-simg-setup.run
```

Or clone the repository. There is nothing else to install.

## Download mode: images for one pipeline

```bash
./nf-core-simg-setup.run
```

The app takes you through seven screens. Screens that need your input say **INPUT NEEDED**.

| Step | Screen | What happens |
| --- | --- | --- |
| 1 | Connect | One SSH connection to Nord4. Your password or 2FA code is asked once for the whole session. |
| 2 | Pipeline | Choose a pipeline in the pipelines folder on Nord4 (folders with a `modules/` subfolder). |
| 3 | Settings | Review the images folder on Nord4 and the download folder on the laptop. |
| 4 | Scan | Read the `container` of every `modules/**/main.nf`, save the list to `<pipeline>_containers.tsv`, and compare it with the images already on Nord4. |
| 5 | Select | Tick the images to download. Images missing on Nord4 are ticked already. |
| 6 | Download | Download them to the laptop, or build them for [registry-only images](#registry-only-images). Interrupted downloads resume; failed ones can be retried. |
| 7 | Upload | Copy them to the images folder on Nord4. Existing files are never overwritten. |

At the end a report is shown and saved next to the images, as `<pipeline>_report_<date>.txt`.

### Registry-only images

Most nf-core modules give two containers: an `https://` link to a ready-made Singularity image, and a Docker reference. Some give only a registry reference, for example `community.wave.seqera.io/library/<tool>:<hash>`. There is nothing to download for those, so the app builds the image on the laptop with `singularity pull` (or `apptainer pull`) and uploads it like the others. A reference with no registry host, such as `nf-core/cellranger:9.0.1`, is pulled from `quay.io`, the nf-core default.

The scan and the final report list these modules with a ⚠. Their size is unknown until they are built. If neither `singularity` nor `apptainer` is installed on the laptop, the scan warns you and those images fail to download; you can pull them on another machine instead.

Modules whose container the app cannot read at all are listed separately as "check by hand".

To connect, you can give a `user@host`, a host from `~/.ssh/config`, or an alias from `~/.bashrc` that runs `ssh`, for example:

```bash
alias n4login2='ssh user@n4login2.bsc.es'
```

The last host and folders you used are saved in `~/.config/nf-core-simg-setup.conf` and offered next time.

**Example**: prepare `rnaseq` without the review screens.

```bash
./nf-core-simg-setup.run -H n4login2 -n rnaseq -y
```

## Check mode: find images that waste storage

```bash
./nf-core-simg-setup.run --check-imgs
```

Check mode reads every container reference (in all `*.nf` and `*.config` files) of **every** pipeline in the pipelines folder, then lists the images folder and reports:

- **Unused** images: no pipeline in the pipelines folder references them.
- **Duplicated** images: the same content saved under two names (found by checksum). The clean-up replaces the copy with a hard link, so both names keep working.
- **Leftovers**: empty files, `.part` files from interrupted transfers, and rsync temporary files.

**Nothing is deleted.** The results are saved in a folder on Nord4 that you choose (default `~/image_check`):

| File | Content |
| --- | --- |
| `image_check_<date>_report.txt` | the full report |
| `image_check_<date>.tsv` | every file in the images folder with its status |
| `cleanup_images_<date>.sh` | a clean-up script, **not run** |

Review the script on Nord4, comment out (`#`) the lines of any file you want to keep, and then run it:

```bash
less ~/image_check/cleanup_images_<date>.sh
bash ~/image_check/cleanup_images_<date>.sh
```

> [!WARNING]
> Only the pipelines in the pipelines folder are considered. An image used from anywhere else (another folder, another user's pipeline) can appear as unused. Container definitions that use variables cannot be resolved; the report lists them.

## Options

Options fill in the app ahead of time. Anything you do not give is asked on screen.

| Option | Meaning | Default |
| --- | --- | --- |
| `-H HOST` | SSH target: `user@host`, a `~/.ssh/config` host, or a `~/.bashrc` alias | asked |
| `-n NAME` | pipeline folder name, e.g. `rnaseq` | asked |
| `-r PATH` | pipelines folder on Nord4 | `/gpfs/projects/idib57/Recursos/pipelines` |
| `-i PATH` | images folder on Nord4 | `/gpfs/projects/idib57/Recursos/images` |
| `-o PATH` | download folder on the laptop; in check mode, an extra local copy of the results | `./images_<pipeline>` |
| `-a` | tick every image, not only the ones missing on Nord4 | |
| `-y` | skip the review and confirmation screens | |
| `-h`, `--help` | show the help | |
| `--check-imgs` | run check mode | |

The defaults are the shared folders of the IDIBAPS project on Nord4. In another project, pass your own folders with `-r` and `-i`; they are remembered for next time.

## Use the images with Nextflow

Images are named the way Nextflow names its Singularity cache: the Docker reference of each module, without the scheme, with `/` and `:` replaced by `-`, plus `.img`. For example:

```text
biocontainers/fastqc:0.12.1--hdfd78af_0  ->  biocontainers-fastqc-0.12.1--hdfd78af_0.img
```

So Nextflow finds them without downloading anything. On Nord4, point it to the images folder before you run the pipeline:

```bash
export NXF_SINGULARITY_LIBRARYDIR=/gpfs/projects/idib57/Recursos/images
nextflow run <pipeline> -profile singularity ...
```

## Safety

- Images already on Nord4 are **never overwritten**.
- Uploads go to a temporary name and are renamed when complete, so Nextflow never sees a half-copied image.
- Check mode **never deletes** anything: it only writes a report and a script for you to review.
- Your password is typed into `ssh` itself. The app does not see it or store it.

## Licence

[MIT](LICENSE). Made by **Leonardo Claudin**, Research Computing Platform, IDIBAPS.

This project is not affiliated with or endorsed by BSC, nf-core or Seqera.
