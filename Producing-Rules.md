# Producing rules

The `nebula.resolution-rules-producer` plugin is provided to facilitate creation of rule files. This plugin can be used to validate and package rule files. To use, put your rules file in `src/resolutionRules/resolution-rules.json` and execute the packageRules task. If successful, a jar with the validated rules file will be placed in your build directory. For specifying more than one source file, see documentation below.

## Usage

```groovy
buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath 'com.netflix.nebula:gradle-resolution-rules-plugin:1.4.0'
    }
}

apply plugin: 'nebula.resolution-rules-producer'
```

Or using the Gradle plugin portal:

```groovy
plugins {
    id 'nebula.resolution-rules-producer' version '1.4.0'
}
```

Once configured, run the following:

    $ ./gradlew packageRules

## Customizing rule file locations

```groovy
checkResolutionRulesSyntax {
    rules files('./alternative-rules.json', './src/rules/moreRules.json')
}
```

Prefix the rule filename with `optional-` to make a rules filename optional, and prevent it from being applied by default.

# Dependency rules types

## Replace
 
Replace rules cause dependencies to be replaced with one at different coordinates, if both dependencies are present, avoiding class conflicts due to coordinate relocations.

## Substitute

Dependency is force replaced with new coordinates, regardless if the new dependency is visible in the graph.

## Deny

Deny rules fail the build if the specified dependency is present, forcing consumers to make a decision about the replacement of a dependency.

Versions are optional, and access to an entire dependency can be denied. This is particularly useful for 'bundle' style dependencies, which fat jar dependencies without shading classes.
 
## Reject 

Reject rules prevent a dependency version from being considered by dynamic version or `latest.*` version calculation. It does not prevent that dependency from being used if it's explicitly requested by the project.

## Align

Align rules allows the user to have a group of dependencies if present to have the same version. Example: if `jersey-core` and `jersey-server` are present make sure they use the same version. By default this will choose the largest version provided among the list.

This rule has different options depending on your use case. `includes` and `excludes` are mutually exclusive, the plugin will error out if both are present in one rule.

##### If you need to skip a rule, you can use this extension

```groovy
nebulaResolutionRules { // If you need to skip a rule 
    skipAlignRules = ['<names>']
}
```

#### Lock only a few dependencies in a group

```json
{
    "align": [
        {
            "group": "example.foo",
            "includes": [ "bar", "baz" ]
        }
    ]
}
```

#### Lock most dependencies in a group, but exclude some

```json
{
    "align": [
        {
            "name": "example",
            "group": "example.bar",
            "excludes": [ "qux", "thud" ]
        }
    ]
}
```

#### Lock all dependencies in a group matching a regular expression

```json
{
    "align": [
        {
            "group": "example.foo.*",
        }
    ]
}
```

#### Lock all dependencies, including those matching a regular expression

```json
{
    "align": [
        {
            "group": "example.foo",
            "includes": [ "(bar|baz)" ]
        }
    ]
}
```

## Exclude

Exclude rules excludes a dependency completely, similar to deny, but does not support a version and silently removes the dependency, rather than causing an error.
