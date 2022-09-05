Run `npm install @mintlify/components` to use the latest version of the library.

## Contributing

**Run Storybook locally:** `yarn storybook`

**Test the components locally on your own site:**

1. `npm run build` to build your changes locally
2. `yarn link` in the library
3. `yarn link "@mintlify/components"` in the project you want to use the WIP code in.

You will need to run `npm run build` every time you want your local changes to show up in the locally installed copy of the package.

You can run `yarn unlink` in the library to disconnect when you are done.

## Publishing to npm

Run `npm login` if you aren't logged in already.

Bump the version in `package.json`.

Run `npm run build`.

Run `npm publish --access public`.
