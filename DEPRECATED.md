# Deprecated — ksf_Forms_UI

**Status**: Deprecated. No source code was ever shipped in this repository.

## Reason for Deprecation

- Contains only ProjectDcs documentation and a README — no PHP source code.
- The UI adapter role it described (adapting ksf_Forms to FrontAccounting UI)
  is now handled by `ksf_FA_FormBuilder` (controllers, app shell, submit.php).
- `ksf_Forms` itself is deprecated; this adapter had nothing to adapt.

## Replacement

| Function | Replacement |
|----------|-------------|
| FA UI adapter for forms | `ksfraser/ksf_FA_FormBuilder` (`ksf_FA_FormBuilder` repo) |
| Form rendering (static HTML) | `ksfraser\FormBuilder\Service\FormRenderer` (`ksf_formbuilder` repo) |
| Form controller/routes in FA | `ksf_FA_FormBuilder` controllers (FormController, FieldController, etc.) |

## Archive

This repository is archived on GitHub. No further development will occur here.
