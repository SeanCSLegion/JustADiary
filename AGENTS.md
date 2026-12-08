# JustADiary iOS agent guide

## Project scope

This repository is the product-semantics reference for JustADiary. Android should match data meaning, backup compatibility, and user-visible outcomes while using its own platform conventions. Do not use the historical HarmonyOS project as a current implementation reference.

## Source map

- `JustDiary/App`: application entry and lifecycle integration.
- `JustDiary/Views/RootView.swift`: app navigation and cross-screen state.
- `JustDiary/Views/<Feature>`: Home, Diary, Footprint, Search, Settings.
- `JustDiary/Views/Components`: shared components and adaptive layout.
- `JustDiary/ViewModels`: screen state and user-action coordination.
- `JustDiary/Data`, `Models`, `Services`: storage, domain types, and system services.
- `JustDiary/Resources`: string catalog, assets, and generated localization inputs.
- `JustDiaryTests`, `JustDiaryUITests`: unit and UI verification.
- `docs/README.md`: documentation map; `docs/architecture.md` describes boundaries and cross-platform ownership.
- `generate_project.py`: source of truth for the Xcode project. Regenerate after adding or removing project files; do not hand-edit generated project settings.

## Change rules

1. Read the relevant page guide and nearby code before changing behavior. Validate issue descriptions and suggested fixes against the implementation and platform behavior.
2. Keep SwiftUI views focused on presentation and event forwarding. Coordinate screen state in ViewModels, persistence in the repository, and OS capabilities in services.
3. Preserve `.jdiary` compatibility, database migrations, stable bundle identifiers, accessibility, Dynamic Type, reduced-motion behavior, and iPhone Duo window geometry.
4. Keep cross-feature UI in `Views/Components`; keep page-only components with their page. Avoid generic utility buckets and duplicate sources of truth.
5. Add only referenced assets and localization entries. Keep `.build`, DerivedData, simulator output, and user-specific Xcode state out of version control.
6. Never commit personal Team IDs, signing credentials, local database contents, or machine-specific paths.
7. Update the relevant docs when behavior, architecture, build instructions, or project generation changes.

## Build and verification

- Run `python3 generate_project.py` after changing the source tree or generated build settings.
- Build with `xcodebuild -project JustDiary.xcodeproj -scheme JustDiary -destination 'platform=iOS Simulator,name=iPhone 18 Pro' build` when that simulator is installed.
- Use `docs/README.md` to find page-specific behavior and design constraints.
- Keep test/build output under the ignored `.build/` directory.
