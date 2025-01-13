## Manual snapshop release

### ⚠️ DISCLAIMER: A manual snapshot release from a local environment requires that you are authenticated as `@sebgroup` on NPM.

A manual snapshot release can be done from your local environment by running the following commands in order:

### Run in order:
1. `yarn changeset`
2. `yarn changeset version --snapshot [your-tag]`
3. `yarn build:libs`
4. `yarn changeset publish --no-git-tag --snapshot --tag [your-tag]`

***Note:*** Including a tag is important. If this is omitted, the snapshot package will get published under the `@latest` tag, and will become the default installation candidate.