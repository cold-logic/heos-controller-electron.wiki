We use electron-builder to help us manage releases. This is their Recommended GitHub Releases Workflow:

1. Draft a new release. Set the “Tag version” to the value of version in your application package.json, and prefix it with v. “Release title” can be anything you want. For example, if your application package.json version is 1.0, your draft’s “Tag version” would be v1.0.

2. Push some commits. Every CI build will update the artifacts attached to this draft.

3. Once you are done, publish the release. GitHub will tag the latest commit for you.

    `pnpm run build --publish onTagOrDraft`

The benefit of this workflow is that it allows you to always have the latest artifacts, and the release can be published once it is ready.

