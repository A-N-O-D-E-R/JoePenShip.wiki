Releases are published to **Maven Central** by the GitHub Actions workflow
[`.github/workflows/release.yml`](https://github.com/A-N-O-D-E-R/JoePenShip/blob/master/.github/workflows/release.yml).

## Cutting a release

```bash
git tag v0.1.0
git push origin v0.1.0
```

Pushing a `v*` tag triggers the workflow, which:

1. Sets up Temurin JDK 25 with the `central` Maven server credentials and the GPG signing key.
2. Strips the `v` prefix and runs `mvn versions:set -DnewVersion=<version> -DprocessAllModules`
   (the committed version stays `-SNAPSHOT`; only the CI build uses the release version).
3. Runs `mvn clean deploy -P central -DskipTests`.
4. Attaches every `**/target/*.jar` and `*.pom` to a GitHub release for the tag.

## The `central` Maven profile

Defined in the root `pom.xml`, active only with `-P central`:

| Plugin | Purpose |
|---|---|
| `maven-source-plugin` | Attaches `-sources.jar` (required by Central). |
| `maven-javadoc-plugin` | Attaches `-javadoc.jar` (required by Central). `doclint` is off so missing Javadoc does not fail the build. |
| `maven-gpg-plugin` | Signs every artifact (`--pinentry-mode loopback` for non-interactive CI). |
| `central-publishing-maven-plugin` | Uploads to the Sonatype Central Portal, auto-publishes and waits until published. |

The root POM also carries the metadata Central requires: `url`, `licenses`, `developers`, `scm`.

## Required repository secrets

| Secret | Value |
|---|---|
| `CENTRAL_USERNAME` | Central Portal user token username |
| `CENTRAL_PASSWORD` | Central Portal user token password |
| `GPG_PRIVATE_KEY` | ASCII-armored private key (`gpg --armor --export-secret-keys <id>`) |
| `GPG_PASSPHRASE` | Passphrase of that key |

The public key must be published to a keyserver (e.g. `keyserver.ubuntu.com`) for Central to
verify signatures.

## Before the first release

- The `groupId` must be a namespace verified on the Central Portal for your account.
- Every module listed in the root `<modules>` must exist, or the reactor build fails.

## Testing the release build locally

```bash
./mvnw clean verify -P central -Dgpg.skip   # builds sources/javadoc jars without signing
```
