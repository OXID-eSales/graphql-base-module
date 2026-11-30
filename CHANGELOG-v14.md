# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [15.0.0-beta.1] - Unreleased

### Added
- New Error-handling with payload which contains result and possible errors (including message and unique code) (https://docs.oxid-esales.com/interfaces/graphql/en/latest/exceptions/Error%20Handling.html)
- New Exception-converter between controller and service which converts exceptions into GraphQL-Errors

## [14.0.2] - 2026-11-24

### Fixed
- `OxidEsales\GraphQL\Base\Tests\Codeception\Module\AcceptanceHelper::sendGQLFileUpload()` didn't supported nested input fields for file variable

## [14.0.1] - 2026-11-06

### Fixed
- Release date of v14.0.0 in the changelog
- Install instructions in README referenced v13 instead of v14

## [14.0.0] - 2026-11-04

### Added
- Clear the GraphQL schema cache when the shop cache is cleared (e.g. via `oe:cache:clear`)
- Implement Errors and Payloads as preparation, which contains result and possible errors (including message and unique code) (https://docs.oxid-esales.com/interfaces/graphql/en/latest/exceptions/Error%20Handling.html)
- `Sorting::isEmpty()` to distinguish an empty sorting input from a missing one

### Changed
- Update module to work with OXID eShop 7.6
- MissingSignatureKey-Exception is not shown to the user anymore
- Upgrade GraphQLite v7 -> v8
- Move SEO encoder and refresh token model factories to the `Shared` namespace for reuse outside their original domains
- Align the `oe:graphql:cache-clear` command with the streamlined 7.6 console conventions
- `RefreshTokenService::refreshToken()` return the `UnencryptedToken` instead of the token-string
- `MissingSignatureKey`-Exception is not a ClientAware-Exception anymore
- `Repository::getModel()` checks now against Edition and not if a method of the edition exists
- Queries and Mutations are now using payloads
- MissingSignatureKey-Exception is not shown to the user anymore

### Removed
- `SeoEncoderArticle`-Model extension

### Fixed
- Annotations without double-quotes throwing a deprecation warning
- Docblock for `FilterListInterface::getFilters()` didn't show possible nullable values
- Pagination::offset() is nullable, but never returned null

[14.0.2]: https://github.com/OXID-eSales/graphql-base-module/compare/v14.0.1...v14.0.2
[14.0.1]: https://github.com/OXID-eSales/graphql-base-module/compare/v14.0.0...v14.0.1
[14.0.0]: https://github.com/OXID-eSales/graphql-base-module/compare/v13.2.0...v14.0.0
