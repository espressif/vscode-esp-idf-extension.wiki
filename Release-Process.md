# Release Process

This wiki describes how we release a new version to the public.

- Update the `CHANGELOG.md` file, and then push it to the master (after peer review)
- When you're ready to release in your local system checkout and pull the latest changes of the `master` branch
- Then run the following command based on the type of the release, this will create a commit and tag that commit with `vx.y.z` sem. ver., based on the flag passed to the command.

   | Release Type | Command |
   |---|---|
   |__Patch__|`yarn version --patch`|
   |__Minor__|`yarn version --minor`|
   |__Major__|`yarn version --major`|

- You can now push the commit using this command `$ git push origin master`
- You have to push the tag too, so that the CI can kicks in and deploy the extension to the Marketplace and also release under github releases tab.
- A Release draft will be created and the maintainer should add changelog information and publish the draft for the new release to be visible in https://github.com/espressif/vscode-esp-idf-extension/releases

Example patch release. This will increase patch in v<major>.<minor>.<patch>, push it to GitHub and push the new version tag in GitHub (vx.x.x). On the repository, when a tag of form vx.x.x is added a Release workflow is triggered which will publish the extension to marketplace for VS Code and OpenVSX.

```
yarn version --patch
git push
git push -tag 
```

> To release to the marketplace you need to renew the Azure pipeline token once every year and set it to the secrets on github repository settings

### Pre-release flow

VS Code marketplace does not support RC or other releases that don't follow major.minor.patch format. The alternative we found is to effectively define a version as `pre-release` and use that.

```
git tag -a v1.10.5-rc.1 -m “Release candidate 1 for version 1.10.5”
git push origin v1.10.5-rc.1
```

NOTE: For pre-release, don’t need to do yarn —version —patch but consider that CI will extract version from tag so can’t do `v1.10.5-rc.1` and `v1.10.5-rc.2` which are effectively the same version.

On this repository, when a tag of form v*.*.*-rc.* is added a Prerelease workflow is triggered which will 

1) Update the package.json on the workflow to the one given in the tag, extracting only the major.minor.patch from the tag.
2) publish the extension to marketplace for VS Code and OpenVSX with updated version in package.json. This will NOT work if the extension version already exists in the marketplace.