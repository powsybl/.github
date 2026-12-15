# Branching and Release strategy

The following page exposes our branching and release strategy.

## Protected branches

Some branches are protected in our repositories.

Points below detail the policy that determines in our repositories which branches are protected.

### Main branch

The default branch is named `main` and is protected. Commits can be merged only via pull requests passing different checks:
- Compiling through Ubuntu OS, macOS and Windows OS without failing
- Having a testing coverage greater than 90% for powsybl-network-analysis and powsybl-diagram, 80% for the other repositories
- Succeeding in Sonarcloud checks without blocking failures (rules available [here](https://sonarcloud.io/organizations/powsybl-ci-github/rules))
- At least one reviewer, different from the pull request's author, must have approved the pull request
- Each commit must be signed correctly
- WIP status must be cleared

### Release branches

Release branches, which pattern is  `release-v*.*.0`, are created from the corresponding tag `v*.*.0` each time a corrective release is needed.
Only [maintainers](MAINTAINERS.md) can create or force-push into these branches.
Other members must create a pull request to do push into these branches and pass the same checks as the `main` branch.
These branches are always up to the most recent patch of the release.

### Integration branches

There are two different types of integration branches:
- Branches that are created to support a specific major feature or to adapt to a major breaking change present in a SNAPSHOT release of another PowSyBl repository; their pattern is `integration/<other_repository_name>-<SNAPSHOT_release>` or `integration/<major_feature_name>`
- Branches used to prepare a new XIIDM version, which means updating of several files that can be awkward to review. Their pattern can be `evolution_xiidm/<xiidm_version>` or `xiidm_version_<xiidm_version>`

Only [maintainers](MAINTAINERS.md) can create or force-push into these branches.
Other members must create a pull request to do push into these branches and pass the same checks as the `main` branch.

## Release cycle

A new release train of the framework occurs roughly every two or three months.

In the case of structural issues, corrective releases can also be published for some repositories.
Users' demand motivates these corrective releases, so don't hesitate to [contact us](https://www.powsybl.org/pages/community/).

There is also always a possibility to release a module outside this agenda if necessary,
please [contact us](https://www.powsybl.org/pages/community/) for further discussion.

A few weeks before the release train, one or two release candidates of [powsybl-core](https://github.com/powsybl/powsybl-core) are
usually published and available for testing and migration of dependent repositories.
A release candidate should be up for at least one week before the release is published.
On average, it is up for two weeks.

Our release train consists of the release of:
- [powsybl-core and its submodules](https://github.com/powsybl/powsybl-core)
- [powsybl-network-analysis](https://github.com/powsybl/powsybl-network-analysis)
- [powsybl-diagram and its submodules](https://github.com/powsybl/powsybl-diagram)
- [powsybl-dynawo and its submodules](https://github.com/powsybl/powsybl-dynawo)
- [pypowsybl](https://github.com/powsybl/pypowsybl)
- [powsybl-entsoe and its submodules](https://github.com/powsybl/powsybl-entsoe)
- [powsybl-open-rao and its submodules](https://github.com/powsybl/powsybl-open-rao)

For each released repository:
- a release note is written by one of the repository's committers
- in case of breaking changes, a migration guide is written by one or several of the repository's developers
- its latest version is updated in [powsybl-dependencies](https://github.com/powsybl/powsybl-dependencies)

Once all the repositories have been released
- [powsybl-dependencies](https://github.com/powsybl/powsybl-dependencies) is released
- its latest version is updated in [powsybl-starter](https://github.com/powsybl/powsybl-starter)
- its latest version is updated in [powsybl-distribution](https://github.com/powsybl/powsybl-distribution)
  - a `Release CI` GitHub workflow run produces a zipped file (`powsybl-distribution-xxx.zip`) which must be attached to the release
- its latest version is updated in [powsybl-integration-test](https://github.com/powsybl/powsybl-integration-test)

Then, a communication on the LFE mailing list [powsybl-announce](https://lists.lfenergy.org/g/powsybl-announce/)
is done by one of PowSyBl's committers to announce the new release train.

If at some point, you are interested in the release of one of our other repositories,
don't hesitate to [contact us](https://www.powsybl.org/pages/community/) to discuss it. We ensure the release of our most
used components but this check list can evolve as users' demand does.

You can also participate in our [TSC meetings](https://lists.lfenergy.org/g/powsybl-tsc/) for your voice to be heard.

After a release train is published, a new date for the next release train is fixed.

## Releasing a repository: a guide

### Prerequisites

To release a PowSyBl repository, you must first:
- be a maintainer of the repository you wish to release
- have a Sonatype JIRA account that can be created [here](https://issues.sonatype.org/secure/Signup!default.jspa)
- have rights to upload artefacts with the group ID `com.powsybl`; this must be achieved by having a current maintainer asking the Central Team to grant you these rights
- have a PGP/GPG key to sign your release; the complete documentation is available [here](https://central.sonatype.org/pages/working-with-pgp-signatures.html)
  - If you are behind a proxy, you may encounter problems to publish your key. In that case, add `--keyserver-options "http-proxy=$http_proxy"` to your `gpg --send-keys` command
- configure the server in your maven settings (by default in your `~/.m2/settings.xml` file):
```xml
<servers>
         ...
         <server>
             <id>central</id>
             <username>SONATYPE_TOKEN_USER</username>
             <password>SONATYPE_TOKEN_PASSWORD</password>
         </server>
</servers>
```
(See [Sonatype publishing guide](https://central.sonatype.org/publish/generate-portal-token/) to generate your token.)
- add the PGP/GPG key to your GitHub account:
  
  1. Start by fetching the public id of the GPG key you want to use:
  
  ```shell
  $ gpg --list-secret-keys --keyid-format=long
  ```
  2. Generate the key to the ASCII armor format, which is the accepted GitHub format:
  
  ```shell
  $ gpg --armor --export <key_ID>
  ```
  
  3. Copy-paste the output of the previous command into GitHub (your profile > SSH and GPG keys):
  
  ```shell
  -----BEGIN PGP PUBLIC KEY BLOCK-----
  
  ...
  
  
  -----END PGP PUBLIC KEY BLOCK-----
  ```


### Generating a release tag

For the sake of the demonstration, the repository to be released will be called `powsybl-repo` below.

<details>
<summary>Main release case</summary>

#### Main release case

##### Retrieve the repository
Start by updating your main branch to the latest version:
```shell
$ cd powsybl-repo
$ git checkout main
$ git pull
```

##### Check the project's consistency
Make sure that you are not using an RC or SNAPSHOT version of the PowSyBl dependencies.
Using the following command, you should only have your repo version:
```shell
$ git grep -B2 -E "SNAPSHOT|-RC" pom.xml | less
$ # You should not have RC or SNAPSHOT versions (except your own repo's one)
```
If it is not the case, then the bump of the dependencies should be done prior to releasing, in a regular pull request.

Run the following commands to check that the unit tests run successfully and that the javadoc can be properly generated: 
```shell
$ mvn dependency:purge-local-repository
$ mvn clean package -Prelease
```

If the README contains POM examples, they should be updated with the correct versions for the project being released and its dependencies. This update must be included in the bump version commit or in a prior commit so that it is included in the release tag.

##### Create the temporary branch and the PR
Create your temporary branch preparing to the release X.Y.0 and add a commit bumping to your release version.
```shell
$ git checkout -b tmp_prepare_release
$ mvn versions:set -DnewVersion=X.Y.0
$ git commit -s -a -S -m "Bump to vX.Y.0"
$ git push -u origin tmp_prepare_release
$ # Then create a PR for tmp_prepare_release
```

Create a pull request from your temporary branch into the `main` branch.  
In its description, use the following message (don't forget to change the vX.Y.0 by your version number):
```markdown
> [!WARNING]
> **DO NOT** squash the commits, merge with fast-forward locally

<br/>

**Please check if the PR fulfills these requirements**
<!-- please use `'[x]'` to check the checkboxes, or submit the PR and then click the checkboxes -->
- [X] The commit message follows our guidelines


**What kind of change does this PR introduce?**
<!-- Bug fix, feature, docs update, ... -->
Prepare release vX.Y.0

**Other information**:
:warning: **DO NOT** squash the commits, merge with fast-forward locally
```

Wait until all the CI criteria are fully validated. Then add a commit for your next snapshot version.
You can then push again.

```shell
$ mvn versions:set -DnewVersion=X.Y+1.0-SNAPSHOT
$ git commit -s -a -S -m "Bump to vX.Y+1.0-SNAPSHOT"
$ git push
```

Tag another maintainer as a reviewer to your pull request so they can approve it.

##### Locally merge (fast-forward) the PR
Once it is approved, locally merge it by following these steps:
```shell
$ # The PR should be reviewed and approved
$ git checkout main
$ git pull
$ git merge --ff tmp_prepare_release
$ git push
```

##### Create the tag
After that, create your tag:
```shell
$ git log --oneline -2
$ # Retrieve the commit hash of the second line, and use it in the following instruction
$ git tag -s vX.Y.0 <hash of the corresponding commit (bumping to vX.Y.0)>
$ git push origin vX.Y.0
```
NB: the tag must respect the pattern `vX.Y.0`.

You can then publish a Release note pointing to your newly created tag. 

Please make sure that your release note is comprehensive to all new features and bug fixes of the release and that the migration guide has been updated if necessary.

You shall then follow the steps described below in [Publishing a release](#publishing-a-release).

</details>


<details>
<summary>Corrective release case</summary>

#### Corrective release case

Please note that there are some differences in the process when you're publishing a corrective release or a patch, which version respects the pattern `vX.Y.Z` with Z different from 0.

You should work from the `release-vX.Y.0` branch.
- If no patch was previously released for the `vX.Y.0` version, retrieve the `vX.Y.0` tag and initialize the `release-vX.Y.0` branch:
```shell
$ git checkout tags/vX.Y.0
$ git checkout -b release-vX.Y.0
$ git push -u origin release-vX.Y.0
```
- otherwise, if the branch already exists:
```shell
$ git checkout release-vX.Y.0
$ git pull
```

Next, create a new branch to receive the commits for the new version, and open the new release:
```shell
$ git checkout -b tmp_prepare_release
$ mvn versions:set -DnewVersion=X.Y.Z-SNAPSHOT
$ git commit -s -a -S -m "Bump to vX.Y.Z-SNAPSHOT"
$ git push -u origin tmp_prepare_release
$ # Then create a PR for tmp_prepare_release into release-vX.Y.0
```

Create a pull request to merge the `tmp_prepare_release` **into `release-vX.Y.0`** (**not main**).  

In its description, use the following message (don't forget to change the vX.Y.Z by your version number):
```markdown
> [!WARNING]
> **DO NOT** squash the commits, merge with fast-forward locally

<br/>

**Please check if the PR fulfills these requirements**
<!-- please use `'[x]'` to check the checkboxes, or submit the PR and then click the checkboxes -->
- [X] The commit message follows our guidelines


**What kind of change does this PR introduce?**
<!-- Bug fix, feature, docs update, ... -->
Prepare release vX.Y.Z

**Other information**:
:warning: **DO NOT** squash the commits, merge with fast-forward locally
```

Wait until all the CI criteria are fully validated.

You can then cherry-pick **one by one** the commits of your patch.
Before pushing another commit, make sure the previous `docs/readthedocs.org:...` job is finished:
```shell
$ git cherry-pick -S -x <commit_hash>
$ git push
$ # Wait for the "docs/readthedocs.org:..." job is finished
$ # Then loop on these instructions until all the commits are pushed
```
Then, bump to the patched version:
```shell
$ mvn versions:set -DnewVersion=X.Y.Z
$ git commit -s -a -S -m "Bump to vX.Y.Z"
$ git push
```

Tag another maintainer as a reviewer to your pull request so they can approve it.

Once it is approved, locally merge it by following these steps:
```shell
$ # The PR should be reviewed and approved
$ git checkout release-vX.Y.0
$ git pull
$ git merge --ff tmp_prepare_release
$ git push
```

After that, create your tag:
```shell
$ git log --oneline -1
$ # Retrieve the commit hash, and use it in the following instruction
$ git tag -s vX.Y.Z <hash of the corresponding commit (bumping to vX.Y.Z)>
$ git push origin vX.Y.Z
```
NB: the tag must respect the pattern `vX.Y.Z`.

You can then publish a Release note pointing to your newly created tag.

Please make sure that your release note is comprehensive to all bug/security fixes of the corrective release.

You shall then follow the steps described below in [Publishing a release](#publishing-a-release).

</details>


### Publishing a release

#### Verify your workspace is clean
Before creating your local release, please make sure that your local repository state is clean.

The following command MUST return that your **branch is up-to-date** and that there are **no uncommited files**: 
```shell
$ git status
```

#### Package and release

On your repository, checkout to the release tag. You can then package and deploy your release:
```shell
$ git status
$ # Your local repository MUST be clean
$ git checkout tags/vX.Y.0
$ git log --oneline -1
$ # Check that the last commit is indeed the "Bump to X.Y.0" commit
$ mvn dependency:purge-local-repository
$ mvn clean package -Prelease
$ mvn deploy -Prelease -DskipTests
```

Your release will then be deployed in [Sonatype](https://central.sonatype.com/publishing).  
The documentation to publish your component is available [here](https://central.sonatype.org/publish/publish-portal-guide/#publishing-your-components).  

Once all the steps are completed, your release is published in Maven Central and might need a few more minutes to be available.

If an issue occurs at any time during the releasing process, do not hesitate to check [Maven status](https://status.maven.org/) or to contact Sonatype's Central Team.
