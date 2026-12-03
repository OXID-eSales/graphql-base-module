# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [15.0.0-beta.1] - Unreleased

### Added
- New Error-handling with payload which contains result and possible errors (including message and unique code) (https://docs.oxid-esales.com/interfaces/graphql/en/latest/exceptions/Error%20Handling.html)
- New Exception-converter between controller and service which converts exceptions into GraphQL-Errors
- Support for shop version 7.7

[15.0.0-beta.1]: https://github.com/OXID-eSales/graphql-base-module/compare/v14.0.2...v15.0.0-beta.1
