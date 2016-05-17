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
