# sharepoint-utility

Demonstrates a minimal SharePoint file pipeline: upload local files to a SharePoint folder, list the folder, then download the files again, using the [SharePoint utility](https://github.com/MeltanoLabs/utility-sharepoint).

## What it demonstrates

- Installing a utility plugin from a Git repository, pinned to a release (`v0.1.0`)
- Defining custom commands (`upload`, `list` and `download`) on a utility plugin
- Chaining those commands into a pipeline with a job and `meltano run`
- Keeping credentials in `.env`, out of `meltano.yml`

## Prerequisites

- [Meltano installed](https://docs.meltano.com/getting-started/installation)
- `git` available on your system PATH
- Python 3.10 or later
- To run the full pipeline, a SharePoint Online site and a [Microsoft Entra ID](https://entra.microsoft.com) app registration with:
  - a client secret
  - the Microsoft Graph **application** permission `Sites.ReadWrite.All`, with admin consent granted (or `Sites.Selected`, with the `write` role on your site)

## How to run

```bash
cd sharepoint-utility

# Install the SharePoint utility
meltano install

# Preview the upload — no credentials needed, nothing is sent to SharePoint
meltano invoke sharepoint:upload --dry-run
```

To run the full pipeline, add your own credentials:

```bash
# Create .env, then fill in your tenant ID, client ID, client secret and site URL
cp .env.example .env

# Run the pipeline: upload → list → download
meltano run sharepoint-round-trip
```

You can also run each step on its own:

```bash
meltano invoke sharepoint:upload
meltano invoke sharepoint:list
meltano invoke sharepoint:download
```

> Note: the upload replaces files with the same name in the `meltano-examples/sharepoint-utility` folder of your document library. The folder is created if it does not exist.

## Expected output

Log prefixes are left out below. The dry run prints:

```
Would upload 'data/reports/sales.csv' to 'meltano-examples/sharepoint-utility/sales.csv' (157 bytes)
Would upload 'data/reports/summary.json' to 'meltano-examples/sharepoint-utility/summary.json' (65 bytes)
Dry run: would have uploaded 2 file(s), 222 byte(s); skipped 0 file(s)
```

After `meltano run sharepoint-round-trip`, the files are in your SharePoint folder and in the local `output/` folder. The `list` step prints the type, size in bytes, last modified time and path of each file:

```
file	157	2026-12-16T10:00:00Z	meltano-examples/sharepoint-utility/sales.csv
file	65	2026-12-16T10:00:00Z	meltano-examples/sharepoint-utility/summary.json
```

## Project structure

```
sharepoint-utility/
  meltano.yml          # Meltano project: utility, commands, and job
  .env.example         # Template for your credentials
  CONTRIBUTING.md      # How to change and test this example
  data/
    reports/           # Sample files to upload
      sales.csv
      summary.json
  output/              # Created at runtime; gitignored
```

## Key config notes

### sharepoint — custom commands

```yaml
utilities:
- name: sharepoint
  namespace: sharepoint
  pip_url: git+https://github.com/MeltanoLabs/utility-sharepoint.git@v0.1.0
  executable: sharepoint
  commands:
    upload:
      args: upload --local-path data/reports    # Local folder to upload from
    list:
      args: list
    download:
      args: download --local-path output        # Local folder to download to
```

Like the [hello-world](../hello-world/) example, the plugin is defined entirely in `meltano.yml`. Here `pip_url` also installs a package, which provides the `sharepoint` executable. Each entry in `commands` can be run as `sharepoint:<command>`.

### remote_path — the SharePoint folder

```yaml
config:
  remote_path: meltano-examples/sharepoint-utility
```

All three commands use this folder, so `list` and `download` see what `upload` sent. The path is relative to the root of the document library, so leave out the library name.

### Credentials

Meltano reads `SHAREPOINT_*` variables from `.env`, which is gitignored. Values set there also override `meltano.yml`, for example `SHAREPOINT_REMOTE_PATH` to use a different folder.

See the utility's [full list of settings](https://github.com/MeltanoLabs/utility-sharepoint#settings) for file patterns, sub-folders and other sign-in methods.

### The job

```yaml
jobs:
- name: sharepoint-round-trip
  tasks:
  - sharepoint:upload sharepoint:list sharepoint:download
```

`meltano run sharepoint-round-trip` is shorthand for `meltano run sharepoint:upload sharepoint:list sharepoint:download`. The steps run in order, and the job stops if one fails.
