# v5.1.5 Release Notes

Covers `v5.1.4..v5.1.5`.

## Highlights

- **Base64 intrinsics mitigation removed.** The `-XX:-UseBASE64Intrinsics`
  mitigation for the OpenJDK Base64 decoder flaw (CVE-2026-114938), added in
  `v5.1.3` and already inert for the fixed JREs shipped in `v5.1.4`, is now gone
  completely. All OpenJDK (BellSoft Liberica) JREs in the buildpack contain the
  fix, so the mitigation code, its opt-outs (`base64_intrinsics_mitigation`) and
  the staging warning are removed. A JRE older than the fixed releases that is
  pinned or added by hand no longer gets the option
  ([#1567](https://github.com/cloudfoundry/java-buildpack/pull/1567), reverts
  [#1561](https://github.com/cloudfoundry/java-buildpack/pull/1561)).
- **Java 8 TLS regression fixed for the security providers.** On Java 8 the
  Container Security Provider and Luna Security Provider wrote
  `-Djava.ext.dirs=<provider>:$JAVA_HOME/jre/lib/ext:$JAVA_HOME/lib/ext` into
  their `.opts` files. Those files are expanded by `profile.d/00_java_opts.sh`,
  which is sourced before `JAVA_HOME` is exported, so `$JAVA_HOME` expanded to an
  empty string and the JRE's own extensions (SunJCE, SunEC, ...) were not loaded —
  every TLS handshake failed with `SSLHandshakeException: No negotiable cipher
  suite`. The JRE extension directories are now resolved at staging time from
  `JAVA_HOME`, mirroring the Ruby buildpack behaviour, and nested JRE layouts are
  handled too ([#1572](https://github.com/cloudfoundry/java-buildpack/pull/1572)).

## New features

- **Opt-in `memory_calculator.xms_equals_xmx`.** Set
  `{memory_calculator: {xms_equals_xmx: true}}` in `JBP_CONFIG_<JRE>_JRE` (for
  example `JBP_CONFIG_OPEN_JDK_JRE`) to forward `--xms-equals-xmx` to the memory
  calculator, pinning the initial heap to the maximum heap. It is disabled by
  default; the flag is only passed when enabled, because memory-calculator
  releases older than `4.3.0` exit with `unknown flag`
  ([#1579](https://github.com/cloudfoundry/java-buildpack/pull/1579), refs
  [#1377](https://github.com/cloudfoundry/java-buildpack/issues/1377)). The
  setting is read during staging, so restage the app after changing it.

## Dependency updates

JRE: no changes over `v5.1.4` (OpenJDK, Zulu and SapMachine stay as shipped in
`v5.1.4`).

Frameworks and containers:

| Dependency | Change |
|------------|--------|
| memory-calculator | `4.1.0`, `4.2.0` → `4.3.0` (adds `--xms-equals-xmx`) |
| azure-application-insights | `3.7.10` → `3.7.11` |
| contrast-security | `6.37.0` → `6.41.0` |
| datadog-javaagent | `1.69.0` → `1.70.0` |
| elastic-apm-agent | `1.57.1` → `1.57.2` |
| google-stackdriver-profiler | `0.4.0` → `0.5.0` |
| java-cfenv | 3: `3.5.3` → `3.5.4`; 4: `4.0.2` → `4.0.3` |
| jrebel | `2026.4.1` → `2026.4.2` |
| newrelic | `9.5.0` → `9.6.0` |
| open-telemetry-javaagent | `2.33.1` → `2.34.0` |
| postgresql-jdbc | `42.7.14` → `42.7.15` |
| sealights-agent | `4.0.2844` → `4.0.2854` |
| splunk-otel-javaagent | `2.33.1` → `2.34.0` |
| tomcat | 9: `9.0.124` → `9.0.125`; 10.1: `10.1.62` → `10.1.63`; 11: `11.0.29` → `11.0.30` |

## Documentation and tests

- The OpenJDK JRE documentation drops the Base64 mitigation section and documents
  `memory_calculator.xms_equals_xmx`
  ([#1567](https://github.com/cloudfoundry/java-buildpack/pull/1567),
  [#1579](https://github.com/cloudfoundry/java-buildpack/pull/1579)).
- Manifest tests now reject floating `/latest/` download URIs. Google republishes
  the content behind a floating URI without changing it, which breaks the pinned
  `sha256` and lets the packager reuse a stale cached download; a short Version
  section was added to the Stackdriver profiler doc
  ([#1574](https://github.com/cloudfoundry/java-buildpack/pull/1574)).
- Integration helper now copies directory entries when adding a file to a jar
  ([#1577](https://github.com/cloudfoundry/java-buildpack/pull/1577)).
- Added the release notes of `v5.1.4` to the repository
  ([#1570](https://github.com/cloudfoundry/java-buildpack/pull/1570)).

## Known issues

- The New Relic agent is installed but never attached to the JVM (since `v5.0.4`).
  The fix is in the dependency pipeline, not in this buildpack
  ([#1542](https://github.com/cloudfoundry/java-buildpack/issues/1542),
  cloudfoundry/buildpacks-ci#714).
