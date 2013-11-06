## Prerequisites
You need:
- a Sonatype account (to create one, visit https://issues.sonatype.org/)
- developer rights for the `net.automatalib` group at [Sonatype OSSRH][1] (contact Malte Isberner for this purpose)
- a GPG command line client
- GPG keys and have your public key uploaded to hkp://pool.sks-keyservers.net/ ([instructions][2])

## Assumptions
For this howto, we make the following assumptions:
- the current version of the current development snapshot is `1.2.3-SNAPSHOT`, the intended release version is `1.2.3`.
- the following development version is `1.2.4-SNAPSHOT` (minor upgrade: `1.3.0-SNAPSHOT`, major upgrade: `2.0.0-SNAPSHOT`)

## Process Walkthrough

### Staging a release
```
mvn release:clean
mvn release:prepare -DreleaseVersion=1.2.3 -DdevelopmentVersion=1.2.4-SNAPSHOT -Dtag=automatalib-1.2.3

[1]: https://oss.sonatype.org/
[2]: https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven