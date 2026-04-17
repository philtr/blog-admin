# BlogAdmin

Native macOS editor for Markdown posts and photos. The app reads and writes
files directly in a target content repo and does not need a local web server.

## Setup

1. Open the Swift package in Xcode:

   ```bash
   open Package.swift
   ```

2. Run the app from Xcode, or from Terminal:

   ```bash
   swift run
   ```

## Usage

- Click **Choose Folder** and select the content repo root.
- The selected repo must contain `nanoc.yaml`.
- Posts are read from `src/posts/notes`, `src/posts/links`, and `src/drafts/notes`.
- Photos are read from `src/photos`.
- Use **New Post** to create a post with a generated filename.
- Use **Images** to import files into a post folder. Single-file posts are
  automatically converted to `index.md` folders first.

## Notes

- Front matter is parsed by the app and rewritten on save.
- The app is currently tailored to the content layout used by
  `phillipridlen.com`, but it is now maintained as its own repo.
