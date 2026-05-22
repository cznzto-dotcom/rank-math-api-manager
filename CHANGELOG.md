# Changelog

## [1.0.11] - 2026-05-22

### Added

- **Multi-keyword support**: `rank_math_focus_keywords` (array) field added to `update-meta` endpoint for bulk keyword replacement alongside other SEO fields.
- **Keyword management endpoints**:
  - `GET /get-keywords` — list all focus keywords as a parsed array with count.
  - `POST /set-keywords` — replace all keywords at once (accepts a JSON array). Empty array clears all keywords.
  - `POST /add-keyword` — add a single keyword with case-insensitive duplicate detection. Max 5 keywords (filterable via `rank_math_api/max_keywords`).
  - `POST /remove-keyword` — remove a single keyword with case-insensitive matching.
- **Shared helpers**: `get_focus_keywords()`, `save_focus_keywords()`, `sanitize_rank_math_focus_keywords()` for consistent keyword parsing, sanitization, and storage.
- Keywords stored in Rank Math's native comma+space format (`"keyword1, keyword2, keyword3"`) for full backward compatibility.

### Changed

- `sanitize_rank_math_focus_keyword` remains available for legacy comma-separated string input (singular, `rank_math_focus_keyword`).
- Plugin description updated to reflect keyword + schema management capabilities.

## [1.0.10] - 2026-05-21

### Added

- **Schema type support on `update-meta`**: new `rank_math_schema_type` field accepts a single type slug (`article`, `product`, `faq`, etc.) and creates a proper Rank Math schema entry with `@type`, `metadata`, `shortcode`, and article-type defaults.
- **Multi-schema management endpoints**:
  - `GET /get-schemas` — list all active schema entries for a post with full metadata.
  - `POST /set-schemas` — replace all schemas at once (accepts a JSON array of type slugs). An empty array turns schemas off.
  - `POST /add-schema` — add a single schema without removing existing ones. Automatically sets `rank_math_rich_snippet` if no primary exists.
  - `POST /remove-schema` — remove a single schema; auto-promotes the next available schema as primary or marks schemas `off` when none remain.
- **16 supported schema types**: `article`, `book`, `course`, `event`, `jobposting`, `music`, `product`, `recipe`, `restaurant`, `video`, `person`, `service`, `software`, `faq` (`FAQPage`), `howto` (`HowTo`), and `off`.
- Shared `build_schema_entry()` helper that constructs a minimal Rank Math-compatible schema entry with `rank_math/schema/filter_data` filtering.
- `sanitize_schema_type_array()` for `set-schemas` input validation (dedup, filter invalid, reject `off`).
- `clear_schemas()` helper using `$wpdb` for bulk schema cleanup.

### Changed

- `handle_schema_type_update()` refactored to share `build_schema_entry()`.
- `rank_math_schema_type` is a virtual field: it is not registered via `register_post_meta` and has a dedicated update handler.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Added a manual release recovery workflow for existing published tags so `rank-math-api-manager.zip` can be rebuilt and re-uploaded without moving the tag.

### Documentation

- Clarified the release recovery process and the conditions required for WordPress update notifications to appear.

## [1.0.9.1] - 2026-03-12

### Fixed

- Made GitHub release download URL validation case-insensitive so update detection keeps working when GitHub returns mixed-case organization paths.
- Added release ZIP verification gates for the expected folder name and main plugin file path.

### Added

- Introduced a reusable admin notice renderer for dependency, folder-normalization, and operator guidance notices.
- Added a non-standard plugin-folder warning to help sites migrate from legacy `Rank Math API Manager-plugin-kopi` installs when desired.
- Added privacy-documented anonymous telemetry with opt-out controls, scheduled heartbeat support, and uninstall cleanup.

### Documentation

- Added telemetry/privacy documentation, Devora Update API shadow-rollout notes, and an end-to-end verification matrix.

## [1.0.9] - 2026-03-11

### Changed

- Verified compatibility with WordPress 6.9.3 during local runtime testing.
- Verified compatibility with Rank Math SEO 1.0.265 during local runtime testing.
- Updated plugin metadata and documentation to reflect current compatibility coverage.

### Security

- Split REST route authorization from REST-exposed meta authorization callbacks.
- Added field-level sanitization for both the custom endpoint and native REST meta updates.
- Hardened GitHub updater input validation and PHP 8.x safety checks.
- Removed stored GitHub token during uninstall.

### Fixed

- Returned `unchanged` instead of `failed` for idempotent metadata updates.
- Corrected documentation for authentication, permissions, error responses, and installation flow.

## [1.0.8] - 2025-07-31

### Added

- ✅ **Complete WordPress Auto-Update System**: Production-ready auto-update implementation
  - WordPress native update integration using `pre_set_site_transient_update_plugins` filter
  - GitHub API integration for checking latest releases with proper caching
  - Custom ZIP asset support with correct folder structure handling
  - "View Details" modal support via `plugins_api` filter
  - Auto-update toggle functionality for users
  - Enhanced debug logging and error handling
- **GitHub Rate Limiting**: 5-minute intervals between API calls to prevent abuse
- **Transient Caching**: 1-hour GitHub API response caching for improved performance
- **Update URI Header**: Prevents conflicts with WordPress.org update system

### Changed

- Enhanced class structure with proper singleton pattern implementation
- Improved error handling with comprehensive debug logging
- Updated plugin version to 1.0.8
- Optimized GitHub API communication with fallback mechanisms

### Security

- Enhanced input validation and sanitization for all API endpoints
- Proper object-level capability checks (`edit_post`) for all update operations
- Secure GitHub API communication with proper error handling
- Rate limiting to prevent API abuse

### Fixed

- Proper ZIP file structure handling for WordPress plugin updates
- Version comparison logic for accurate update detection
- Plugin folder naming consistency during updates

## [1.0.7] - 2025-07-29

### Added

- Enhanced plugin dependency checking
- Comprehensive documentation in /docs folder
- WordPress Plugin Check (PCP) compatibility improvements

### Removed

- **Auto-Update System**: Removed previous auto-update implementation to prepare for fresh implementation
  - Removed GitHub API integration
  - Removed update manager class
  - Removed auto-update related hooks and filters
  - Cleaned up update-related options and transients

### Changed

- Improved code structure with singleton pattern
- Enhanced security measures with proper nonce verification
- Better error handling and logging throughout the plugin
- Updated plugin version to 1.0.7

### Security

- Implemented proper input validation and sanitization
- Added capability checks for all admin functions
- Secure API communication with GitHub
- Rate limiting for update checks

## [1.0.6] -

### Removed

- Schema markup-related code (moved to roadmap for future development)

### Changed

- Improved code quality and WordPress standards compliance
- Updated plugin description

## [1.0.5] -

### Added

- Support for WooCommerce products
- Enhanced error handling

### Changed

- Improved validation mechanisms

## [1.0.0] -

### Added

- Initial release
- Basic SEO field support (SEO Title, SEO Description, Canonical URL, Focus Keyword)
- REST API endpoints for metadata updates
- Integration with n8n workflows
- Support for WordPress posts and WooCommerce products
- Authentication and permission validation
- Input sanitization and validation
