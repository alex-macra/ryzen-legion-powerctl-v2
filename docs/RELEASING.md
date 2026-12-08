# Releasing

The release procedure, in order. Follow every step; when a step fails, stop and fix the
cause before going on. `X.Y.Z` is the new version, `YYYY-MM-DD` the release date.

The release consists of:

- an annotated git tag `vX.Y.Z`
- a GitHub release with the `make dist` tarball `legion-powerctl-X.Y.Z.tar.gz` and a
  `SHA256SUMS` file
- the download page `site/index.html`, deployed as a static site
- later, and separately, the AUR package and the COPR build

Publishing steps (pushing a tag, creating the release, deploying the page, AUR and COPR)
are the maintainer's decision. Prepare everything else first.

## 1. Preconditions

1. You are on an up-to-date `main` with a clean tree:
   ```bash
   git switch main
   git pull --ff-only
   git status --porcelain   # must print nothing
   ```
2. CI is green for that commit, both workflows:
   ```bash
   gh run list --branch main --limit 4
   ```
   `CI` (jobs `shell`, `gui`, `e2e`, `arch-package`, `rpm-package`) and `Security`
   (`Secret scan`) must show `completed success` for `git rev-parse HEAD`.
3. `CHANGELOG.md` has a `## Unreleased` section that describes everything since the last
   release.

## 2. Version bump

Do the bump on a branch and merge it through a pull request like any other change.

