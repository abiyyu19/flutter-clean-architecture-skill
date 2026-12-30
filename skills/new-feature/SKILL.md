---
name: new-feature
description: Generates a standardized presentation-only feature module in lib/features/<feature_name>/ (bloc, page, widgets, and barrel files) plus optional shared lib/domain/ and lib/data/ contracts/implementations for Flutter projects. Use when the user asks to create or scaffold a new feature or module in a Flutter app.
---

# New Feature Template Generator (Flutter Clean Architecture)

Use this skill whenever the user asks to create or scaffold a new feature/module in `lib/features/<feature_name>/`.

First, inspect `pubspec.yaml` to get the project's `<package_name>` and check `.fvmrc` to determine whether commands should be prefixed with `fvm`.

## 1. Required Folder Structure

### Feature Module (Presentation-Only — Required)

For a feature named `<feature_name>` (`snake_case`, English), create the following structure under `lib/features/<feature_name>/`:

```text
lib/features/<feature_name>/
├── <feature_name>.dart
├── bloc/
│   └── bloc.dart
├── page/
│   └── <feature_name>_page.dart
└── widgets/
    └── widgets.dart
```

### Multi-Screen Feature Submodules (When 2+ Full Screens)

When a feature grows into 2+ full screens (e.g., list & detail), split it into screen submodules with **no `shared/bloc/`**:

```text
lib/features/<feature_name>/
├── <feature_name>.dart
├── list/                # bloc/, page/, widgets/ (exclusive BLoC)
├── detail/              # bloc/, page/, widgets/ (exclusive BLoC)
└── shared/
    └── widgets/         # pure callback-driven UI & pickers (0 BLoC)
```

### Shared Domain & Data Additions (Optional)

Only when the feature introduces a **new entity or repository** not already present in `lib/domain/`, add it to the shared layers and update their barrel exports:

```text
lib/domain/
├── enum/
│   └── <entity>_type.dart
├── models/
│   └── <entity>.dart
└── repository/
    └── <entity>_repository.dart

lib/data/
├── dto/
│   └── <entity>_dto.dart
├── datasource/
│   ├── local/
│   │   └── <entity>_local_datasource.dart
│   └── remote/
│       └── <entity>_remote_datasource.dart
├── mapper/
│   └── <entity>_mapper.dart
└── repo_impl/
    └── <entity>_repository_impl.dart
```

## 2. Barrel File Templates

- `lib/features/<feature_name>/bloc/bloc.dart`:
  ```dart
  export '<feature_name>_bloc.dart';
  ```
  (Event and state files use `part of '<feature_name>_bloc.dart';`, so `bloc.dart` exports only the main bloc file.)
- `lib/features/<feature_name>/<feature_name>.dart`:
  ```dart
  export 'bloc/bloc.dart';
  export 'page/<feature_name>_page.dart';
  export 'widgets/widgets.dart';
  ```
- `lib/domain/domain.dart`:
  ```dart
  export 'enum/enum.dart';
  export 'models/models.dart';
  export 'repository/repository.dart';
  ```
- `lib/data/data.dart`:
  ```dart
  export 'datasource/datasource.dart';
  export 'dto/dto.dart';
  export 'mapper/mapper.dart';
  export 'repo_impl/repo_impl.dart';
  ```

## 3. Mandatory Rules per Layer

1. **Repository Contract (`lib/domain/repository/`)**:
   - Return `Future<Result<T>>` from `package:<package_name>/core/core.dart`.
   - `Bloc`/`Cubit` may only depend on the `Repository` interface from `package:<package_name>/domain/domain.dart`, never directly on `DataSource`.
2. **Models & DTOs (`lib/domain/models/`, `lib/data/dto/`, `@freezed`)**:
   - Properties are non-nullable by default (`required`).
   - `List` properties must be non-nullable with `@Default([])`.
   - Persistent offline-first entities must include `id` (UUID v4), `createdAt`, `updatedAt`, `deletedAt`, and `syncStatus`.
3. **BLoC, Event & State (`lib/features/<feature_name>/bloc/`, `@freezed`)**:
   - Use the `part`-based layout (`part '<name>_bloc.freezed.dart';`, `part '<name>_event.dart';`, `part '<name>_state.dart';`) and export only `'<name>_bloc.dart'` from `bloc.dart`.
   - Register each event explicitly in the constructor (`on<_Event>(_onHandler);`) — avoid nested `event.when(...)` dispatchers; write one flat `_on<EventName>` handler per event (synchronous `void` when not async) and initialize dependencies directly without `_internal`.
   - Must define `factory <Name>State.initial(...)` and use `ViewStatus` from `package:<package_name>/core/core.dart`. When the feature handles write mutations (forms/sheets), separate `actionStatus` from `status` and share a generic `_runMutation<T>` helper for `Result<T>`.
   - Use trailing commas on all arguments in `emit(...)` and `state.copyWith(...)`.
4. **UI (`lib/features/<feature_name>/page/` & `widgets/`)**:
   - Use design system tokens (`ColorPalette`, `AppSpacing`, `AppCornerRadius`, text theme) — zero hardcoded colors or magic numbers.
   - Use `Column(spacing: ...)` / `Row(spacing: ...)`, `DecoratedBox` + `Padding` + `SizedBox.square`, and avoid `EdgeInsets.fromLTRB`.
   - Never write `Widget _buildX()` helper methods; extract into private `StatelessWidget`/`StatefulWidget` classes.
   - Route UI text through localization (`context.l10n`).
   - Never import internal files from other features; share entities/repositories via `lib/domain/`.
   - Keep global widgets and shared bottom sheets/pickers **BLoC-agnostic** (callback + lightweight status stream) so each screen uses only its own exclusive BLoC.
5. **Documentation**:
   - Add concise docstrings to classes, DTOs, models, fields, and repository methods.

## 4. Final Verification

After scaffolding the module, run (with `fvm` if `.fvmrc` exists):

```bash
dart run build_runner build --delete-conflicting-outputs
flutter analyze
```
