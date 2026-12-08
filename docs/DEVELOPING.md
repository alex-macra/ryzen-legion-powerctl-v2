# Developing

This is the map for changing legion-powerctl: where everything lives, the rules a change
must not break, which tests to run and how long they take, and how to add a profile key
from end to end. Read it before your first change, then keep
[ARCHITECTURE.md](ARCHITECTURE.md) open for the design reasons behind the layout.

Everything below was checked against the tree. If a path or a name here no longer
matches, the tree wins: fix this file in the same change.

## Repository layout

### The CLI: `bin/legion-powerctl`

One Bash file, about 5,100 lines, by design: the polkit policy pins `exec.path` to this
executable, so it must not source anything at run time. There are no section banners in
the file. Find a function with `grep -n '^name()' bin/legion-powerctl`. In file order:

| Part | Main functions and what they own |
|---|---|
| Constants and the profile schema (top of the file) | `VERSION`; every path, each with its `LEGION_POWERCTL_*` test override; the guardrail bounds (`MIN_POWER_W`, `MAX_POWER_W`, `MIN_TEMP_C`, `MAX_TEMP_C`, `BALANCED_PLUS_MAX_TEMP_C`, the GPU bounds); `PROFILE_KEYS`, `PROFILE_KEY_UNSET`, `CONFIGURE_FLAG_VAR`, `LAST_APPLY_KEYS`, the record key lists and the enums `POWER_PROFILE_VALUES`, `BOOST_VALUES`, `EPP_VALUES`, `X3D_MODE_VALUES`, `BATTERY_CONSERVATION_VALUES` |
| Output and usage | `info`, `success`, `warn`, `die`; `usage`, the help text that Test 44 and Test 85 read |
| Guards and predicates | `require_root`, `refuse_without_dry_run`, `acquire_mutation_lock` (the power-operation lock), `in_list`, `trim`, `is_uint`, `valid_profile_name`, `valid_description`, `regular_file`, `refuse_unsafe_file` |
| Trusted binaries | `root_controlled_path`, `trusted_executable`, `ryzenadj_candidates`, `resolve_ryzenadj`, `ryzenadj_shadow_detail`, `resolve_system_command`, `resolve_powerprofilesctl`, `resolve_systemctl` |
| Configuration and profiles | `load_global_config` (reads `config.conf`), `power_source`, `resolve_boot_profile`, `boot_profile_problem`, the `reapply_*` helpers, `set_profile_defaults`, `load_profile`, `try_load_profile`, `validate_profile` |
| Writing files | `atomic_write` (every file the CLI keeps), `write_global_config`, `write_config_key`, `write_profile`, `print_profile` (what `show` prints) |
| CPU application | `run_or_print`, `write_sysfs`, `apply_power_profile`, `apply_frequency_policy`, `apply_frequency_limits`, `apply_boost`, `apply_epp`, `apply_ryzenadj`, `verify_ryzenadj_limits`, `write_state` (`last-apply.env`) |
| Firmware baseline | `capture_stock_limits`, `smu_written_this_boot`, `mark_smu_written`, `cmd_baseline` |
| Apply, repair and profile commands | `cmd_apply`, `apply_loaded_profile` (the order of every apply step), `reapply_event_allowed`, `record_failed_apply`, `cmd_repair`, `cmd_configure`, `cmd_wizard` with its `validate_*_prompt` helpers, `cmd_select`, `commit_boot_profile`, `cmd_list`, `cmd_show`, `cmd_delete` |
| NVIDIA GPU | the `nv_*` readers, `resolve_nvidia_smi`, `nvidia_smi_run`, `nvidia_probe`, `gpu_record_read`, `gpu_record_write`, `gpu_power_resolve`, `gpu_set_power`, `gpu_set_clock`, `gpu_restore_power`, `gpu_restore_clock`, `apply_gpu`, `gpu_json`, `gpu_set_json`, `gpu_status_text` |
| AMD X3D | `x3d_probe`, `x3d_record_read`, `x3d_record_write`, `x3d_set`, `x3d_restore`, `apply_x3d`, `x3d_map_probe`, `x3d_json`, `doctor_x3d_rows` |
| Platform and battery | `bios_probe`, `platform_probe`, `charger_probe`, `battery_probe`, `apply_battery_conservation`, `battery_status_json`, `doctor_battery_row`, `cmd_battery`, `fan_rows`, `platform_json` |
| Status | `collect_status`, `json_escape`, `profile_json` (one profile in `status --json`), `collect_live_limits`, `write_live_limits_record`, `last_apply_json`, `cmd_status_json`, `cmd_status_waybar`, `cmd_status` |
| Doctor | `doctor_line`, `kernel_lockdown_state`, `secure_boot_enabled`, `dmi_matches`, `doctor_gpu_rows`, `doctor_gpu_limits_row`, `doctor_platform_rows`, `doctor_power_source_rows`, `doctor_reapply_row`, `cmd_doctor` |
| Boot service and dispatch | `cmd_enable`, `enable_reapply`, `cmd_disable`, `cmd_restore_frequency`, `main` (maps each subcommand to its `cmd_*`) |