1. Set `X.Y.Z` in all eight places `make verify-versions` reads (the list is also in
   [packaging/README.md](../packaging/README.md#version-bump-checklist)):
   - `readonly VERSION=` in `bin/legion-powerctl`
   - `readonly VERSION=` in `tools/legion-powerbench`
   - `__version__` in `gui/legion_powerctl_gui/__init__.py`
   - `pkgver=` in `packaging/arch/PKGBUILD`, and `pkgrel=1`
   - the `.TH` line of `man/legion-powerctl.8`, with the release date
   - `Version:` in `packaging/rpm/legion-powerctl.spec`, `Release: 1%{?dist}`, and a new
     `%changelog` entry at the top (the date line takes the form `Tue Dec 08 2026`;
     `date -d YYYY-MM-DD '+%a %b %d %Y'` prints it)
   - a new first `<release version="X.Y.Z" date="YYYY-MM-DD"/>` in
     `desktop/io.github.alexmacra.legion-powerctl.metainfo.xml`
   - the `CHANGELOG.md` heading (step 3)
2. Regenerate the GUI fixture that carries the version, and check the diff is only the
   version:
   ```bash
   bash gui/tests/fixtures/regenerate-status.sh
   bash gui/tests/fixtures/regenerate-doctor.sh
   git diff --word-diff gui/tests/fixtures
   ```
3. In `CHANGELOG.md`, rename `## Unreleased` to `## X.Y.Z - YYYY-MM-DD`, add a short
   summary paragraph under it (what is new, and what a user must know before upgrading),
   and add a new empty `## Unreleased` above it. `make verify-versions` reads the first
   heading that starts with a digit, so the empty `## Unreleased` is allowed. Test 82
   checks that the newest numbered heading and the first metainfo release agree.
4. Update `site/index.html`: the version in the title area and the download section,
   the release and tarball links, and reset the checksum line to the placeholder text
   `filled in at release`. Test 86 checks that the page names the version in
   `bin/legion-powerctl`.
5. Check:
   ```bash
   make verify-versions
   grep -rn 'OLD.VERSION' --exclude-dir=.git .   # replace OLD.VERSION; only history should remain
   ```

## 3. Gates

1. `make check`. The `Gate summary` must end in `PASSED`. `PASSED WITH N SKIPS` means
   some gates did not run on this machine; each skipped one must pass somewhere else
   (the container below or CI) before the release.
2. The GUI tier in the end-to-end image (see
   [DEVELOPING.md](DEVELOPING.md#the-gui-tier-in-a-container)), on the committed tree. The
   output must end in `OK` with no `skipped=`.
3. Merge the version bump pull request, then wait for CI on `main` to pass again.

## 4. Build the tarball

From a clean checkout of the merged commit:

```bash
git switch main && git pull --ff-only
git status --porcelain            # must print nothing
make dist
cd dist
sha256sum legion-powerctl-X.Y.Z.tar.gz > SHA256SUMS
cat SHA256SUMS
cd ..
```

`make dist` runs `git archive` on the committed `HEAD` with the prefix
`legion-powerctl-X.Y.Z/` and writes `dist/legion-powerctl-X.Y.Z.tar.gz`. Uncommitted
edits are never in it, and it prints a warning when the tree is dirty. Outside a git
checkout it packs the working tree with `tar` instead; never build a release that way.
`make dist` does not write a checksum; the `sha256sum` line above does. Do not use
GitHub's own tag archive: it unpacks to `ryzen-legion-powerctl-v2-X.Y.Z/`, which the
PKGBUILD and the spec do not expect.

Check the contents:

```bash
tar -tzf dist/legion-powerctl-X.Y.Z.tar.gz | head
tar -tzf dist/legion-powerctl-X.Y.Z.tar.gz | grep -c .
```

Every path starts with `legion-powerctl-X.Y.Z/`.

## 5. Tag

Tag the exact commit the tarball was built from, with an annotated tag:

```bash
git tag -a vX.Y.Z -m "legion-powerctl X.Y.Z"
git show vX.Y.Z --stat | head
git push origin vX.Y.Z
```

The tag is not signed (see [Not automated yet](#not-automated-yet)).

## 6. GitHub release

Take the notes from the CHANGELOG section of this version, without its heading:

```bash
awk '/^## X\.Y\.Z /{found=1; next} found && /^## /{exit} found' CHANGELOG.md > dist/notes.md
gh release create vX.Y.Z \
    --repo alex-macra/ryzen-legion-powerctl-v2 \
    --title "legion-powerctl X.Y.Z" \
    --notes-file dist/notes.md \
    --verify-tag \
    dist/legion-powerctl-X.Y.Z.tar.gz dist/SHA256SUMS
```

Then open the release page and check the two assets are listed and the notes read well.

## 7. Download page

The page is `site/index.html`, one static file with inline CSS and no scripts.

1. Fill in the checksum: replace the text of the element with `id="sha256"` (the
   placeholder `filled in at release`) with the first field of `dist/SHA256SUMS`.
2. Check the release link and the tarball link on the page open the release and download
   the asset.
3. Open the file in a browser, in light and dark mode, and on a narrow window.
4. Stage the filled-in page in its own directory, for example
   `~/Dev/artifacts/powerctl-site-YYYY-MM-DD/index.html`. The Hostinger deploy refuses a
   path inside a hidden or system directory.
5. Deploy it to `powerctl.macra.ro`. The subdomain belongs to the `macra.ro` site and
   serves `public_html/powerctl`; nothing else in `public_html` is touched. Either:
   - the Hostinger API `hosting_deploy` operation with `domain` `powerctl.macra.ro`,
     `type` `static` and `path` set to the staging directory; or
   - hPanel, File Manager: upload `index.html` into `public_html/powerctl` of `macra.ro`,
     replacing the old file.
6. Check the live page and its neighbours:
   ```bash
   curl -fsS https://powerctl.macra.ro/ | grep -o 'id="sha256">[0-9a-f]*'
   curl -s -o /dev/null -w '%{http_code}\n' https://macra.ro/
   ```
   The checksum must equal the first field of `dist/SHA256SUMS`, and `macra.ro` must
   answer as it did before the deploy.
7. Leave the placeholder in the repository. The tarball contains `site/index.html`, so the
   committed page cannot carry the checksum of the tarball it ships in; only the deployed
   copy has it.

## 8. AUR

Full details are in [packaging/README.md](../packaging/README.md#aur). In a copy of
`packaging/arch/`, never in the repository copy:

1. Replace `source=` with the commented release asset line
   (`${url}/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz`).
2. `updpkgsums`, then check `sha256sums` equals the value in `SHA256SUMS`. `SKIP` must
   not reach the AUR.
3. `pkgrel=1` for a new `pkgver`.
4. `makepkg --printsrcinfo > .SRCINFO`.
5. `namcap PKGBUILD`, build in a clean chroot with `ryzenadj` preinstalled
   (`makechrootpkg -c -r "$CHROOT" -I /path/to/ryzenadj-*.pkg.tar.zst`), then `namcap` on
   the built `legion-powerctl-*.pkg.tar.zst`.
6. Commit exactly `PKGBUILD`, `.SRCINFO` and `legion-powerctl.install` to the AUR
   repository and push it to `ssh://aur@aur.archlinux.org/legion-powerctl.git`.

## 9. COPR and RPM

Full details are in [packaging/README.md](../packaging/README.md#copr).

1. Put the release tarball in a sources directory and build the source RPM:
   ```bash
   rpmbuild -bs --define "_sourcedir <dir>" packaging/rpm/legion-powerctl.spec
   ```
2. Build the binary RPM the same way with `rpmbuild -ba`, then run
   `rpmlint -r packaging/rpm/legion-powerctl.rpmlintrc` on the spec and both RPMs.
3. `copr-cli build <project> legion-powerctl-X.Y.Z-1.*.src.rpm`.

## 10. Post-release checks

1. Download what users download and verify it:
   ```bash
   dir="$(mktemp -d)" && cd "$dir"
   curl -fLO https://github.com/alex-macra/ryzen-legion-powerctl-v2/releases/download/vX.Y.Z/legion-powerctl-X.Y.Z.tar.gz
   curl -fLO https://github.com/alex-macra/ryzen-legion-powerctl-v2/releases/download/vX.Y.Z/SHA256SUMS
   sha256sum -c SHA256SUMS
   ```
2. Build and lint the package in clean containers, as the CI jobs `arch-package` and
   `rpm-package` do, from the downloaded tarball instead of the checkout. For Arch:
   ```bash
   podman run --rm -v "$dir:/in:ro,Z" archlinux:base-devel bash -c '
       pacman -Syu --noconfirm namcap >/dev/null &&
       useradd -m b && mkdir /w && cp /in/legion-powerctl-X.Y.Z.tar.gz /w/ &&
       tar -xzf /w/legion-powerctl-X.Y.Z.tar.gz -C /tmp &&
       cp /tmp/legion-powerctl-X.Y.Z/packaging/arch/{PKGBUILD,legion-powerctl.install} /w/ &&
       chown -R b /w && su b -c "cd /w && makepkg --nodeps" && namcap /w/*.pkg.tar.*'
   ```
   This builds and lints only. Nothing in a container can apply limits, and nothing may
   be applied on a machine you are not testing on purpose.
3. Check the release page, the download page and the README badge.
4. On the Legion, install the release and run `legion-powerctl doctor` and
   `legion-powerctl status` (the hardware steps are in [FIELD-TEST.md](FIELD-TEST.md)).

## Rollback

Prefer a fix release over removing one: people may already have the tarball.

- **A wrong asset, nothing else wrong:** delete the asset with
  `gh release delete-asset vX.Y.Z <name>`, upload the corrected one with
  `gh release upload vX.Y.Z <file>`, recompute `SHA256SUMS`, upload it with `--clobber`,
  and update the checksum on the page.
- **A broken release:** mark it with `gh release edit vX.Y.Z --prerelease` or delete it
  with `gh release delete vX.Y.Z` (keep the tag), redeploy the previous version of
  `site/index.html`, and publish `X.Y.(Z+1)` with the fix. Do not reuse a version number
  for different content.
- **A tag on the wrong commit, before anyone downloaded it:** `gh release delete vX.Y.Z`,
  `git push origin :refs/tags/vX.Y.Z`, `git tag -d vX.Y.Z`, and start again at step 4.
- **AUR:** push the previous `PKGBUILD` and `.SRCINFO` with `pkgrel` raised, or the
  fixed version. **COPR:** delete the build in the COPR project.
- A user whose machine misbehaves after an upgrade follows
  [Recovery](TROUBLESHOOTING.md#recovery-the-machine-is-unstable-after-applying-a-profile):
  `systemd.mask=legion-powerctl.service` on the kernel command line for one boot.

## Not automated yet

- There is no release workflow. `.github/workflows/ci.yml` runs on pushes to `main` and
  on pull requests; `.github/workflows/security.yml` runs gitleaks on the same events,
  weekly and on demand. Neither builds, tags or uploads a release.
- Tags are not signed, and the tarball has no signature, only `SHA256SUMS`.
- The AUR package and the COPR project are not published. Every step in sections 8 and 9
  is manual.
- The checksum on the download page is filled in by hand on the deployed copy, and the
  page has no CI deploy. Test 86 checks only that the page names the current version.
- There is no hardware in CI. The tests run the real CLI against a fake root; nothing in
  CI touches RyzenAdj, an SMU, an NVIDIA driver or a battery.
- [FIELD-TEST.md](FIELD-TEST.md) has not been run on the Legion, so
  [MEASUREMENTS.md](MEASUREMENTS.md) holds no results yet. The pacman package has not
  been installed on a real Arch system, the RPM has not been installed on Fedora, and the
  polkit prompts have not been shown on a desktop.
- The metainfo screenshot URL points at `main`, not at the release tag; see
  [packaging/README.md](../packaging/README.md#the-screenshot-url).
