# Contributing Guide / 贡献指南

Thank you for your interest in contributing to [@XiaoMa-77](https://github.com/XiaoMa-77)'s projects! Bug reports, documentation improvements, tests, and feature pull requests are all welcome.

感谢关注并参与贡献！欢迎提交 Bug 反馈、文档改进、测试用例与功能 PR。

## How to Contribute

1. **Check existing issues & PRs** before opening a new one to avoid duplicates.
2. **Fork the repository** and create a descriptive branch from the default branch (`main` / `master`):
   ```bash
   git checkout -b feat/short-description
   ```
3. **Keep changes focused and reproducible**:
   - Follow the project's existing code style and directory conventions.
   - Add or update unit/offline tests whenever changing behavior.
   - Run the repository's test suite (see the repo's `README.md` or `.github/workflows/`) before opening a PR.
4. **Never commit secrets or large binary dumps** (API keys, `.env` files, personal paths, unrequested model weights).
5. **Open a Pull Request** describing:
   - What problem this change solves
   - How it was verified (commands, screenshots, or test output)
   - Any breaking changes or follow-up items

## Reporting Bugs

Please use the Bug Report issue form and include:
- Operating system, Python/Node version, and hardware (if applicable)
- Exact reproduction steps and command output
- Expected vs. actual behavior

## Code of Conduct

All participants are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