### Other executables and scripts

| Path | What it is |
|---|---|
| `bin/legion-powerctl-gui` | The GUI launcher. Checks for `python3` and PySide6, sets `PYTHONSAFEPATH`, runs `cd /`, then `python3 -m legion_powerctl_gui`. |
| `tools/legion-powerbench` | The measurement harness, installed as `/usr/bin/legion-powerbench`. Bash with embedded Python. Unprivileged; it changes limits only through `sudo legion-powerctl configure ... --apply` on a `powerbench-*` scratch profile. `restorable_state` decides whether the running profile can be restored, and compares every profile key with the last apply record. It carries its own `VERSION`. |
| `install.sh`, `uninstall.sh` | The user-facing installer and remover. On Arch they build and install the pacman package; elsewhere, or with `--script-install`, they copy files through `make install`. |
| `Makefile` | Install, dist and every gate. `make print-shell-sources` lists the shell files ShellCheck covers; add a new shell file to `SHELL_SOURCES`. |

### The GUI: `gui/legion_powerctl_gui/`

A flat package of PySide6 modules, installed by globbing `*.py`. Subdirectories would
not ship. Every module has a one-line description in the module table of
[ARCHITECTURE.md](ARCHITECTURE.md#inside-the-gui-package); `test_package_shape.py`
fails when that table and the package disagree, so a new module needs a row there.
The modules that matter most for a data change:

- `model.py`: the CLI's data contract. `Profile`, `Status`, `parse_status`,
  `parse_doctor`, `validate_profile`, `privileged_command` and the `build_*_args`
  helpers. No Qt.
- `gpu.py`: the GPU part of the contract, the GPU profile values and their problems. No
  Qt.
- `runstate.py`: `last_apply` read as a state. No Qt.
- `actions.py`: every privileged argv the GUI sends through `pkexec`. The only caller
  of `privileged_command`.
- `editor.py`, `advanced.py`, `envelope.py`, `tiles.py`: the profile form.
- `app.py`: the window and the status poll.

### Data and system files

| Path | What it is |
|---|---|
| `profiles/*.conf` | The four shipped profiles: `balanced`, `balanced-plus`, `quiet`, `performance-capped`. Installed to `/etc/legion-powerctl/profiles.d/`. |
| `config/config.conf` | The shipped `config.conf`. It names `ACTIVE_PROFILE=balanced-plus` on purpose; installs rewrite the pointer to `balanced` (Test 55). |
| `systemd/legion-powerctl.service` | The one-shot boot unit, `apply --boot`. |
| `systemd/legion-powerctl-reapply@.service` | The one-shot reapply template, `apply --event %i`. |
| `udev/85-legion-powerctl.rules` | Starts the `ac` reapply instance on a mains supply change. |
| `packaging/arch/` | `PKGBUILD` and `legion-powerctl.install` (pacman scriptlets). |
| `packaging/rpm/` | The Fedora spec and its `rpmlintrc`. |
| `packaging/polkit/` | The polkit policy: one action for each of the seven subcommands the GUI elevates, each pinned with `exec.argv1`. |
| `packaging/README.md` | AUR and COPR steps and the version bump checklist. |
| `desktop/` | The `.desktop` entry, the AppStream metainfo and the two icons. |
| `completions/` | `legion-powerctl.bash` and `legion-powerctl.fish`. |
| `man/legion-powerctl.8` | The man page. Test 79 rejects any line starting with a dot or an apostrophe that is not a known macro. |
| `docs/` | User documentation, this file and [RELEASING.md](RELEASING.md). `make install` installs every `docs/*.md`. |
| `docs/design/regenerate-main-window.sh` | Regenerates `docs/design/gui-main-window.png` offscreen from the GUI fixtures. Needs PySide6. |
| `site/index.html` | The static download page. See [RELEASING.md](RELEASING.md). |
| `.github/workflows/` | `ci.yml` (shell, gui, e2e, arch-package and rpm-package jobs) and `security.yml` (gitleaks). |

### Tests

| Path | What it covers |
|---|---|
| `tests/test.sh` | Numbered tests (`Test 1` to `Test 86`) for the CLI, the installer, the Makefile, packaging, docs and the metainfo. Runs top to bottom in one fake root; the first failure stops it. |
| `tests/test-branches.sh` | About 190 `case_*` functions, each in a fresh fake root, printed as `Test B<n>`. |
| `tests/test-gpu.sh` | The NVIDIA GPU keys against a fake `nvidia-smi`. |
| `tests/test-x3d.sh` | `X3D_MODE` and the CCD map against a fake `amd_x3d_vcache` driver. |
| `tests/test-repair.sh` | `repair balanced-plus` and the SMU module recovery. |
| `tests/test-bench.sh` | `legion-powerbench`. |
| `tests/lib.sh` | `assert_eq`, `assert_contains`, `refute_contains`, `assert_match`, `assert_fails`, `assert_exit`, `assert_file_contains`. |
| `tests/fixtures/make-fake-root.sh` | Builds a fake machine in a directory: `/etc`, `/run`, `/var/lib`, sysfs, DMI, fake `ryzenadj`, `nvidia-smi`, `systemctl` and others. Defines `run_cli` and `run_bench`, which run the real CLI and harness with every path pointed into the fake root. Refuses to run as root. |
| `tests/gate-summary.sh` | Prints the `Gate summary` block at the end of `make check`. |
| `tests/e2e/` | The end-to-end tier: the installed GUI in Xvfb, driven over AT-SPI. `run.sh` checks the stack and starts the session; `Containerfile` builds the image; `podman.sh` builds and runs it. |
| `gui/tests/test_*.py` | GUI unit tests. Most need PySide6 and skip without it; `test_cli_contract.py` runs the real CLI in a fake root against the GUI parsers. |
| `gui/tests/fake-legion-powerctl` | A stand-in CLI that answers from the fixtures and logs its argv. |
| `gui/tests/fixtures/status.json`, `doctor.txt` | Real CLI output from the fake root. Never edit by hand; see [Regenerating fixtures](#regenerating-fixtures). |

## Invariants

Breaking any of these is a bug even when every test passes.

1. **Writes happen only as root.** Every subcommand that changes the machine or
   `/etc/legion-powerctl` calls `require_root` (or `ensure_config_dirs`, which calls it).
   The GUI never runs as root; it goes through `pkexec` and the polkit policy. A process
   running as root ignores every `LEGION_POWERCTL_*` override except
   `LEGION_POWERCTL_DRY_RUN`, and the `*_BIN` overrides work only with
   `LEGION_POWERCTL_TESTING=1`.
2. **Every machine change goes through one of three places**: `run_or_print`,
   `write_sysfs`, or `apply_gpu`. That is what makes `--dry-run` and
   `LEGION_POWERCTL_DRY_RUN=1` complete. A command with no dry run calls
   `refuse_without_dry_run`.
3. **Every file the CLI keeps goes through `atomic_write`**, which writes a temporary
   file, renames it over the target and refuses a symlink.
4. **Lock rules.** Power operations take `/run/legion-powerctl/power-v2.lock` through
   `acquire_mutation_lock`: mode 0600, never unlinked, never truncated, never inherited
   by child processes. Only `apply --event` waits for it (30 s); everything else fails
   at once when it is held.
5. **Restore only what the tool set.** The GPU and X3D steps record what they set in
   `/run/legion-powerctl/gpu-limits.env` and `/run/legion-powerctl/x3d-mode.env` before
   the write. A later profile without the key restores only a recorded value, and only
   while the driver still reads what the tool set. A `powerbench-*` scratch apply never
   restores.
6. **Read-only commands never write.** `list`, `show`, `status`, `status --json`,
   `status --waybar`, `doctor`, `battery status`, `baseline --show` and `version` change
   nothing on the machine or under `/etc`. The one exception is `status` run as root,
   which records the SMU readback in `/run/legion-powerctl/live-limits.env`. `status`
   never wakes a suspended dGPU; `doctor` may, and says so.
7. **Profiles are data.** They are parsed line by line and never sourced. A key is
   accepted only if it is in `PROFILE_KEYS`; that allowlist is what stops a profile from
   setting an arbitrary shell variable.
8. **Shipped profile rules.** Only `balanced` sets a GPU key, exactly
   `GPU_POWER_LIMIT=40%` (`tests/test-gpu.sh`). No shipped profile sets `X3D_MODE`
   (`tests/test-x3d.sh`). `balanced-plus` stays at or below 82 C
   (`BALANCED_PLUS_MAX_TEMP_C`). `config/config.conf` keeps `ACTIVE_PROFILE=balanced-plus`.
   Every file installed under `/etc` is in the PKGBUILD `backup=` array (Test 56). A new
   profile key stays empty in every shipped profile unless the change is about that.
9. **`status --json` is a GUI contract.** Schema 1 only grows: add a key, never rename,
   remove or reorder one. New top-level keys go where the contract tests expect them,
   and new profile keys go at the end of the profile object. `tests/test.sh` Test 11 and
   `gui/tests/test_cli_contract.py` pin the order.
10. **Plain hyphens only.** No en or em dash in any tracked file (Test 48). This applies
    to code, docs, commit messages and the site.
11. **GUI file length caps.** `gui/tests/test_package_shape.py` fails any module of 300
    lines or more, except `model.py`, which must stay under 350. `model.py` is at 349
    lines: a new field there needs a line removed elsewhere in it. `header.py` (297) and
    `profile_delegate.py` (295) are also close.
12. **Only `actions.py` builds a privileged command**, and every subcommand it sends has
    a polkit action pinning it (`test_package_shape.py`). No GUI module may name
    `nvidia-smi` or write a colour literal outside `scheme.py`.

## Test tiers

Run everything as your normal user. The tests refuse to run as root.

| Command | What it runs | Time on the development host |
|---|---|---|
| `make syntax` | `bash -n` on every shell source, `fish -n` when fish exists | seconds |
| `bash tests/test.sh` | the numbered tests | about 1 minute |
| `bash tests/test-branches.sh` | all branch cases | about 8 minutes |
| `bash tests/test-gpu.sh` | GPU cases | about 1.5 minutes |
| `bash tests/test-x3d.sh` | X3D cases | about 2 minutes |
| `bash tests/test-repair.sh` | repair cases | seconds |
| `bash tests/test-bench.sh` | harness tests | about 5 minutes |
| `make test-gui` | the GUI unittest suite | about 2.5 minutes, even without PySide6 (the contract tests run the real CLI) |
| `make check` | all of the above, `verify-versions`, ruff, `appstreamcli`, ShellCheck, then the `Gate summary` | about 20 minutes |
| `make check-strict` | `make check` plus `make test-e2e`; refuses unless ShellCheck, fish, ruff and PySide6 are installed | longer |

`make check` skips what is not installed (fish, ruff, ShellCheck, `appstreamcli`,
PySide6) and says so: the `Gate summary` ends in `PASSED WITH N SKIPS - not a full pass`
when anything was skipped. Quote that block wherever you report a result.

### One case at a time

`tests/test-branches.sh`, `tests/test-gpu.sh`, `tests/test-x3d.sh` and
`tests/test-repair.sh` take an optional filter: only cases whose function name contains
it run.

```bash
bash tests/test-branches.sh case_charge_mode
bash tests/test-gpu.sh percentage
```

`tests/test.sh` and `tests/test-bench.sh` take no filter; run them whole.

One GUI test module, or only the tests in it whose names contain a word (`-k`):

```bash
PYTHONPATH=gui QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s gui/tests -p 'test_model.py' -v
PYTHONPATH=gui QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s gui/tests -p 'test_cli_contract.py' -k gpu -v
```

### The GUI tier in a container

Without PySide6 on the host, most GUI tests skip. Run them in the end-to-end image,
which has PySide6, ruff, ShellCheck and fish. Build it once with `make test-e2e-podman`
(it tags `localhost/legion-powerctl-e2e:latest`), or reuse an existing image. Test a
committed tree, mounted read-only:

```bash
export_dir="$(mktemp -d)"
git archive HEAD | tar -x -C "$export_dir"
podman run --rm --volume "$export_dir:/src:ro,Z" --tmpfs /tmp:exec,mode=1777 --env RUFF_CACHE_DIR=/tmp/ruff-cache \
    --workdir /src localhost/legion-powerctl-e2e:latest \
    bash -c 'make lint-py && make test-gui'
rm -rf "$export_dir"
```

This mirrors the `gui` job in `.github/workflows/ci.yml`, which runs `make lint-py` and
`make test-gui` on Ubuntu with the pinned PySide6, then fails if any test was skipped.
The output must end in `OK` with no `skipped=`. Do not run it at the same time as
`make check`; both are heavy on a 16 GiB machine.

### The end-to-end tier

`make test-e2e` installs into a temporary tree, starts Xvfb, openbox, a session bus and
the accessibility bus, and drives the GUI over AT-SPI (`tests/e2e/test_*.py`). It stops
and names what is missing when the stack is not installed. `make test-e2e-podman`
rebuilds the image and runs the tier inside it. CI runs it in the `e2e` job.

## Regenerating fixtures

`gui/tests/fixtures/status.json` and `gui/tests/fixtures/doctor.txt` are real CLI output
from the fake root, with fake paths rewritten to real ones. Regenerate them after any
change to `status --json`, `doctor`, the version, or the fake root:

```bash
bash gui/tests/fixtures/regenerate-status.sh
bash gui/tests/fixtures/regenerate-doctor.sh
git diff gui/tests/fixtures
```

Read the diff. It should show exactly the change you made and nothing else. Both scripts
fail if the output names a temporary path or your home directory.

`docs/design/gui-main-window.png` comes from `docs/design/regenerate-main-window.sh`,
which needs PySide6; run it in the container when the window changes.

## Adding a profile key, end to end

Use `GPU_CLOCK_MAX` as the worked example: `grep -rn 'GPU_CLOCK_MAX\|gpu_clock_max\|gpu-clock-max'`
shows every place it touches. A new key `NEW_KEY` needs:

1. **Schema** in `bin/legion-powerctl`: add it to `PROFILE_KEYS` (the order is the
   order in the profile file and in `last-apply.env`), `PROFILE_KEY_UNSET`, and
   `CONFIGURE_FLAG_VAR` with its `--new-key` flag. Add an enum array if it takes a fixed
   set of values. Give it a default in `set_profile_defaults`.
2. **Validation** in `validate_profile`, with a `die` message that names the key, the
   allowed values and what was given.
3. **Apply**: the step goes in `apply_loaded_profile`, through `run_or_print` or
   `write_sysfs`, and records its outcome for `write_state`. If the tool may need to
   undo it later, record what it set first (see `x3d_record_write`), and restore only
   that.
4. **`show`**: a line in `print_profile`.
5. **`status --json`**: append the field at the end of the object `profile_json`
   prints. Never move existing keys. Add a line to the text `status` only if it adds
   something a person needs.
6. **`doctor`**: a row only if the key depends on something the machine may lack; see
   `doctor_x3d_rows`. Doctor reads; it never writes.
7. **Usage, man page and completions**: the configure option in `usage`, in
   `man/legion-powerctl.8`, in `completions/legion-powerctl.bash` (the configure flag
   list) and `completions/legion-powerctl.fish`. Test 33 and Test 44 check the
   completions and the usage text.
8. **`legion-powerbench`**: add the key to the comparison in `restorable_state`, so a
   ladder refuses to start when the restoration profile changed since it was applied.
9. **GUI**, if the GUI edits the key: a field on `model.Profile`, parsing in
   `parse_status` (or `gpu.py` for GPU keys), a check in `validate_profile`, the flag
   in `build_configure_args`, and a widget in `editor.py` or `advanced.py`. If the GUI
   does not edit it, leave `build_configure_args` alone: `configure` keeps a key it is
   not given, and `test_a_gui_save_keeps_the_x3d_mode_it_does_not_edit` is the one
   test to copy.
10. **Shipped profiles**: leave the key out, or empty, in `profiles/*.conf`.
11. **Fixtures**: run both regenerate scripts and read the diff.
12. **Tests**: add the key to the expected profile object in `tests/test.sh` Test 11,
    add branch cases (or a case in the suite for that area) for valid, invalid, dry run,
    and restore, and add contract tests in `gui/tests/test_cli_contract.py` for the JSON
    order and the configure round trip.
13. **Docs**: the key in `docs/PROFILES.md`, a `## Unreleased` entry in `CHANGELOG.md`,
    and `docs/ARCHITECTURE.md` if the apply sequence changed.

That is one feature, so it is usually more than one commit: the CLI and its tests first,
then the GUI, then docs.

## Small changes

- One change per commit. A commit message says what changed and why, in plain words.
- Keep a diff under about 400 changed lines. Split anything larger: schema and CLI,
  then GUI, then docs.
- Run the narrowest suite first (one filtered case, then the suite file), then
  `make check`. Run the container GUI tier when you touched `gui/` or `status --json`.
- Report the real result: paste the `Gate summary` block and name every skip.
- Never run `apply`, `enable`, `repair`, `select`, `configure`, `install.sh` or anything
  with `sudo` on a development machine to test a change. The fake root covers the CLI.
  Changes that need real hardware go in [FIELD-TEST.md](FIELD-TEST.md) for the maintainer
  to check on the laptop.
- Add a `## Unreleased` entry in `CHANGELOG.md` for anything a user would notice.
