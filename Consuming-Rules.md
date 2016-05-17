# Consuming rules

Dependency rules are read from the `resolutionRules` configuration. Zip and jar archives are supported, as are flat JSON files. JSON files within archives can at any directory level, and more than one json file can be provided.

```groovy
dependencies {
    resolutionRules files('local-rules.json')
    resolutionRules 'com.myorg:resolution-rules:latest.release'
}
```
## OSS rules

We produce a rules for dependencies found in Maven Central and other public repositories, to use those rules in your project add:

```groovy
dependencies {
    resolutionRules 'com.netflix.nebula:gradle-resolution-rules:latest.release'
}
```

See the [resolution-rules project](https://github.com/nebula-plugins/gradle-resolution-rules) for details of the rules, and instructions on how to enable optional rule sets.

## Excluding rules

Rules may be excluded by filename, omitting the `.json` extension:

```groovy
nebulaResolutionRules {
    exclude = ['local-rules']
}
```

## Including optional rules

Optional rules files are prefixed with `optional-`, and must be included explicitly, omitting the `.json` extension from the filename:

```groovy
dependencies {
    resolutionRules files('optional-local-rules.json')
}

nebulaResolutionRules {
    include = ['optional-local-rules']
}
```
