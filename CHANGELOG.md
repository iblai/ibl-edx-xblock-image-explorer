# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.0] - 2026-01-07

### Added
- Django 4.2 (Sumac) compatibility support
- Backward compatibility with Django 3.2 (Olive)
- Fallback from `lxml` to `safe_lxml` for environments without lxml
- Fallback Selector class for parsel compatibility
- Version patching for etree to ensure parsel compatibility

### Changed
- Constrained parsel dependency to `<1.8.0` for compatibility
- Import organization and code formatting improvements
- Enhanced error handling for lxml/parsel import issues

### Technical Details
- Added try/except blocks for lxml imports with fallback to openedx.core.lib.safe_lxml
- Patched etree.__version__ when using safe_lxml to satisfy parsel version checks
- Created fallback Selector class for graceful degradation when parsel is unavailable
- All existing functionality remains unchanged
- No breaking changes - fully backward compatible with Django 3.2

## [3.0.1] - Previous Release

### Notes
- Legacy version
- Image Explorer XBlock functionality
