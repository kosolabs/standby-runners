# standby-runners

Lends this Mac to a GitHub repository, or a whole organization, as temporary CI
runners, for when GitHub's are overloaded:

    ./standby-runners kosolabs/sshadow
    ./standby-runners kosolabs

Stop it with Ctrl-C. `./standby-runners --help` explains what it does.

## Setup

- `brew install openai/tools/tart`
- `gh auth login`, as an admin of the repository
- `tart pull` both images named in `standby-runners`

For an organization, also:

- `gh auth refresh -h github.com -s admin:org`, as an owner of the organization
- In the organization's settings, under Actions > Runner groups > Default, choose
  which repositories can use the runners. Allow public repositories if any are
  public; a fork's pull request can then run code in a VM on this Mac.

## Using it from a workflow

    runs-on: ${{ vars.USE_STANDBY_RUNNERS && 'standby-macos' || 'macos-latest' }}
    runs-on: ${{ vars.USE_STANDBY_RUNNERS && 'standby-linux' || 'ubuntu-latest' }}

The Linux VMs are arm64.

If `standby-runners` is killed, `USE_STANDBY_RUNNERS` stays set and new jobs wait
for this Mac. Run it again, or clear the variable:

    gh variable delete USE_STANDBY_RUNNERS --repo OWNER/REPO
    gh variable delete USE_STANDBY_RUNNERS --org ORG
