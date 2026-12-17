# sharepoint-utility

Demonstrates a minimal SharePoint file pipeline: upload local files to a SharePoint folder, list the folder, then download the files again, using the [SharePoint utility](https://github.com/MeltanoLabs/utility-sharepoint).

## What it demonstrates

- Installing a utility plugin from a lock file, pinned to a release (`v0.1.0`)
- Running the plugin's `upload`, `list` and `download` commands
- Using plugin inheritance to upload from one folder and download to another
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

These steps use Meltano Open, the `meltano` CLI on your own machine. You do not need a Meltano Cloud account.

```bash
git clone https://github.com/meltano/meltano-examples.git
cd meltano-examples/sharepoint-utility

# Install the SharePoint utility from GitHub
meltano install

# Preview the upload — no credentials needed, nothing is sent to SharePoint
meltano invoke sharepoint-outbound:upload --dry-run
```

To run the full pipeline, add your own credentials:

```bash
# Create .env, then fill in your tenant ID, client ID, client secret and site URL
cp .env.example .env

# Run the pipeline: upload → list → download
meltano run sharepoint-round-trip

# Compare the downloaded files with the originals — no output means they match
diff -r data/reports output
```

You can also run each step on its own:

```bash
meltano invoke sharepoint-outbound:upload
meltano invoke sharepoint:list
meltano invoke sharepoint-inbound:download
```

> Note: the upload replaces files with the same name in the `meltano-examples/sharepoint-utility` folder of your document library. The folder is created if it does not exist.

### Run it in Meltano Cloud

You need a Meltano Cloud account and the same SharePoint credentials as above.

1. Create a **New Workspace** and give it a name.
2. Expand **Advanced** and fill in:
   - **URL:** `https://github.com/meltano/meltano-examples`
   - **Repository Directory:** `sharepoint-utility`
3. Create the workspace and wait for it to finish deploying.
4. Open **Workflows**. `sharepoint-round-trip` is already there, created from the job in `meltano.yml`.
5. Edit the workflow. Under **Components**, enter your Tenant ID, Client ID, Client Secret and Site URL. If `sharepoint` asks for a Local Path, enter `output`; listing does not use it.
6. Select **Save and Run**, then open the run's logs. They should show 2 files uploaded, both files listed, and 2 files downloaded.

Enter credentials in Meltano Cloud only, never in the repository. Downloaded files are removed when the run ends, so check the result in the logs and in SharePoint.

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
  meltano.yml          # Meltano project: utility and job
  .env.example         # Template for your credentials
  CONTRIBUTING.md      # How to change and test this example
  data/
    reports/           # Sample files to upload
      sales.csv
      summary.json
  plugins/
    utilities/         # Lock file: the utility's settings and commands
  output/              # Created at runtime; gitignored
```

## Key config notes

### sharepoint — the lock file

```yaml
utilities:
- name: sharepoint
  variant: meltanolabs
  config:
    remote_path: meltano-examples/sharepoint-utility  # Folder in the document library
```

The plugin's settings, commands and pinned version come from `plugins/utilities/sharepoint--meltanolabs.lock`, so `meltano.yml` only holds what is specific to this project. To use the utility in your own project, copy the lock file as well, or see [how it is generated](./CONTRIBUTING.md#updating-the-lock-file).

`remote_path` is relative to the root of the document library, so leave out the library name.

### sharepoint-outbound and sharepoint-inbound — one folder each

```yaml
- name: sharepoint-outbound
  inherit_from: sharepoint
  config:
    local_path: data/reports  # Upload from here
- name: sharepoint-inbound
  inherit_from: sharepoint
  config:
    local_path: output        # Download to here
```

Both [inherit](https://docs.meltano.com/concepts/plugins#plugin-inheritance) the credentials and `remote_path` from `sharepoint`, so `list` and `download` see what `upload` sent. Only `local_path` differs.

### Credentials

Meltano reads `SHAREPOINT_*` variables from `.env`, which is gitignored. Values set there also override `meltano.yml`, for example `SHAREPOINT_REMOTE_PATH` to use a different folder.

See the utility's [full list of settings](https://github.com/MeltanoLabs/utility-sharepoint#settings) for file patterns, sub-folders and other sign-in methods.

### The job

```yaml
jobs:
- name: sharepoint-round-trip
  tasks:
  - sharepoint-outbound:upload sharepoint:list sharepoint-inbound:download
```

`meltano run sharepoint-round-trip` is shorthand for `meltano run sharepoint-outbound:upload sharepoint:list sharepoint-inbound:download`. The steps run in order, and the job stops if one fails.
