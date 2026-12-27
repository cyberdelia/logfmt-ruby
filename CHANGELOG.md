# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## \[Unreleased\]
### Added
  - Declare `logger` as a runtime dependency, as it's no longer a default gem in Ruby 4.0.

### Fixed
  - Require `delegate` in `Logfmt::TaggedLogger`.

## [0.1.0.beta.2] 2022-10-21
### Fixed
  - Use regular require instead of require_relative to load `Logfmt::Logger`

## [0.1.0.beta.1] 2022-10-21
### Added
  - Add `Logfmt::Logger` and `Logfmt::TaggedLogger`.
    The later is distributed as its own gem, `logfmt-tagged_logger`, but lives in this repo.

## [0.0.10] 2022-04-30
### Changed
  - Autoload the `Logfmt::Parser` when it's used, in preparation for the coming `Logfmt::Logger` and friends.
    Alternatively you can eager-load it into memory: `require "logfmt/parser"`.

### Added
  - This CHANGELOG file.
