# Contributing to the sharepoint-utility example

This covers changes to this example. For the repo-wide guidelines, see the [main contributing guide](../CONTRIBUTING.md). To change the utility itself, go to [MeltanoLabs/utility-sharepoint](https://github.com/MeltanoLabs/utility-sharepoint).

## Making a change

1. Create a branch, and edit `meltano.yml` or the sample files in `data/reports/`.
2. Test it using the steps below.
3. Update `README.md` if the commands, settings or output changed.
4. Open a pull request.

## Testing

Without SharePoint access, check that the project installs and finds the sample files:

```bash
meltano install
meltano invoke sharepoint:upload --dry-run
```

With access to a test site, run the whole pipeline and compare the files. `diff` should print nothing:

```bash
rm -rf output
meltano run sharepoint-round-trip
diff -r data/reports output
```

Say in your pull request which of these you ran.

## Updating the utility version

1. Find the latest version on the [releases page](https://github.com/MeltanoLabs/utility-sharepoint/releases).
2. Change the tag at the end of `pip_url` in `meltano.yml`, and the version in `README.md`.
3. Run `meltano install --clean`, then test again.

## Guidelines

- **Never commit `.env`** or real tenant IDs, site URLs or secrets. Put placeholders in `.env.example`.
- **Keep sample files small and made up.** Do not use customer data.
- **Keep it to one idea:** upload, list and download. Put a different use case in its own example.
