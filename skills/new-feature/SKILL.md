---
name: new-feature
description: Generates a standardized Clean Architecture feature module in lib/features/<feature_name>/ (domain, data, presentation, and barrel files) for Flutter projects. Use when the user asks to create or scaffold a new feature or module in a Flutter app.
---

# New Feature Template Generator (Flutter Clean Architecture)

Use this skill whenever the user asks to create or scaffold a new feature/module in `lib/features/<feature_name>/`.

First, inspect `pubspec.yaml` to get the project's `<package_name>` and check `.fvmrc` to determine whether commands should be prefixed with `fvm`.

## 1. Required Folder Structure

For a feature named `<feature_name>` (`snake_case`, English), create the following structure under `lib/features/<feature_name>/`:

```text
lib/features/<feature_name>/
├── <feature_name>.dart
├── domain/
│   ├── domain.dart
│   ├── enum/
│   │   └── enum.dart
│   ├── models/
│   │   └── models.dart
│   └── repository/
│       └── <feature_name>_repository.dart
├── data/
│   ├── data.dart
│   ├── dto/
│   │   └── dto.dart
│   ├── datasource/
│   │   ├── datasource.dart
│   │   ├── local/
│   │   │   └── <feature_name>_local_datasource.dart
│   │   └── remote/
│   │       └── <feature_name>_remote_datasource.dart
│   ├── mapper/
│   │   └── mapper.dart
│   └── repo_impl/
│       └── <feature_name>_repository_impl.dart
└── presentation/
    ├── presentation.dart
    ├── bloc/
    │   └── bloc.dart
    ├── page/
    │   └── <feature_name>_page.dart
    └── widgets/
        └── widgets.dart
```

## 2. Barrel File Templates

- `<feature_name>.dart`:
  ```dart
  export 'data/data.dart';
  export 'domain/domain.dart';
  export 'presentation/presentation.dart';
  ```
- `domain/domain.dart`:
  ```dart
  export 'enum/enum.dart';
  export 'models/models.dart';
  export 'repository/<feature_name>_repository.dart';
  ```
- `data/data.dart`:
  ```dart
  export 'datasource/datasource.dart';
  export 'dto/dto.dart';
  export 'mapper/mapper.dart';
  export 'repo_impl/<feature_name>_repository_impl.dart';
  ```
- `presentation/presentation.dart`:
  ```dart
  export 'bloc/bloc.dart';
  export 'page/<feature_name>_page.dart';
  export 'widgets/widgets.dart';
  ```

## 3. Mandatory Rules per Layer

1. **Repository Contract (`domain/repository/`)**:
   - Return `Future<Result<T>>` from `package:<package_name>/core/core.dart`.
   - `Bloc`/`Cubit` may only depend on the `Repository` interface, never directly on `DataSource`.
2. **Models & DTOs (`@freezed`)**:
   - Properties are non-nullable by default (`required`).
   - `List` properties must be non-nullable with `@Default([])`.
   - Persistent offline-first entities must include `id` (UUID v4), `createdAt`, `updatedAt`, `deletedAt`, and `syncStatus`.
3. **BLoC State (`@freezed`)**:
   - Must define `factory <Name>State.initial(...)`.
   - Use `ViewStatus` from `package:<package_name>/core/core.dart`.
   - Use trailing commas on all arguments in `emit(...)` and `state.copyWith(...)`.
4. **UI (`presentation/page/` & `widgets/`)**:
   - Use design system tokens (`ColorPalette`, `AppSpacing`, `AppCornerRadius`, text theme) — zero hardcoded colors or magic numbers.
   - Use `Column(spacing: ...)` / `Row(spacing: ...)`, `DecoratedBox` + `Padding` + `SizedBox.square`, and avoid `EdgeInsets.fromLTRB`.
   - Never write `Widget _buildX()` helper methods; extract into private `StatelessWidget`/`StatefulWidget` classes.
   - Route UI text through localization (`context.l10n`).
5. **Documentation**:
   - Add concise docstrings to classes, DTOs, models, fields, and repository methods.

## 4. Final Verification

After scaffolding the module, run (with `fvm` if `.fvmrc` exists):

```bash
dart run build_runner build --delete-conflicting-outputs
flutter analyze
```
