How to update `lib/describe-metadata-result.json`?

```console
$ force-dev-tool fetch
$ force-dev-tool info | jq '.describeMetadataResult' > /tmp/describe-metadata-result.json
$ cp /tmp/describe-metadata-result.json ./lib/describe-metadata-result.json
```