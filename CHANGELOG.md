# Changelog

All notable changes to `asignua/filament-translatable-fields` are documented here.

## v1.1.0 - 2026-11-10

- Requires Filament ^5.11.2; replaced deprecated Filament API calls: Requires Filament ^5.11.2; no deprecated Filament API is used (verified with phpstan-deprecation-rules).
- Laravel 13 deprecations: the workbench panel uses `PreventRequestForgery` (with a `VerifyCsrfToken` fallback for Laravel 12). Laravel 12 is still supported.

## v1.0.3 - 2026-10-25

- Screenshots and the cover carry the «made in asign» mark; README shows the Stand With Ukraine badge.
- Dependency updates (CI actions, dev tooling).

## v1.0.2 - 2026-10-08

- `requiredAny()` now works for rich editors: an empty Tiptap document counts as an empty language (Laravel's `required_without_all` treated it as filled, so a post with every language of `body` empty saved without an error).
- The tabs are built from the injected component instead of a captured `$this`, so inside a Repeater/Builder each item uses its own `Get`/`$record`/`locales()`/`requiredAny()` context, not the last item's.
- `TranslatableEntry` / `TranslatableColumn` read the entry's own record or array state: a JSON `RepeatableEntry` item shows its own translation map (not the parent's attribute), and an infolist with `->state([...])` or a table with array records no longer throws a `TypeError`.
- `HandlesTranslatableFields::translatableModel()` returns the related model in a RelationManager / `ManageRelatedRecords` page (it fataled / returned the owner), and throws a clear exception when no model can be found.
- The factory's own `validationAttribute()` is kept as the base of the language-aware message (`заголовок (English)`).
- `composer.json` description no longer promises a chosen-locale API that does not exist.

## v1.0.1 - 2026-10-05

- A record-bound `fill()` without data (a record Action's default mount, a custom page with `->record()`) hydrates the stored value as it is; it no longer turns a value that only looks blank as HTML (a body made of a custom block, the text `<3`) into `null`, which wiped it on save.
- "Empty" badges and the "Copy from <default>" confirmation treat an element with `data-type` (custom block, merge tag) as content, and plain text such as `<3` or `a < b` is no longer judged by `strip_tags()`.

## v1.0.0 - 2026-10-03

- `TranslatableTabs::make('title', fn (string $locale) => TextInput::make('title'))` and `Translatable::field(TextInput::make('title'))`: one tab per language around a field, one input per language bound to `title.{locale}`; the whole translation map is in the form state at once.
- Works in a JSON `Repeater`/`Builder`, a `->relationship()` repeater, a resource page and a model-less settings page.
- Hydrates from `getTranslation($field, $locale, false)` only when the field really belongs to the record's schema; array state (JSON items, settings) is left as it is.
- Validation: `requiredDefault()`, `requiredIn([...])`, `requiredAll()`, `requiredAny()`; messages name the language (`Title (English)`).
- "Copy from <default>" hint action, "empty" / error badges on tabs, per-field `locales([...])`.
- Data passed to `fill()` / `mutateFormDataBeforeFill()` is kept; the record is read only when the field did not arrive as a translation map. A record-bound `fill()` without data (a record Action's default mount) reads the record too, before the language inputs hydrate, so their own hooks see the record value.
- `requiredDefault()` follows the field's own default when its `locales()` leave the global one out; `requiredAll()` covers the field's own `locales()`; `requiredAny()` on a single language is `required()`.
- "Copy from <default>" asks before overwriting a filled language and, with the default empty, shows a "nothing to copy" notification (it is never rendered disabled: the inputs are not live, so a server-side disabled state would go stale while the editor types); the `!` badge also covers errors nested under a language.
- `HandlesTranslatableFields` page trait (optional): `fillTranslations()` for models with `$guarded = ['*']`, cleared languages stored as `''`.
- `TranslatableColumn` and `TranslatableEntry`: current language, then the default, then any filled one, with a `[en]` marker; cross-language search (case-insensitive on PostgreSQL and MySQL/MariaDB, through `whereHas()` for `team.name`) and sorting by the shown text (blank-after-trim values and languages cleared to JSON `null` fall through — on MySQL/MariaDB too, where `json_unquote()` would otherwise yield the string `'null'`; columns qualified).
- `TranslatableFields` registry (locales, default locale, labels with the region for `pt_BR`-style codes) over config, an app-defined `translatable.locales`, then `app.locale` + `app.fallback_locale`.
- Translations in 10 languages.
