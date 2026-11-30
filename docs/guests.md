# Running the app in a VM

A run swaps the user's files, opens windows and sends keys. On the person's
own machine they have to stay present and keep their hands off. In a VM the
product's app runs on the guest's desktop instead, from a clean image every
run, and the host's desktop and the apps the person uses are left alone.

Only the app moves. The room, the operator, the evidence and the rooms
directory stay on the host, and the run reaches the app the way it reaches a
local one. `quality_loop.guest` is the shared part; the adapter keeps what is
its product's own: what it stages, how its app starts and stops, and how its
endpoint is reached.

## The image

One image per OS serves every kind of testing a product does in a VM -
automated tests, hand checks and quality-loop runs - kept as small as it can
be:

- the OS and its plumbing: SSH, a test user signed in to the desktop, a
  folder shared with the host;
- **a Python runtime**, named in the settings (`python`);
- on macOS, whatever has to hold a permission grant (Accessibility, Input
  Monitoring, Automation): a grant belongs to an app's signature, so code that
  needs it runs inside that app.

Nothing that is under test is in it. The product's working tree, and the
other packages its makers build, are staged every run. Third-party packages
are installed every run into a fresh venv in the guest
([`Guest.venv`](#the-venv)), so they always match the working tree's
requirements.

## Settings

Per machine, outside every repository - they name this machine's VMs, paths
and Keychain items, never a secret itself - in
`~/.config/quality-loop/guests.toml` (`QUALITY_LOOP_GUESTS` moves it), one
table per SSH host alias:

```toml
[qa-mac]
share = "~/.cache/qa-guest=/Volumes/My Shared Files/qa"
python = "/Library/Frameworks/Python.framework/Versions/3.14/bin/python3"
tart = "qa-base"                     # cloned per run, deleted after
visible = true                       # show the clone in a window

[qa-win]
share = "~/mnt/qa-win=C:\\qa"
python = "C:\\Python314\\python.exe"
vmx = "~/Virtual Machines.localized/QA.vmwarevm/QA.vmx"
snapshot = "QA-2026-10-30"           # reverted to before the run
vm_password = "keychain:qa-win-vm"   # the VM's encryption password
smb = "//qa@192.168.54.128/qa"       # remounted on the share's host side
smb_password = "keychain:qa-win-smb"

[qa-linux]
share = "~/.cache/qa-guest=/qa"      # a bind mount
python = "/usr/local/bin/python3"
docker = "python:3.13-slim"          # a container per run, removed after
```

- **`share`** is `<host side>=<guest side>`: the same folder as each sees it.
- The alias's address, user and key are in `~/.ssh/config`.
- **`keychain:<service>`** is read from the login Keychain when a run needs
  it.
- Without `tart`, `vmx` or `docker`, the guest is used as it is, already
  running.
- **`docker`** names an image; the guest is then a container, not a VM, and
  its alias is only the table's name. See [A container](#a-container).

`Guest.from_environment("PRODUCT_QA_GUEST")` returns the guest an environment
variable names, or None for a local run.

## The machine

`guest.machine()` is a context manager for the run:

- **Tart**: clone the base, run it with the share as `--dir`, wait for SSH,
  and delete the clone afterwards.
- **VMware Fusion**: revert to the snapshot, start it headless, remount the
  SMB share, wait for the guest's clock and - on Windows - for the
  automatically signed-in desktop to have been up for 15 seconds, and stop
  it afterwards.

**Take the snapshot with the VM shut down**, so that every run boots it, as
a Tart clone does. A snapshot taken while the VM ran comes back running in
seconds, but with whatever was half done at that moment, every time: one
came back with Notepad's hand-off to its packaged app broken, so
`notepad.exe` ran the inbox Notepad, which crashed within seconds on every
run, while the same VM booted was fine. The image needs automatic sign-in
for the guest's user (the run fails if no desktop comes up), and nothing
that covers the desktop at sign-in - on Windows 11, turn off "Suggest ways
to finish setting up my device" (Settings > System > Notifications).

Learnt on Fusion with a vTPM-encrypted Windows 11 VM: `vmrun` cannot
linked-clone it, nor snapshot it while it runs. Shut down, `vmrun -vp
<password> snapshot <vmx> <name>` takes it.

## A container

A Docker guest goes through the same stage, venv and suite runner as a VM, so
a product's Linux run is set up and reported like its macOS and Windows runs.
What differs:

- Commands go through `docker exec` (`guest.argv(command)` is what runs one;
  `guest.ssh(command)` runs it), as root. There is no SSH, so no tunnels.
- The share is a bind mount at its guest side.
- The container is started for the run and removed after it
  (`DockerMachine`); its name is `guest.hostname` while it is up.
- It has no desktop: tests marked `desktop` do not belong there.
- What the product needs beyond the image - an OS package such as a shared
  library - it installs at the start of every run, the way the venv is built
  every run. The image stays an OS and a Python.

`guest.system` is `Darwin`, `Linux` or `Windows`, and `guest.platform` is
`sys.platform` as the guest would say it.

## The stage

`guest.stage()` makes a directory on the share, carrying what runs in the
guest on quality-loop's behalf (`<stage>/ql`). The adapter copies its own
files beside it. `guest.path(p)` turns a host path on the share into the
guest's.

## The venv

`guest.venv(stage, requirements)` makes a venv on the guest's own disk from
the image's Python, installs the requirements, and returns its interpreter as
the guest names it. The revert after the run throws it away. pip's download
cache is on the share (`<host side>/.pip-cache`), so the next run downloads
only what changed. List only third-party packages: what the product's makers
build is staged.

## The test suite

`quality_loop.guest.suite.run_pytest(guest, stage, python, args, cwd=...,
results=..., environ=..., path=...)` runs the product's pytest in the guest
and returns its exit code (3 when it never told):

- **Windows:** in the signed-in desktop session, from a scheduled task, with
  `python.exe` - a console of its own, which a test that runs a console
  program needs to inherit. Its output is a log on the share, printed on the
  host as it grows. The share is the guest's folder mounted here by
  `mount_smbfs`, and macOS's SMB client hands back NUL bytes for data it has
  the new size of but not yet the contents, from its cache: the log is read
  with `F_NOCACHE`, a run of NULs is read again (for up to 30 s) before it is
  taken as written, and the copy kept in `results` is read the same way.
- **macOS and a container:** over the command's own stdout.

`boot/pytest_main.py` writes the exit code to a file on the share when pytest
is done. The log and the JUnit XML are copied to `results`. The suite runs
with `QUALITY_LOOP_IN_GUEST` set to the alias.

### Where a test may run: `desktop` and `host_only`

`quality_loop.pytest_plugin` gives a product two marks. Load it in the
product's pytest configuration (`addopts = -p quality_loop.pytest_plugin`);
it is not registered for every pytest that has quality-loop installed.

- **`desktop`**: the test takes the foreground, opens or moves windows, sends
  real input, or changes the clipboard, the trash or the input source. It is
  skipped unless pytest gets `--desktop`, which a VM run passes, so it never
  disturbs the person at the host.
- **`host_only`**: the test is of the host-side tooling - what stages a
  guest, what reviews a release. It is skipped in a guest.
  `--host-only` runs these alone (and is refused in a guest): the host's
  share of a release's tests once the suite runs in the guests.

## Starting the app

- **Windows:** `guest.launch(stage, task, pythonw, script=..., log=...,
  environ=..., path=..., cwd=..., argv=...)` runs a script as `__main__` in
  the signed-in user's desktop session, from a scheduled task, with no
  console window: a window opened from SSH lands where nobody sees it.
  `guest.forget_task(task)` removes the task.
- **macOS:** start the app with `open` over SSH, which reaches the desktop
  session.

A port the app opens in the guest is the host's through `guest.forward(port)`;
`guest.reverse(port)` is the other way.

## Screens

The operator's screens go up in the guest when the adapter returns
`quality_loop.guest.screens` as its screen backend:

```python
from quality_loop.guest import screens as guest_screens

def screen_backend(self):
    return {"path": guest_screens.__file__,
            "settings": guest_screens.settings(self.guest, self.stage)}

def platform(self):
    return self.guest.platform
```

Each operation runs quality-loop's own OS backend in the guest. A page is
served on the host's 127.0.0.1 and reached from the guest through a reverse
tunnel on the same port; `quality_loop.guest.end_tunnels(stage)` ends them at
the run's end. A terminal screen's script is copied to the stage and run with
the image's Python (`terminal_python` to choose another).
