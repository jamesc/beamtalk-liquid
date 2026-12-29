# Changelog

## Unreleased

### Changed

- **Breaking: every class but `Liquid` and `LiquidError` has a new name**, with
  `Liquid` in front: `Template` is `LiquidTemplate`, `Parser` is `LiquidParser`, and so
  on. Beamtalk refuses a program in which two packages have a class of the same
  name, and names such as `Scope`, `Token` or `Template` are likely in others.
  So 0.1.0 can't be used together with the package `ofs`, which has a `Scope`.
  What the classes answer to is the same. A program that only sends `parse:` and
  `render:` needs no change.
- **Breaking: every class but `Liquid`, `LiquidTemplate`, `LiquidTemplateSet` and
  `LiquidError` is `internal`**, and so are the helper methods of these four. Another
  package can't name them any more.

### Added

- Templates for HTML: `Liquid parse: source options: #{#html => true}` escapes every
  output, and the filter `raw` says that a value is finished HTML.
- Templates in templates: `Liquid parseAll: sources options: opts` and
  `{% render 'name', x: value %}`. `LiquidError` has the field `template`.
- A template in pieces, for a page that sends only what changed: `LiquidTemplate shell`
  and `parts:`.
- `LiquidTemplate missingIn: vars` and `reads`: which variables a template reads, so
  that a test can compare them with what a page gives.
