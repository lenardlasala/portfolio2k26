# Portfolio conventions

- All existing and future sections must use the shared typography in `src/app.css`.
- Use Roboto through `--font-body` and `--font-heading`, matching the Contact and Ctrl C panels. The italic “for” in Moment uses Perfectly Nineties as a display accent.
- The typing playground uses Roboto Mono for the typing passage, statistics, and keycaps.
- Use `--type-title` for display headings, `--type-section` for section headings, `--type-body` for paragraphs and card titles, and `--type-small` for navigation, labels, metadata, and captions.
- Use `--line-heading`, `--text-line-height`, `--line-card`, and `--line-ui` for the corresponding text roles. Card titles and hover descriptions must share size and line height.
- Use global heading defaults or the `.type-display`, `.type-heading`, `.type-subheading`, `.type-body`, and `.type-label` classes. Component overrides must reuse these tokens; do not add arbitrary font sizes or breakpoint-specific type scales.
- Keep both themes, responsive wrapping, and reduced-motion behavior working.
