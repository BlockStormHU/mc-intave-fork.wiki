# Building from Source

This fork has no prebuilt releases, so building it yourself is the normal way to get it.

## What you need

- **git.** Download the code with `git clone`, not as a ZIP file. The build reads the commit hash with git and fails
  outside a git checkout.
- **JDK 21 or newer** to run Gradle (CI uses Temurin 21). The build compiles with a **JDK 25 toolchain**. If JDK 25
  is not installed, Gradle downloads it automatically (foojay toolchain resolver).
- **Internet access** for Gradle, the Maven repositories, the toolchain download, and the GitHub API (see below).
- **Disk space:** the repository includes about 680 MB of server jars in `libs/`, which are needed to compile.

## Build

```bash
git clone https://github.com/BlockStormHU/mc-intave-fork.git
cd Intave
./gradlew build
```

On Windows, use `gradlew.bat build`.

`build` also runs the unit tests. To skip them, use `./gradlew build -x test`.

### Output

Both jars are in `build/libs/`:

| File | Contents |
|---|---|
| `build/libs/Intave.jar` | Plugin without libraries; downloads them from Maven Central on its first start |
| `build/libs/Intave-bundled.jar` | Plugin with all libraries included |

Install only one of them. See [Installation](Installation#which-jar).

### Version string

The version is `<last git tag>-<short commit hash>`. This fork has no tags, so a build of this fork is named, for
example, `dev-snapshot-67ffe915`. Staff therefore get an "unlisted version" notice on join. See
[Installation](Installation#after-the-first-start).

### GitHub API rate limit

To fill in the `authors` list of `plugin.yml`, the build asks the GitHub API for upstream's contributors. Without a
token, GitHub allows only a few requests per hour from one IP address. If you hit the limit, the build stops with
*"GitHub contributor lookup failed"*. Set a token and run it again:

```bash
export GITHUB_TOKEN=<a GitHub token>   # GH_TOKEN also works
./gradlew build
```

## What CI does

The [`release.yml`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/.github/workflows/release.yml) workflow runs
the same `./gradlew build` on every push and pull request to `master`. It uploads `Intave.jar` and
`Intave-bundled.jar` as run artifacts, which GitHub keeps for 7 days. The nightly-build, Modrinth and Hangar publishing
steps in that file run only in the upstream repository (`intave/intave`), not in this fork.

[`tests.yml`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/.github/workflows/tests.yml) starts a real Paper
server for every version in the test matrix and runs Intave's self-test on it. To run it locally:

```bash
./gradlew testPaper1_21_7        # one version; dots become underscores
./gradlew testAllPaperVersions   # every version
```

## Developing

For running a test server from the IDE (`runPaper<version>` tasks), the code structure and the contribution rules, see
upstream's [Development section](Original-README#development) and the
[`docs/`](https://github.com/BlockStormHU/mc-intave-fork/tree/master/docs) folder. Bug fixes that are not specific to this fork
are best sent upstream to [intave/intave](https://github.com/intave/intave).
