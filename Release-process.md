### Pre release tasks

- Merge all pull requests relating to the given release
- Make sure to update all component status labels
  - remove labels from previous minor releases
  - add labels for all new and updated features in current release
  - make sure labels are updated in sidebar, component docs pages, component status page
- Choose the correct version number, following the conventions of [semver](https://semver.org/) based on the changes included in the release
  - <code>\_.\_.**X**</code>: use a patch release when the release is only bugfixes,
  - <code>\_.**X**.\_</code>: use minor release if there are any added features (new components or new variants/modifiers to existing components)
  - <code>**X**.\_.\_</code>: any big breaking changes should happen in major release (they should happen rarely and be carefully planned)
- Update version of the framework in relevant places:
  - bump current version in [package.json](https://github.com/canonical-web-and-design/vanilla-framework/blob/master/package.json)
  - bump version in [scss/_settings_system.scss](https://github.com/canonical-web-and-design/vanilla-framework/blob/master/scss/_settings_system.scss)
  - update [docs/index.md](https://github.com/canonical-web-and-design/vanilla-framework/blob/master/docs/index.md) to add new version to list of latest revisions
- On [GitHub releases page](https://github.com/canonical-web-and-design/vanilla-framework/releases) update latest draft automatically created by Release Drafter
  - make sure automatic version is correct
  - clean up the log from unnecessary lines, move changes to relevant section if it didn't happen automatically based on labels, reword the changes for better readability

### Release

- Pull locally latest version from master
- `./run build`
  - make sure everything builds without any errors
- `./run test`
  - make sure all test pass

#### Release on GitHub

- Publish the latest release on [Github](https://github.com/canonical-web-and-design/vanilla-framework/releases/) with the new version number and add the release notes you created earlier.
  - Make sure to mark the release as a pre-release if it's an Alpha or Beta

#### Release to NPM

- Update your local tags with `git fetch --tags`
- Check out the tag with `git checkout TAGNAME`
- Publish the package with `npm publish` and check that your new release appears on the [NPM website](https://www.npmjs.com/package/vanilla-framework)


#### Release to assets server  

- `./run build`
- `upload-assets --url-path vanilla-framework-version-X.X.X.min.css build/css/build.css`


### Deploy docs.vanillaframework.io

- [Deploy to staging](https://jenkins.canonical.com/webteam/view/vanilla-framework/job/docs.vanillaframework.io-staging/build) (The use the master branch or tag that you created above)
- Make note of the image tag (It will be in the staging deploy output and will be in this format: `Image: prod-comms.docker-registry.canonical.com/docs.vanillaframework.io:XXXXXX-XXXXXX`
- Test the [staging build](https://docs.staging.vanillaframework.io/)
- [Deploy to production](https://jenkins.canonical.com/webteam/view/vanilla-framework/job/docs.vanillaframework.io-production/build)

### Deploy vanillaframework.io

- Only deploy the site if the release you have prepared is a full release (i.e., not an alpha or beta build)
- Staging should be automatically deployed when merged.
  - [Deploy the site to staging](https://jenkins.canonical.com/webteam/view/vanilla-framework/job/vanillaframework.io-staging/)
- Check the [staging site](https://staging.vanillaframework.io/)
- Deploy to production on http://releases.demo.haus/
  - or [Deploy the site to production directly on jenkins](https://jenkins.canonical.com/webteam/view/vanilla-framework/job/vanillaframework.io-production/)

### Promotion
- New releases should be announced on newsletter via MailChimp
- New releases should be announced on the [@vanillaframewrk twitter account](https://twitter.com/vanillaframewrk)
  - this should happen automatically when newsletter is sent
- Major and minor releases should also be announced in detail on the [ubuntu blog](https://blog.ubuntu.com/)