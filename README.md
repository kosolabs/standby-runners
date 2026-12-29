# standby-runners

Lends this Mac to a GitHub repository, or a whole organization, as temporary CI
runners, for when GitHub's are overloaded:

    ./standby-runners kosolabs/sshadow
    ./standby-runners kosolabs

It runs only macOS jobs unless you add Linux VMs, such as with `--linux 2`. Stop it
with Ctrl-C. `./standby-runners --help` explains what it does.

## Setup

- `brew install openai/tools/tart uv`
- `gh auth login`, as an admin of the repository
- `tart pull` the macOS image named in `standby-runners`, and the Linux one if you
  use `--linux`

For an organization, also:

- `gh auth refresh -h github.com -s admin:org`, as an owner of the organization
- In the organization's settings, under Actions > Runner groups > Default, choose
  which repositories can use the runners. Allow public repositories if any are
  public; a fork's pull request can then run code in a VM on this Mac.

## Using it from a workflow

    runs-on: ${{ vars.USE_MAC_STANDBY_RUNNERS && 'standby-macos' || 'macos-latest' }}
    runs-on: ${{ vars.USE_LINUX_STANDBY_RUNNERS && 'standby-linux' || 'ubuntu-latest' }}

The Linux VMs are arm64.

If `standby-runners` is killed, its variables stay set and new jobs wait for this
Mac. Run it again with the same options and stop it, or clear each variable, with
`--org ORG` for an organization:

    gh variable delete USE_MAC_STANDBY_RUNNERS --repo OWNER/REPO
    gh variable delete USE_LINUX_STANDBY_RUNNERS --repo OWNER/REPO
