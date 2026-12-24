# mac-runner

Lends this Mac to a GitHub repository as temporary CI runners, for when GitHub's
are overloaded:

    ./mac-runner kosolabs/sshadow

Stop it with Ctrl-C. `./mac-runner --help` explains what it does.

## Setup

- `brew install openai/tools/tart`
- `gh auth login`, as an admin of the repository
- `tart pull` both images named in `mac-runner`

## Using it from a workflow

    runs-on: ${{ vars.USE_MAC && 'shad-macos' || 'macos-latest' }}
    runs-on: ${{ vars.USE_MAC && 'shad-linux' || 'ubuntu-latest' }}

The Linux VMs are arm64.

If `mac-runner` is killed, `USE_MAC` stays set and new jobs wait for this Mac.
Run it again, or clear it with `gh variable delete USE_MAC --repo OWNER/REPO`.
