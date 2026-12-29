# standby-runners

A way around GitHub's hosted runners when they're overloaded, mostly its macOS
ones. The owner starts it by hand on a Mac, reruns the stuck CI, and stops it
once GitHub recovers. `README.md` covers setup and use; the script's `--help`
covers what it does.

## Intent

- **A toggle, not a service.** Hosted runners are the normal state. An always-on
  runner was considered and rejected.
- **Cheap for a repository to adopt.** Its workflows change only `runs-on`, and
  its jobs must also pass on GitHub's runners.
- **Generic.** Nothing here knows about a particular repository. What a job needs,
  such as a test server, belongs in that repository's workflow.
- **One script**, using only `tart`, `gh` and `rich`. `uv` runs it and fetches
  `rich`, so there's nothing else to install.

## Names other repositories depend on

`USE_MAC_STANDBY_RUNNERS`, `USE_LINUX_STANDBY_RUNNERS`, `standby-macos` and
`standby-linux` are written into other repositories' workflows. Changing one means
changing those workflows too. Find them with
`gh search code --owner kosolabs USE_MAC_STANDBY_RUNNERS`, and the same for Linux.

## Git

Claude can commit directly to `main` here, without a branch or PR.

## Before running it

Running it changes a live repository or organization: it registers runners and
redirects new CI runs to this Mac. Ask the owner first. `--help` is the only safe
way to try it.

There are no tests. Check a change with a real run: start it for a repository
or organization, rerun a job, and stop it with one Ctrl-C. Afterwards
both variables should be gone, no runners registered, and
`tart list --source local` should show no VMs it created.

## Gotchas

- **Linux is off by default** because GitHub's Linux runners start quickly and run
  the same jobs faster. macOS is where this Mac helps.
- **Queued jobs don't move.** `runs-on` is settled when a job is queued, so a job
  waiting for one side has to be cancelled and rerun to reach the other.
- **Several Macs add capacity, but share the variables.** Each needs its own clone,
  setup and `gh` login. GitHub gives a job to any idle runner with the label. The
  first Mac to stop clears those it set, so new runs go back to GitHub while the
  others still wait. Restarting it sets them again.
- **One copy per Mac, serving one repository or organization.** Apple allows
  two macOS VMs per Mac, so a second copy would have no macOS capacity anyway.
- **An organization's variable and runner group can disagree.** The variable reaches
  every repository that can read it, so a job whose workflow checks it waits
  forever if the Default runner group excludes its repository. On GitHub Free,
  private repositories can't read it and stay on GitHub's runners.
- **VMs can't reach each other** on Tart's default network, and softnet didn't
  help. A job and the server it tests against belong in the same VM.
- **No nested virtualization in macOS VMs.** Apple offers it only to Linux guests,
  on M3 or later. A macOS job that needs Linux has to emulate it.
- **Games starve the VMs.** macOS Game Mode gives them the lowest priority, so
  boots take minutes and timing-sensitive tests fail.
