Checklist for project owners releasing new version of html-sketchapp:

1. Merge all approved PRs
1. Make sure all public API changes are reflected in they typescript definition files
    - [hot tip!] Public API is defined by `index.js` file, any changes to this file or methods, arguments of classes and functions it points to are considered "public API changes"
    - [hot tip!] TypeScript definition files are located in the `/typings` folder
1. Update html-sketchapp version in `package.json` and run `npm i` to update version in `package-lock.json`
    - [hot tip!] We follow [SemVer](https://semver.org/). If your release breaks public API in any way (e.g. removed method, renamed class, different default parameters for method, new required parameters) be sure to bump first number. If your release only extends public API and improves support then bump second number. Finally, if your release only fixes a bug w/o any API changes or introducing new features bump the last number.
1. Run html-sketchapp tests (`npm test`) and make sure they pass
1. Update Sketch to latest version
1. Build the plugin (`npm run build`) install it in Sketch
    - make sure it shows correct version (<img src='https://i.imgur.com/kUm6V5H.png' width="250"/>)!
1. Test everything. Some ideas:
    - try importing old `.asketch.json` files and see if they work
    - try importing `.asketch.json` files form `e2e/valid` folder (they can be generated using `npm run e2e-debug`)
    - hook up `master` version of `html-skechapp` to https://github.com/brainly/html-sketchapp-example and generate `.asketch.json` files from some websites and import them to Sketch - see if there are any unexpected issues
1. Create new release
   1. Go to https://github.com/brainly/html-sketchapp/releases
   1. Hit "Draft a new release"
   1. Create a new tag using top-left select (tag should follow "vX.X.X" format)
   1. Name the release (usually "vX.X.X", but feel free to add some additional info) (<img src='https://imgur.com/C6O4TSp.png' width='200' />)
   1. Review all changes made in this release by opening previous release and clicking on "x commits since this release" link (<img src='https://imgur.com/BtXrEel.png' width='200' />)
   1. Write down all changes in three sections (skip empty sections):
      - "Breaking" (list of breaking changes with explanation how people should update their code),
      - "Improvements" (list of all new stuff - bigger changes should be on the top, screenshots encouraged!),
      - "Fixes" (bug fixes).
   1. Make sure to credit all contributors ("New Feature X by @someperson")
   1. Compress latest version of the plugin using ZIP and name the file "asketch2sketch-X-X-X.sketchplugin.zip" (replace X's with major, minor and patch version number of new release)
   1. Attach zipped plugin file to the release (<img src='https://imgur.com/03LEKNH.png' width='200' />)
   1. Publish the release (don't worry it's editable)
1. Publish release to NPM - `npm publish` from the newest master.
    - If you are doing it for the first time, you may need to ask someone to add you to the `@brainly` organization on npm.
1. Tweet about it!
    - remember to mention all contributors using their twitter handles
