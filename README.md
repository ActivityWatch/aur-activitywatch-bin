aur-activitywatch-bin
=====================

An AUR package for ActivityWatch using prebuilt binaries.


## How the AUR package is updated

[`.github/workflows/aur-publish.yml`](.github/workflows/aur-publish.yml) does it, so there's normally nothing to do.
It runs every hour and on every push to `master`:

 1. If there is a newer stable ActivityWatch release, it sets `pkgver` and the checksum in `PKGBUILD`.
 2. If the version in `PKGBUILD` is newer than the one on the AUR, it builds and installs the package on Arch,
    commits the new version here, and pushes `PKGBUILD` and `.SRCINFO` to the AUR.

To publish a packaging fix without a new release, raise `pkgrel` in the same pull request.
To publish right away, start the workflow by hand from the Actions tab.

It needs one secret, `AUR_SSH_PRIVATE_KEY`: the private SSH key of an AUR account that maintains the package.

GitHub turns off scheduled workflows after 60 days without a commit in the repository.
If that happens, enable the workflow again in the Actions tab.

### By hand

`git push aur` from this repository doesn't work: the AUR refuses repositories with subdirectories such as `.github`.
Copy the files into a clone of the AUR repository instead:

```sh
make package  # updates the checksum and .SRCINFO, then builds
git clone ssh://aur@aur.archlinux.org/activitywatch-bin.git aur
cp PKGBUILD .SRCINFO aur/
cd aur
git add PKGBUILD .SRCINFO
git commit -m "Update to <version>"
git push
```
