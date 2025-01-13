## Manual snapshop release

A manual snapshot release can be done from your local environment. However this requires that you are authenticated as @sebgroup on NPM. To create a snapshop release, run the following commands in order:

### Run in order:
1. `yarn changeset`
2. `yarn changeset version --snapshot [your-tag]`
3. `yarn build:libs`
4. `yarn changeset publish --no-git-tag --snapshot`