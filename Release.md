All you need to do is create a new release in repository [releases](https://github.com/10-Speed/eslint-config-ten-speed-react/releases) section.

## Release steps
1. Click [Draft new release](https://github.com/10-Speed/eslint-config-ten-speed-react/releases/new)
2. Create a new tag. The tag should be incremented manually from the previously released version (see Versioning section)
3. Set the release title the same as the tag.
4. Click on `generate release notes` in the description box.
5. (optional) Add some change log notes if necessary (e.g. how to fix breaking changes in destination project)
6. Make sure `Set as the latest release` is selected and click `Publish release`

Done! Publish pipeline should be triggered and shortly [@10speed/eslint-config-ten-speed-react](https://www.npmjs.com/package/@10speed/eslint-config-ten-speed-react) should be published with a new version on npm

## Versioning
TLDR: by default increment `patch` version `1.0.1` -> `1.0.2`


This package uses [Semantic versioning](https://semver.org/) also known as `semver`. The version consists of 3 digits sepaprated by `.`. Each digit corresponds to level of how impactful the version is from the previous - `major.minor.patch`. When choosing a version number for a new release, by default only increment the `patch` version. In case there are any breaking changes or any critical package versions have been updated - increment `minor` version.