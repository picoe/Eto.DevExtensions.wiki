How to release a new version

1. Create a [new draft release](https://github.com/picoe/Eto.DevExtensions/releases/new)
2. Create a new tag for the version E.g. 2.7.5
3. Generate release notes
4. Publish Release, and wait for artifacts to build and attach to the release
    - if the publish action fails, you need to delete the tag/release, push any fixes, and try again.
5. Manually upload .vsix's to [visual studio marketplace](https://marketplace.visualstudio.com/manage/publishers/curtiswensley)


