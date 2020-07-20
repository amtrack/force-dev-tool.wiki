`lib/describe-metadata-result.json` is being used for offline operations (e.g. the `changeset` command) that are not related to any remote. Therefore i created a developer edition and enabled as many features as possible.
To update `lib/describe-metadata-result.json` for a newer API version run:

```console
$ # create a scratch org
$ sfdx force:org:create -f config/project-scratch-def.json -a force-dev-tool-dev -s
$ # list metadata and sort `metadataObjects` array by `xmlName` property
$ sfdx force:mdapi:describemetadata -u force-dev-tool-dev --json | jq '.result | .metadataObjects|=sort_by(.xmlName)' > ./lib/describe-metadata-result.json
$ npm run fmt
```