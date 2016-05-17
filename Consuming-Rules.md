Dependency rules are read from the `resolutionRules` configuration. Zip and jar archives are supported, as are flat JSON files. JSON files within archives can at any directory level, and more than one json file can be provided.

```groovy
dependencies {
    resolutionRules files('local-rules.json')
    resolutionRules 'com.myorg:resolution-rules:latest.release'
}
```

Rules are named using the filename of the rules file, omitting the `.json` extension.

## Including rules

By default, all non-optional rules are applied. To enable only the specified rules, use:

```groovy
nebulaResolutionRules {
    include = ['local-rules']
}
```
## Excluding rules

Rules can be excluded using:

```groovy
nebulaResolutionRules {
    exclude = ['local-rules']
}
```

If `include`s are specified, `exclude` is ignored.

## Including optional rules

Optional rules files are prefixed with `optional-`, and can be enabled using `optional`:
```groovy
dependencies {
    resolutionRules files('optional-local-rules.json')
}

nebulaResolutionRules {
    optional = ['local-rules']
}
```

## Dependency lock compatibility

To use [nebula.dependency-lock](https://github.com/nebula-plugins/gradle-dependency-lock-plugin) with this plugin, apply `nebula.dependency-lock` later than the resolution rules plugin.