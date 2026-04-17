# Repo Guide for Agents

Quick orientation to the standalone BlogAdmin repo.

## Top-level
- `Package.swift`: SwiftPM manifest for the macOS app.
- `Sources/BlogAdmin/`: SwiftUI app source.
- `Tests/BlogAdminTests/`: SwiftPM test suite.
- `Resources/`: App assets bundled by SwiftPM.

## App structure
- Entry: `Sources/BlogAdmin/App.swift`
- Main UI: `Sources/BlogAdmin/Views/ContentView.swift`
- Models: `Sources/BlogAdmin/Models/`
- Services: `Sources/BlogAdmin/Services/`
- Utilities: `Sources/BlogAdmin/Utilities/`

## Expected target repo layout
- `nanoc.yaml`
- `src/posts/notes/`
- `src/posts/links/`
- `src/drafts/notes/`
- `src/photos/`

## Commands
- Run tests: `swift test`
- Launch locally: `swift run`

## Notes
- Content should avoid non-ASCII unless existing files already use it.
