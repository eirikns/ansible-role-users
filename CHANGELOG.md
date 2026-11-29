# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1] - 2026-11-29

### Fixed
- Show a deprecation warning when `ssh_pubkeys` is declared for any user in `users_users` (#5).
- Use `ansible_facts['env']` instead of the deprecated `ansible_env` variable.
