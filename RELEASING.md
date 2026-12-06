# Releasing

Each version gets one GitHub release, tagged with the plain version number (`3.1.5`, not `v3.1.5`). The release holds the changelog and the Helm chart.

The chart's init container clones this repository at the tag matching the chart version (unless `scriptsVersion` is set), so a release's scripts and chart always go out together, and the plain tag must exist before the chart is deployed.

1. In the pull request, bump `version` in `charts/mail-support-scripts/Chart.yaml` to the new version. Merge it.
2. Draft a release on GitHub. Set its tag to the new version, target `main`, and title it with the version.
3. Write the notes: what changed in the scripts and in the chart, and anything an operator must do on upgrade. End with a full changelog link: `https://github.com/ietf-tools/mail-support-scripts/compare/<previous>...<new>`.
4. Publish the release. That creates the tag and starts **Release Charts**, which checks that the chart version matches the tag, attaches `mail-support-scripts-<version>.tgz` to the release, and adds it to `index.yaml` on `gh-pages`.

If **Release Charts** fails, fix the cause and run it again from the Actions tab with the release's tag. It replaces the chart on the release and its entry in the index.
