# Plugin Migration Record

This document records the Gradle plugin changes made during the Java 11 upgrade.

## Replaced: Scalastyle → Scalafix

**Old plugin**: `org.github.ngbinh.scalastyle:gradle-scalastyle-plugin_2.11:1.0.1`  
**New plugin**: `io.github.cosmicsilence:gradle-scalafix:0.2.6`

The old Scalastyle Gradle integration was replaced by Scalafix, which provides linting (`checkScalafix`) and auto-fix (`scalafix`) tasks. This does not restore all of the old lint checks; the remaining gaps are tracked in `UPGRADE-SUMMARY.md`.

Configuration lives at `repose-aggregator/src/config/styles/.scalafix.conf`. The plugin is applied to leaf subprojects only, with generated, scoverage, test, and integrationTest source sets excluded.

## Retained: HTTP Builder NG

**Plugin**: `gradle.plugin.io.github.http-builder-ng:http-plugin:0.1.1`

The `publishToPackageRepo` task still uploads DEB/RPM packages during `release`.
The build excludes `com.burgstaller:okhttp-digest`, an unavailable JCenter-only transitive
dependency. Package uploads use the default Java HTTP client and basic authentication,
which do not require that optional digest adapter.

## Removed: Gradle Git (org.ajoberstar)

**Old plugin**: `org.ajoberstar:gradle-git:1.7.2`

This plugin is archived and was redundant — the build already uses `com.netflix.nebula:gradle-git-scm-plugin:3.0.1` for Git operations (tagging releases via `scmFactory.create().tag(version)`). No replacement was needed.
