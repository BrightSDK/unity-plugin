# Changelog

## [1.1.4] - 2026-12-03
### Fixed
- Native downloader library 2.0.2: the macOS library is a universal binary (arm64 and x86_64), so the download works on Intel Macs. The pinned checksums are the ones of the 2.0.2 release assets.

## [1.1.3] - 2026-12-01
### Security
- Update native downloader library to 2.0.0 with pinned checksums. The downloader fails closed when the release config has no SHA-256 for an archive.
- Native library download fails when no pinned checksum exists for the file.

## [1.1.2] - 2026-10-12
### Fixed
- Add SHA-256 verification when downloading platform-specific native downloader library.
- Add SHA-256 verification and cache validation to HTTP archive downloader.
- Support pre-extracted SDK output from downloader-rs FFI without re-extraction exceptions.

## [1.1.1] - 2026-10-12
### Fixed
- Prevent directory traversal during Android SDK archive extraction.
- Reject tar entries containing relative traversal, rooted paths, and unsupported entry types.

## [1.1.0] - 2025-07-14
### Changed
- Use bright-sdk-downloader-rs native library (P/Invoke) for version resolution and SDK fetch.
- Native library is auto-downloaded from GitHub Releases on first build.
- Falls back to HTTP integration config API when FFI is unavailable.
### Added
- `BrightSdkDownloaderFFI.cs` — P/Invoke bridge with auto-download of platform-specific native lib.
- Link to full API key guide from downloader-rs docs.

## [1.0.0] - 2024-09-18
### Added
- Initial release of the Bright SDK PreBuild Processor.

## [1.0.1] - 2024-09-18
### Added
- Added unity metadata files.
### Updated
- Updated installation instructions.

## [1.0.2] - 2024-09-18
### Added
- Added plugin dependencies.

## [1.0.3] - 2024-09-18
### Updated
- Auto install dependencies.

## [1.0.4] - 2024-09-18
### Added
- Added debug logging.

## [1.0.5] - 2024-09-18
### Added
- Added missing meta.

## [1.0.6] - 2024-09-18
### Added
- Fixed meta.

## [1.0.7] - 2024-09-18
### Removed
- Cleanup.

## [1.0.8] - 2024-09-18
### Removed
- Cleanup.

## [1.0.9] - 2024-09-18
### Updated
- Updated README.

## [1.0.10] - 2024-09-22
### Updated
- Fixed versions URL.
- Fixed cache directory auto-creation.
- Updated README to use https URL.

## [1.0.11] - 2024-09-25
### Updated
- Removed new C# feature for backward-compatibility.

## [1.0.12] - 2024-09-25
### Added
- Added BrightSdkUpdater.asmdef.
- Added package-lock.json to ignore.