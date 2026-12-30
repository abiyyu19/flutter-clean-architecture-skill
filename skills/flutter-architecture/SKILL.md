---
name: flutter-architecture
description: Enforces Flutter Clean Architecture standards (layer boundaries, BLoC + Freezed + Result<T>, zero-hardcoded UI tokens, class-based widgets, and offline-first sync contracts) across any Flutter project. Use when designing, implementing, or reviewing Flutter features, core modules, BLoCs, models, repositories, or UI widgets.
---

# Flutter Clean Architecture Guidelines

Apply these standards to all new and modified Flutter/Dart code. Before importing project packages, read `pubspec.yaml` to resolve the active `<package_name>` and check whether the project uses FVM (`.fvmrc` / `.fvm/`) — if FVM is configured, prefix commands with `fvm flutter` / `fvm dart`.

## 1. Language & Documentation

- **Code vs UI Language**:
  - Identifiers (variables, functions, classes, files, folders, routes, models) must be in **English**.
  - User-facing UI strings must go through localization (`.arb` / `context.l10n`), never hardcoded in widgets.
- **Concise Code Comments**:
  - **Classes, DTOs, Models & Enums**: add a short class/enum description and brief field docstrings (`/// ...`) explaining units or purpose.
  - **Repository Contracts, Methods & Functions**: add concise docstrings explaining intent, key flow, or return value.

## 2. Folder Structure & Layer Boundaries

```text
lib/
├── main_*.dart / bootstrap.dart
├── l10n/
├── core/
│   ├── core.dart
│   ├── result/          # Result<T> (Ok / Error sealed class)
│   ├── error/           # Failure & Exception mapping
│   ├── enums/           # Global enums (e.g., ViewStatus, SyncStatus)
│   ├── typedefs/
│   ├── extension/
│   ├── database/        # Local DB (Drift) setup & tables
│   └── network/         # Dio client & API helpers
├── app/
│   ├── app.dart
│   ├── view/            # App root widget (MaterialApp.router)
│   ├── di/              # get_it dependency injection
│   ├── router/          # auto_route (AppRouter & route_names)
│   ├── style/           # ColorPalette, AppSpacing, AppCornerRadius, AppTextTheme, AppTheme
│   └── widgets/         # Shared reusable widgets
├── domain/
│   ├── domain.dart
│   ├── enum/            # Shared domain enums
│   ├── models/          # Shared @freezed domain models
│   └── repository/      # Abstract repository contracts (shared across features)
├── data/
│   ├── data.dart
│   ├── dto/             # Remote DTOs
│   ├── datasource/
│   │   ├── datasource.dart
│   │   ├── local/
│   │   └── remote/
│   ├── mapper/          # Row/DTO <-> Domain model mappers
│   └── repo_impl/       # Repository implementations
└── features/
    └── <feature_name>/
        ├── <feature_name>.dart
        ├── bloc/        # BLoC / Cubit, Event, State
        ├── page/        # Screen widgets (@RoutePage)
        └── widgets/     # Feature-specific widgets
```

### Mandatory Layer Access Rules
- **Repository-Only Access**: `Bloc` / `Cubit` must **never** call `LocalDataSource` or `RemoteDataSource` directly.
- **Data Flow**: `Bloc/Cubit -> Repository (lib/domain) -> RepositoryImpl (lib/data) -> Local/Remote DataSource (lib/data)`.
- **Presentation-Only Features**: `lib/features/` contains presentation only and must **not** import internal files of other features; shared entities and repositories always come from `lib/domain/`.
- **Multi-Screen Feature Submodules & Screen-Exclusive BLoC**: When a feature has 2+ full screens (e.g., list and detail), split it into screen submodules (`list/`, `detail/`) plus `shared/widgets/` for pure reusable UI. **Never** create `shared/bloc/` and **never** mount one screen's exclusive BLoC inside another screen via `MultiBlocProvider` — each screen owns 1 exclusive BLoC (with its own reads and mutations).
- **Barrel Files**: Maintain barrel exports (`*.dart`) per layer and feature for clean imports.

## 3. BLoC, State & Model Conventions (`freezed`)

- **Models & DTOs**:
  - Use `@freezed` and `@JsonSerializable()`.
  - Properties are **non-nullable by default** (`required`). Only use nullable (`?`) when proven nullable in DB schema or API payload.
  - `List` properties must be non-nullable with `@Default([])`.
