# Contributing to Ezyx Linux

Thank you for your interest in Ezyx Linux. The project is in early development, so clear bug reports, design discussions, documentation, and small focused patches are especially useful.

## Before contributing

1. Check existing issues and pull requests to avoid duplicate work.
2. For substantial changes, open an issue first to discuss the approach.
3. Keep contributions focused and explain the problem they solve.
4. Do not claim a feature is implemented unless it can be demonstrated in the repository.

## Bug reports

Include as much of the following information as possible:

- Hardware and architecture
- Host distribution and kernel version
- Exact command or build step
- Complete relevant error output
- Steps to reproduce the problem
- Expected and actual behavior

Remove passwords, access tokens, private keys, and other sensitive information before posting logs.

## Code and documentation

- Prefer readable, maintainable scripts over clever one-liners.
- Explain non-obvious build steps and configuration choices.
- Avoid hard-coding machine-specific paths when a configurable value is practical.
- Keep documentation consistent with the actual state of the project.
- Test changes in a disposable environment when they affect system files or boot behavior.
- Do not commit generated binaries, disk images, private configuration, or local build output.

## Pull requests

A useful pull request should:

1. Have a concise title describing the change.
2. Explain why the change is needed.
3. List the tests or checks performed.
4. Mention known limitations or follow-up work.
5. Update documentation when behavior or build instructions change.

Small, reviewable pull requests are preferred.

## Project scope

Ezyx Linux is an independent Linux distribution project. Proposals should support its goals of a customizable, understandable, and increasingly reproducible system. Technical choices are still evolving; discuss major architectural changes before implementing them.

## License

By submitting a contribution, you agree that it may be distributed under the project's GPL-3.0 license, consistent with the repository's LICENSE file.
