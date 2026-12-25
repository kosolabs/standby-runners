# standby-runners

Lends this Mac to a GitHub repository as temporary CI runners, for when GitHub's
are overloaded:

    ./standby-runners kosolabs/sshadow

Stop it with Ctrl-C. `./standby-runners --help` explains what it does.

## Setup

- `brew install openai/tools/tart`
- `gh auth login`, as an admin of the repository
- `tart pull` both images named in `standby-runners`

## Using it from a workflow

    runs-on: ${{ vars.USE_STANDBY_RUNNERS && 'standby-macos' || 'macos-latest' }}
    runs-on: ${{ vars.USE_STANDBY_RUNNERS && 'standby-linux' || 'ubuntu-latest' }}

The Linux VMs are arm64.

If `standby-runners` is killed, `USE_STANDBY_RUNNERS` stays set and new jobs wait
for this Mac. Run it again, or clear the variable:

    gh variable delete USE_STANDBY_RUNNERS --repo OWNER/REPO
