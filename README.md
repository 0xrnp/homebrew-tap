# homebrew-tap

Install my tools with [Homebrew](https://brew.sh). Each command is all you need.

## groundplan

Understand a Postgres database you have never seen, as a map. For macOS and Linux.
[Live demo](https://0xrnp.github.io/groundplan/), [code](https://github.com/0xrnp/groundplan).

```sh
brew install 0xrnp/tap/groundplan
```

## lazymobile

Terminal dashboard for iOS simulators, Android emulators, phones and their logs. For macOS and Linux.
[Code](https://github.com/0xrnp/lazymobile).

```sh
brew install 0xrnp/tap/lazymobile
```

## Rinnegan

Local-first menu bar dashboard for developer tools. For Macs with Apple silicon and macOS 27 or later.

```sh
brew install --cask 0xrnp/tap/rinnegan
```

## Good to know

- Use the full name, as above. Homebrew 6 and later refuse a short name such as `brew install groundplan` until
  you trust the tool or this tap.
- None of these are notarized by Apple, so installing removes macOS's quarantine flag to let them open.
- To update: `brew update`, then `brew upgrade` with the same full name.
