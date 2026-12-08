# Changelog

All notable changes to `laravel-flysystem-cloudinary-nova` will be documented in this file.

## Unreleased

- PHP 8.6 and later are supported (`require.php` `^8.5`); Pest `^4.0|^5.3` (Pest 5 is used on PHP 8.6)
- Allow `codebar-ag/laravel-flysystem-cloudinary` ^14 (^13.0 still allowed)

## v14.0.0 - 2026-12-08

- **Breaking:** PHP 8.5 and Laravel 13 are required; older versions are no longer supported.
- Development tooling: Pest 5 allowed (Pest 4 kept)

## 13.0.0 - 2026-04-03

- Laravel 13 and PHP 8.3–8.5 support (PHP 8.2 dropped)
- Require `laravel/nova` ^5.8 and `codebar-ag/laravel-flysystem-cloudinary` ^13.0
- Thumbnail and preview URLs use the field’s configured disk (`getStorageDisk()`), not a hardcoded disk name
- Validate the filesystem disk entry for the disk passed to the field (including custom disk names); require `driver` `cloudinary` with a clear error message
- Pest 4, Orchestra Testbench 11, Larastan 3.9
- CI: PHP 8.3–8.5 matrix, Laravel 13, Nova credentials; `codebar-ag/laravel-flysystem-cloudinary` from Packagist ([v13.0.0](https://github.com/codebar-ag/laravel-flysystem-cloudinary/releases/tag/v13.0.0)) — no path repository or extra checkout
