# Troubleshooting

## force-dev-tool fetch throws `UNKNOWN_EXCEPTION: invalid parameter value`
```console
$ force-dev-tool fetch
Fetching from remote mydev
Error: [mydev]: sf:UNKNOWN_EXCEPTION: UNKNOWN_EXCEPTION: invalid parameter value
```

Please update `.forceignore` to ignore metadata types that are causing this error on listing metadata (see example below) and run `force-dev-tool fetch --use-forceignore`.

```text
# MavensMate: Unrecognized package.xml metadata type: XXX. See XXXs instead
AssignmentRule/*
AutoResponseRule/*
ManagedTopic/*
MatchingRule/*
````
