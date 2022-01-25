Until we've solved [this issue](https://github.com/sebgroup/green/issues/264), we're handling releases manually from the main branch using the following steps:

### 1. Build libraries 

Build all libraries (and skip previously cached builds) using the following command:

```
nx run-many --target=build --all --skip-nx-cache=true 
```

### 2. Update version and dependencies

Once built, you'll find the libraries under `dist/libs/`. Currently you'll need to update each package.json file manually with the version number you'd like to publish as well as the dependencies it might have to others. I.e to publish the following version `1.0.0-beta.4` of Chlorophyll you'd go to that lib and update the package.json to this:

```json
{
  "name": "@sebgroup/chlorophyll",
  "version": "1.0.0-beta.4",
  ...
}
```

Since Chlorophyll dosen't have any dependencies to other libs from Green, we're done with Chlorophyll now. 

Green Angular on the other hand, has a dependency to both Chlorophyll and Extract so we need to update those dependencies as well, to something like this, as we want it to use the latest version of both Chlorophyll and Extract:

```json
{
  "name": "@sebgroup/green-angular",
  "version": "1.0.0-beta.4",
  "peerDependencies": {
    "@angular/common": "^13.0.0",
    "@angular/core": "^13.0.0",
    "rxjs": "^6.6.7",
    "@angular/forms": "^13.0.0",
    "@angular/platform-browser": "^13.0.0",
    "@angular/router": "^13.0.0"
  },
  "dependencies": {
    "@sebgroup/chlorophyll": "^1.0.0-beta.4",
    "@sebgroup/extract": "^1.0.0-beta.4",
    "tslib": "^2.3.1"
  },
  ...
}
```

Once we've gone through all libs in the dist folder we can move on to the next step.

### 3. Publish packages

This is also a manual process at the moment and we need to make sure we publish them in the right order as they have dependencies to each other. So, in the following order...

1. Chlorophyll
2. Extract
3. Charts
4. Angular
5. Angular Charts
6. React
7. React Charts

Run the following command from the lib folder of each project in our dist folder once previous lib has been published:

```
npm publish
``` 

### 4. Add release to Github

Step 1-3 will only publish the libs to npm but ideally we'd like to publish them to Github too and add release notes as well. This is also a manual process right now which can be done [here](https://github.com/sebgroup/green/releases/new). Create a tag and a release on the main branch (this allows us to check out a certain release and make hot fixes etc.).