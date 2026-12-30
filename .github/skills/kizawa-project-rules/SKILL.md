---
name: kizawa-project-rules
description: Apply Kizawa's project conventions when changing application code, versions, UI, packaging, licenses, or commits in this repository.
---

# Kizawa Project Rules

Use these conventions for application development and release work in this repository. Preserve existing project architecture and apply a more specific user request when it overrides a default below.

## Development

- Unless the task specifies otherwise, use C# and .NET 10.
- If the application has settings, persist them under `%LOCALAPPDATA%\<AppName>`.
- For GUI applications, persist the window position and size on exit and restore them at startup.
- Support Japanese and English, defaulting to the Windows display language. Support light and dark modes based on the Windows theme setting.
- Keep Japanese text in configuration files as readable UTF-8 rather than Unicode escape sequences.
- Add comments only where they clarify non-obvious intent or behavior.

## Versioning

- Keep the application, assembly, and file versions synchronized as `a.b.c.d`. If no version is set, start at `1.0.0.0`. Track the Microsoft Store MSIX package version separately and keep its fourth component at `0`.
- For an explicit version-update request, increment `c` and reset `d` to `0` (for example, `1.0.0.7` to `1.0.1.0`). Do not also increment `d` for other code changes in that same commit.
- For any code or behavior change in the project without an explicit version-update request, increment `d` by one.
- Include the resulting version number in the commit message whenever version metadata changes.

## UI Resources and Licensing

- Use an application icon that reflects the program's purpose.
- When creating or updating MIT license files, identify the copyright holder as Tomokazu Kizawa.

## Build and Packaging

- Build for the target machine architecture (such as x64 or Arm64).
- Place standalone EXE installers in `Installer` and include the version in each filename. Keep `Installer` out of Git.
- For Microsoft Store packages, create MSIX packages for both x64 and Arm64 in `MSIX`. Keep `MSIX` out of Git.

## Commits

- Write commit messages in Japanese.
- When a commit changes version metadata, state the new version in the commit message.

Source: [tkizawa/KizawaRule](https://github.com/tkizawa/KizawaRule), `GEMINI.md` (Rev 1).
