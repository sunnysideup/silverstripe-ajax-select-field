# Breaking changes: 5 -> main

Compared: `5` (8cb2ca5) -> `main` (e17eb2c), generated 2026-12-07.

## Summary

The `main` branch only supports Silverstripe framework 6.3.10+ and drops the explicit PHP requirement. There are also a few behaviour changes in the search endpoint and the JSON passed to the field.

## Breaking changes

### PHP

- `AjaxSelectFieldTrait::search()` (used by `AjaxSelectField` and `AjaxMultiSelectField`) no longer sends the `Access-Control-Allow-Origin: *` header. Cross-origin requests to the default search endpoint that relied on it will now be blocked by the browser. Fix: add the header yourself in your own search endpoint or via middleware.
- `AjaxSelectFieldTrait::search()` now returns a 404 response when no `searchCallback` is set. Previously this caused a PHP error. Code that relied on the old behaviour will see a 404 instead.
- `AjaxSelectField` and `AjaxMultiSelectField`: the JSON props are now encoded with `JSON_HEX_APOS | JSON_HEX_QUOT | JSON_HEX_TAG | JSON_HEX_AMP`. The output is still valid JSON, but code or tests that compare the raw rendered string will see a different result (unconfirmed impact).
- The `lang` prop now tolerates a missing current user and gives an empty string instead of an error. Previously it was an error. Check any code that expects an error here.
- The field value is now read with `getValue()` instead of `Value()`. Subclasses that override only `Value()` will no longer have their override used here.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade to Silverstripe 6 first.
- The `php: >=7.1` requirement was removed. The effective PHP minimum is now whatever framework 6 requires.
