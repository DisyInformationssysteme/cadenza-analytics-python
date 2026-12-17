# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## Unreleased
### Added
- Standalone integration scenarios for extension discovery, request parsing, parameters, enrichment, and responses.

### Changed
- Dependencies are now specified as version ranges (from the given minimum up to the next major version) instead of exact versions, so that `cadenzaanalytics` can be installed alongside other packages more easily and security fixes of dependencies can be picked up without a new `cadenzaanalytics` release
- Raised the minimum `pandas` version to 2.2.3, since older `pandas` versions are incompatible with `numpy` 2.x and caused import errors

### Removed
- **Breaking**: Remove parameter value's property `data_type` from the public API, this property is only intended for internal purposes.
- `pytest` is no longer a runtime dependency of `cadenzaanalytics`

### Fixed
- Accept explicit null values for optional enum metadata while rejecting null values for required metadata fields.
- Do not fail on missing geometry values.
- `zonedDateTime` values are parsed as ISO 8601 again, so that a column mixing values with and without fractional seconds (e.g. `2026-01-06T08:30:00+01:00` and `2026-01-06T08:30:11.562+01:00`) is parsed completely. Since 10.5.0, all values not matching the format of the first value silently became `NaT`. Values that are present but cannot be parsed are now logged as a warning.

### Security
- Upgraded `werkzeug` to fix CVE-2026-102598, and upgraded `flask-cors`, `pytest`, and `tzlocal`

## 11.1.0 - 2026-10-23

## 11.0.0 - 2026-10-23
### Added
- Added Elastic Common Schema (ECS) conformant JSON logging

### Security
- Upgraded `werkzeug`, `flask`, and `pytest` to address potential CVE vulnerabilities

## 10.5.0 - 2026-03-19
### Added
- Support for measure aggregation types MEDIAN and STANDARD_DEVIATION_SAMPLE
- Added `cadenzaAnalyticsVersion` to capabilities responses to help identify issues when adding or using an extension in Cadenza

### Changed
- **Breaking:** Geometry columns in responses are now serialized to WKT by the library and must contain shapely geometry objects; returning raw WKT strings (accepted previously) now raises a `TypeError`
- Improved type annotations for mappings and parameter values
- Uses custom csv handling instead of pandas csv handling to fix various edge cases (see the breaking change above regarding geometry serialization)
- Minimum required python version reduced to 3.11
- values of data type `ZONED_DATE_TIME` are now received as pandas Timestamps and normalized to UTC

### Fixed
- the `basic-extension` example enrichment now actually enriches the data

## 10.4.0 - 2025-12-05
### Added
- New visual response of type text (TextResponse)
- New visual response of type url (UrlResponse)
- New response for type data (DataResponse)
- New response for type enrichment (EnrichmentResponse)
- Basic column metadata validation for data and enrichment responses
- Handling of missing column metadata can be set via MissingMetadataStrategy
- Parameter form the Cadenza view of visual analytics request can now be retrieved as ViewParameter object
- Method to retrieve enrichment ID column
- Values of type zoned date time send by Cadenza are parsed as pandas Timestamps (pandas equivalent for python datetime.datetime) in ISO8701 format
- Analytics request object was introduced. This builds new foundation for further extension of requests send from cadenza

### Changed
- Function signature of analytics function has changed form (metadata: ca.RequestMetadata, data: pd.DataFrame) to (request: ca.AnalyticsRequest). This changes access to data, metadata and parameters
- Constructor arguments of AttributeGroup, ColumnMetadata and Parameter are new keyword only arguments
- Extension types has been renamed. From visualization to visual and calculation to data
- Response of type CsvResponse was changed as library internal. Please use DataResponse or EnrichmentResponse instead
- Development status of library was set to `5 - Production/Stable`

### Removed
- Response of type RowWiseMappingCsvResponse was removed. Please use EnrichmentResponse instead

## 10.3.0 - 2025-11-06
### Added
- Adds basic logging and version information

### Changed
- The version scheme on cadenzaanalytics is now based on the Cadenza main version (starting with Cadenza 10.3). New versions have the format x.x.y, where x.x is the Cadenza main version and y a functional change or bugfix.

## 0.1.26 - 2025-03-11
- Support multipart/form-data that is parsed as files and not as forms

## 0.1.25 - 2024-12-19

## 0.1.24 - 2024-12-19
- Important: Flask version and Werkzeug version set explicitly as latest flask 2.x pulls in an incompatible Werkzeug 3.1.x version where the form request limit was changed from unlimited to 50kb and cannot be configured yet via flask

## 0.1.23 - 2024-08-05
- Breaking API changes in RequestMetadata for column metadata access
- Updates examples, split into separate standalone directories

## 0.1.22 - 2024-08-05

## 0.1.21 - 2024-03-06
- Row wise mapped results can now be list of values instead of pandas Series if they respect the index order

## 0.1.20 - 2024-03-06
### Added
- Support for closure in row wise mapping result so that logging or validation can happen to the final result before sending

## 0.1.19 - 2024-03-06
### Added
- Support for common use case which maps one input row to one output row, especially interesting for extensions of type ENRICHMENT

## 0.1.10 - 2024-02-28
### Fixed
- Compatibility problem when using cadenzaanalytics with python 3.8

## 0.1.9 - 2024-02-28
### Added
- First beta version of cadenzaanalytics python library that is also available on PyPi
