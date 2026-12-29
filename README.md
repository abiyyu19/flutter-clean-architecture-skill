# Flutter Clean Architecture (Antigravity Plugin)

A skills-only Antigravity plugin for Flutter applications using **Clean Architecture** (`flutter_bloc`, `freezed`, `auto_route`, `get_it`, `Result<T>`, and Drift offline-first contracts).

> **Design choice:** No `rules/AGENTS.md` is included so this plugin stays lightweight and only loads into context when working on Flutter architecture or feature scaffolding.

## Included Skills

- `flutter-architecture`: Enforces layer boundaries, `Result<T>`/`Failure` error handling, `@freezed` BLoC/model conventions, zero-hardcoded UI tokens, class-based widgets, and offline-first sync columns.
- `new-feature`: Scaffolds a standardized presentation-only `lib/features/<feature_name>/` module (`bloc`, `page`, `widgets`, and barrel files) plus optional shared `lib/domain/` and `lib/data/` contracts/implementations using the project's package name from `pubspec.yaml`.

## Installation

Clone or copy this directory into your Antigravity plugins folder:

```bash
git clone https://github.com/abiyyu19/flutter-clean-architecture-skill.git ~/.gemini/config/plugins/flutter-clean-architecture
```

Then enable **Flutter Clean Architecture** in Antigravity's **Customizations / Plugins** page.
