Dependency rules are read from the `resolutionRules` configuration. Zip and jar archives are supported, as are flat JSON files. JSON files within archives can at any directory level, and more than one json file can be provided.

```groovy
dependencies {
    resolutionRules files('local-rules.json')
    resolutionRules 'com.myorg:resolution-rules:latest.release'
}
```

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

## Dependency Lock Compatibility

To use [nebula.dependency-lock](https://github.com/nebula-plugins/gradle-dependency-lock-plugin) with this plugin, apply `nebula.dependency-lock` later than the resolution rules plugin.