- **BLoC State**:
  - Use `@freezed` with `factory <Name>State.initial(...)`.
  - If a page accepts navigation arguments, provide `factory <Name>State.fromArgs(...)` or a centralized mapper.
  - Use a global `ViewStatus` enum (`initial`, `loading`, `success`, `empty`, `failure`) instead of stacked boolean flags.
- **BLoC Implementation Style**:
  - Use the `part`-based library layout (`part '<name>_bloc.freezed.dart';`, `part '<name>_event.dart';`, `part '<name>_state.dart';`) with `part of '<name>_bloc.dart';` in event/state files; `bloc/bloc.dart` exports only `'<name>_bloc.dart'`.
  - Register each event explicitly in the constructor (`on<_Started>(_onStarted);`, etc.) — **avoid** a single `on<Event>(_onEvent)` with deeply nested `event.when(...)`.
  - Write one flat private handler (`_on<EventName>`) per event in the same order as registration; use synchronous `void` (no `async`) for synchronous handlers and read payload fields via `event.<field>`.
  - Avoid unnecessary `_internal` redirecting constructors; initialize dependencies directly in the primary constructor (e.g., `new({required this._repository}) : super(...)` on Dart 3.13+).
  - Separate `status` (page/stream loading) from `actionStatus` (form/sheet submissions) using `ViewStatus`; consolidate repeated `Result<T>` mutations into a generic `_runMutation<T>` helper and extract non-trivial stream mapping into a private helper (e.g., `_mapItemsToState`).
- **Formatting `emit`**:
  - Add trailing commas to every argument in `emit(...)` and `state.copyWith(...)` to preserve vertical formatting.

## 4. UI & Clean Dart Rules

- **Zero Hardcoded Styles**:
  - Never hardcode colors (`Color(0xFF...)`, `Colors.xyz`). Use `ColorPalette` tokens.
  - Use `AppSpacing`, `AppCornerRadius`, and `context.appTextTheme` (or project text/font tokens) instead of magic numbers.
- **Spacing & Padding**:
  - Use `Column(spacing: ...)` and `Row(spacing: ...)` instead of manual `SizedBox` spacers.
  - Use `ListView.separated` for dynamic lists.
  - Avoid `EdgeInsets.fromLTRB(...)`; prefer `const EdgeInsets.all(...).copyWith(...)` or `const EdgeInsets.symmetric(...).copyWith(...)`.
  - Use `SizedBox.square(dimension: ...)` for square dimensions.
  - Do not use `ScreenUtil` extensions (`.w`, `.h`, `.sp`).
- **Prefer `DecoratedBox`**:
  - Prefer `DecoratedBox` + `Padding` + `SizedBox` over `Container` when only decoration, padding, or fixed sizing is needed.
- **Class-Based Widgets (No `Widget _buildX()`)**:
  - Extract reusable widgets and section decompositions into private `StatelessWidget` / `StatefulWidget` classes (`_SectionName`) with `const` constructors and `final` fields.
- **Callback-Driven (BLoC-Agnostic) Reusable Widgets & Bottom Sheets**:
  - Global widgets (`lib/app/widgets/`) and cross-screen sheets/pickers (`shared/widgets/`) must **never** import `flutter_bloc` or depend on a feature BLoC directly.
  - Pass plain data, callback functions (`onSubmit`, `onUndo`, `onCreate`), and optional lightweight status streams (e.g., record `typedef` snapshots) so callers bind them to their own exclusive BLoC without coupling screens together.
- **Single-`if` Guard Clauses**:
  - Validate failure/exit conditions sequentially using flat guard clauses (`if (...) return;` / `continue;` / `throw`), avoiding nested `else` blocks or stacked `&&`/`||` conditions.

## 5. Offline-First & Sync Contract

Every persistent local entity designed for sync must include:
- `id`: `String` (client-generated UUID v4)
- `createdAt`: `DateTime` (UTC)
- `updatedAt`: `DateTime` (UTC)
- `deletedAt`: `DateTime?` (soft delete)
- `syncStatus`: `SyncStatus` (`pending`, `synced`, `conflict`)

## 6. Verification Checklist

After completing a phase or feature:
1. Run `dart run build_runner build --delete-conflicting-outputs` (with `fvm` if used) when touching generated files.
2. Run `flutter analyze` (with `fvm` if used) and ensure zero issues.
3. Run relevant tests with `flutter test`.
