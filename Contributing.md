# Contributing

The code lives at [github.com/n1th1n-19/DARKMARK](https://github.com/n1th1n-19/DARKMARK). Report problems on the [issue tracker](https://github.com/n1th1n-19/DARKMARK/issues).

## Set up

```sh
git clone https://github.com/n1th1n-19/DARKMARK.git
cd DARKMARK
npm install
npm run watch
```

See [Building and Packaging](Building-and-Packaging) for the scripts and for building a `.vsix`.

## Testing

There is no automated test suite. `test/fixture.md` is a manual test document that covers images (including a path with a space), video, audio, a YouTube embed, task lists, math and more. Open it with darkmark and check each section by hand.

CI builds the `.vsix` on every pull request, so a pull request must package cleanly.

## Pull requests and releases

Every pull request merged into `main` is released automatically. Label a pull request `major` or `minor` to choose the version bump. Without a label it is a patch release. See [Building and Packaging](Building-and-Packaging#releases).

## Changelog

`changelog.md` records changes per date, listing the files changed and added. `RELEASE_NOTES.md` holds the notes for each version.

## License

MIT.
