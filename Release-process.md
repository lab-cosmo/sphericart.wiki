Here is how to release a new version of sphericart

1. pick the new version number according to [semantic versionning](https://semver.org/)
2. update the version number in the [`VERSION`](https://github.com/lab-cosmo/sphericart/blob/main/sphericart/VERSION) file, commit and push this change
3. tag the repository with the new version number e.g. `git tag v0.42.1` and push the tag `git push --tags`
4. create a new [github release](https://github.com/lab-cosmo/sphericart/releases/new) for this tag, describing the main user-facing changes
    - this will automatically update the version archived on zenodo
5. TODO: get wheels from CI
6. TODO: upload wheels to PyPI
