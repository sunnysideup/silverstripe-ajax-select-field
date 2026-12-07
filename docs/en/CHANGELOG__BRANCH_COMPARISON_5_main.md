# Breaking changes: 5 -> main

Compared: `5` (8cb2ca5) -> `main` (b7a289c), generated 2026-12-07.

## Summary

`main` only supports Silverstripe framework ^6.3.10. The search response no longer sends a CORS header.

## Breaking changes

### PHP

- `AjaxSelectFieldTrait::search()` (used by `AjaxSelectField` and `AjaxMultiSelectField`) no longer sends `Access-Control-Allow-Origin: *`.
  - Likely break: cross-origin requests to the field's `search` action from another origin will be blocked by the browser.
  - Fix: add the header yourself, for example in your search callback's response handling or through middleware.
- `AjaxSelectFieldTrait::search()` now returns an empty 404 response when no `searchCallback` is set. Previously it failed with an error.
  - Likely break: only code that relied on the old behaviour. This is only likely if you use `searchEndpoint` and also call the `search` action.
- The JSON passed to the front-end component is now encoded with `JSON_HEX_APOS | JSON_HEX_QUOT | JSON_HEX_TAG | JSON_HEX_AMP` in both field classes.
  - Likely break: only custom code or tests that compare the rendered attribute string literally. The decoded content is the same. (unconfirmed)
- The value is now read with `getValue()` instead of `Value()` in both field classes.
  - Likely break: subclasses that override only `Value()` will no longer have that override used for the initial value. Override `getValue()` instead.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`.
  - Likely break: Silverstripe 4 and 5 projects cannot install this branch. Upgrade to Silverstripe 6 first.
- The explicit `php >=7.1` requirement was removed. The PHP version is now determined by framework 6, which needs a newer PHP than 7.1.
