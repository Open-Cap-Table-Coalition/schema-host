# OCF schema host

This repository holds the released JSON Schemas of the
[Open Cap Format](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF). GitHub Pages
serves it as `schema.opencaptablecoalition.com`, so each schema is found at the URL in its `$id`:

```text
https://schema.opencaptablecoalition.com/v/<version>/<path>
```

For example, the manifest schema of OCF 1.2.1 is at
<https://schema.opencaptablecoalition.com/v/1.2.1/files/OCFManifestFile.schema.json>.

## Do not edit by hand

The [Publish Schemas][workflow] workflow of the Open Cap Format repository writes everything here.
When an OCF tag such as `v1.2.1` is pushed, it copies that tag's `schema/` folder to `v/1.2.1/`,
rewrites `index.html` and pushes with a deploy key.

A published version does not change. Schemas and cap tables refer to these URLs, so the workflow
refuses a tag whose files differ from the folder already here, and a ruleset stops force pushes to
`main`. To change a schema, release a new OCF version.

Report a problem with a schema, or with this site, in the
[Open Cap Format issues](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/issues).

[workflow]:
    https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/actions/workflows/publish-schemas.yml
