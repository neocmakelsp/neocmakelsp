# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.12.1] - 2026-12-24

### Breaking Changed

- Add lint options to check links
- Support `deprecated` field when doing suggestions and lint check
- Jump can also work for target now

### Changed

- Fix resolve find_package search issues on windows by @karlmoriaty

[0.12.1]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.12.1...v0.12.0

## [0.12.0] - 2026-10-24

### Breaking Changed

- Now in the project cache, jump cache is merged with completion cache. It now can provide better jump and reference
- Induce include_cmakes options for .neocmake.toml, it can be used to set global include files

### Changed

- Fix the case if the `command_upcase` is set to "ignore", the config loading fail
- Update the config about the global user config, add the information about the file location on windows and macos by @sinbi
- Always set the current directory to the to the work folder
- Update tree-sitter-cmake

## [0.11.2] - 2026-09-27

### Changed
- Fix: bump tree-sitter-cmake to fix the grammar parse error of the regex
- Feat: add a colorful diff output for format
- fix: add handling for optional fileapi fields (#383)

[0.11.2]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.11.2...v0.11.1

## [0.11.1] - 2026-08-29

### Changed
- Fix(grammar): use unicode_segmentation to count the characters
- Refactor(time): migrate from chrono to jiff
- Feat: also check the uplowercase of function and macro name
- Refactor: use modifiers on clap styles
- Feat: add code action for uplowercase fix
- Feat: support complete path with /
- Feat: provide neocmakelsp/cmake_targets for editor

[0.11.1]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.11.1...v0.11.0

## [0.11.0] - 2026-07-25

### Changed

- Feat: Cache the local commands once a week under $XDG_CONFIG_CACHE dir and cache the project info under .cache/neocmakelsp before exiting the editor
- Perf: Replace all the iter logic with tree-sitter query
- Perf: Better highlight logic, and faster speed
- Feat: Support the target file in fileapi, it will make hover to show more information.
- Feat: add Run and Build subcommand to neocmakelsp, if the build file is the `build` file under the project, you can try use it to build your project

[0.11.0]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.11.0...v0.10.4

## [0.10.4] - 2026-06-03

### Changed

- Feat: support completing path and sub directory
- Fix: send null version in publishDiagnostics by @ecoezen
- Fix(ci): bump codecov version by @ApprentiecofEnder
- Fix: remove the restriction for gammar check because we are using tree-sitter query now

[0.10.4]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.10.4...v0.10.3

## [0.10.3] - 2026-06-03

### Changed

- Refactor: switch to gen-lsp-types in #308
- Fix: builtin commands generator panics when it is without cmake
- Fix: package like llvm cannot be found, better package scan strategy
- Perf: remove a large copy in get_version() and reuse parser in #305 by @worldptr

[0.10.3]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.10.3...v0.10.2

## [0.10.2] - 2026-04-10

### Changed

- Fix: Format and save to file not work, by @qaqland
- Fix: Bring back the completions of options
- Feat: support jumping to function arguments
- Feat: support completing the arguments of macros and functions
- Fix: Builtin variables containing <LANG> are missing in completion (#273) by @Xiaomony
- Feature: add signature_help for builtin cmake commands (#270) by @Xiaomony
- Fix: Avoid possible dead lock by @idealseal
- Chore: Rename gammar module to grammar
- Fix: Set default snippet to false
- Chore: Remove needless raw string hashes by @idealseal
- Docs: Use stdio subcommand in README.md (#268) by @ikhovind
- Refactor: modules, names, code styles and etc by @idealseal in (#281)


[0.10.2]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.10.2...v0.10.1

## [0.10.1] - 2026-02-27

### Changed

- Allow non-alphabetic characters in command case checks by @pavllom (https://github.com/neocmakelsp/neocmakelsp/pull/250)
- Update deps by @idealseal
- Emacs document added by @karijs
- Trim down clap styles by @idealseal (https://github.com/neocmakelsp/neocmakelsp/pull/248)
- Unit test use rust conventions by @idealseal (https://github.com/neocmakelsp/neocmakelsp/pull/247)
- Use serde default for lsp config

[0.10.1]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.10.1...v0.10.0

## [0.10.0] - 2026-01-26

### Changed

- Same with 0.9.2, but because breaking changes in 0.9.2, so we need to bump a big version
- Set snippet default to false, since it is not good enough
- Change the config fields by @idealseal (it was a Breaking change, you can find details in https://github.com/neocmakelsp/neocmakelsp/pull/240)
- Switch to using etcetera for choosing config directory. This will fix the wrong directory on macos and windows

[0.10.0]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.9.1...v0.10.0


## [0.9.2] - 2026-01-26

### Changed

- Set snippet default to false, since it is not good enough
- Change the config fields by @idealseal (it was a Breaking change, you can find details in https://github.com/neocmakelsp/neocmakelsp/pull/240)
- Switch to using etcetera for choosing config directory. This will fix the wrong directory on macos and windows

[0.9.2]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.9.1...v0.9.2

## [0.9.1] - 2026-01-08

### Changed

- Allow all field be empty in config file
- Use dashmap to cache documents in backend
- Harden CI workflows
- Fix #213

### Fixed

- Explicitly set binary name for completion script
- Format within the biggest source range
- Fix small typos in readme

[0.9.1]: https://github.com/neocmakelsp/neocmakelsp/compare/v0.9.0...v0.9.1

## 0.9.0

- Fix: argument list did not have completiontions
- Feat: switch to rust specific release actions
- Feat: update MSRV to 1.90
- Breaking changes: add toml formatting rules

## 0.8.30

- This version use the forked lsp-types, bump the dependence of
  fluent-uri. This release contains a lot of experiment things, like using
  the async trait of rust instead of that of async-trait, like using
  fluent-uri instead of the crate of url.

- This release also is used to
  test the pr for fluent-uri. I believe the fluent-uri is better than that
  url, and also make a pr, but the author these days is very busy, and
  does have time to review my pr, so I added my modification to my forked
  lsp-types which is named as lsp-types-f. If there is any problem, please
  open an issue for me, I will try to fix it

## 0.8.20-beta4
- fix that every time save a file, the references will increase, which also cause problems when doing rename

## 0.8.20-beta3
- fix when using relative cmake path, reference not work properly

## 0.8.20-beta2
- fix rename do not work for include
- fix rename not work if position is on definition

## 0.8.20-beta1
- support real reference
- support rename
- to edition 2024

## 0.8.8
- futures-util v0.3.30 is yanked, so publish new release

## 0.8.7
- Fix complete when meet comment panic on windows
- Better way to find the platform prefix thanks to @idealseal
- improve logging for stdio transport @idealseal
- rename buildin to builtin, typo fix
- bring the cli color of clap
- add LTO support by @zamazan4ik

## 0.8.5
- Add a lot of unit tests
- Fix that fileapi cache data cannot be updated.
- Realize the lsp document_link
- Make the hovered information the same as completion information
- Support completing with cmake space.
- Change the way generate the snippet
- Now the `insert_final_newline` action will work.
- Fix the meson cargo wrapper again. I think this time it is usable now.
- Tidy up a lot of code.
- Now it can jump to `"${SOME_VARIABLE}/some.cmake"` or `"some.cmake"`. It supports to read the variable.
- Adjust some document format

Full changes: https://github.com/neocmakelsp/neocmakelsp/compare/v0.8.4...v0.8.5

## 0.8.4
- Fix jump to buildin cmake file still not works on temux
- Try to support find_package on MSYSTEM
- Add some unit test. Now it is 30% coverage!
- Now hover and complete will show the comment of cmake

## 0.8.3
- support reading value from fileapi and use it in completing
- fix jumping to buildin cmake file not works on temux
- fix meson build, induce a python wrapper

## 0.8.1

- Compatible with vcpkg package manager

## 0.8.0

- support file api
- use lazylock
- support jump from function to files

## 0.7.6

- feat: Update CompletionItem to meet the requirements of the LSP specification, by yangyingchao
- add completiontions for fish, bash and etc
- Use derive for subcommand

## 0.7.5

- fix panic when meet pkg_check_modules thanks to @yangyingchao
- better performance, reduce too many collect
- fix too much typo
