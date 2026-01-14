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
- You have to push the tag too, so that the CI can kicks in and deploy the extension to the Marketplace and also release under github releases tab

> To release to the marketplace you need to renew the Azure pipeline token once every year and set it to the secrets on github repository settings

### Pre-release flow

VS Code marketplace does not support RC or other releases that don't follow major.minor.patch format. The alternative we found is to effectively define a version as `pre-release` and use that.

```
git tag -a v1.10.5-rc.1 -m “Release candidate 1 for version 1.10.5”
git push origin v1.10.5-rc.1
```

NOTE: For pre-release, don’t need to do yarn —version —patch but consider that CI will extract version from tag so can’t do `v1.10.5-rc.1` and `v1.10.5-rc.2` which are effectively the same version.