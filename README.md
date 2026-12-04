# stencil

**Binding request data to a record safely — through an allowlist — proven both ways in CI.**

Mass assignment (over-posting) is a one-line bug with a big blast radius: a
handler copies *every* field of a request body onto a model, so an attacker adds
`"role": "admin"` or `"balance": 999999` to an innocent profile update and sets
fields they were never meant to touch. `stencil` shows the escalation
**actually happening**, then shows the allowlist blocking it — on every push.

```
apply_unsafe(profile, {display_name, role:admin, balance:999999})  ─► role=admin, balance=999999  → PRIV-ESC (the risk)
apply_safe(  profile, same payload, allowed={display_name,bio})    ─► role/balance untouched,
                                                                      display_name applied,
                                                                      [balance, is_verified, role] rejected  → BLOCKED
apply_safe(  profile, {display_name, bio}, allowed)                ─► both applied, nothing rejected  → OK
```

## How it works

[`stencil.py`](stencil.py):

- **`apply_safe(record, payload, allowed)`** — copies **only** the fields named
  in `allowed`; every other field in the payload is ignored and returned in a
  `rejected` list so the attempt is visible/loggable. Protected attributes
  (`role`, `balance`, `is_verified`, …) simply can't be reached from the
  request.
- **`apply_unsafe`** — merges the whole payload, included only to demonstrate
  the escalation in the tests.

Allowlisting the *writable* fields — rather than trying to blocklist the
dangerous ones — is what makes this safe as the model grows.

## Run it

Requires Docker.

```bash
bash tests/run_massassign.sh
```

Expected tail:

```
 stencil mass assignment: 8 passed, 0 failed
```

## Layout

```
stencil.py             apply_safe (allowlist) + apply_unsafe (the demo)
tests/test_stencil.py  the two-way proof (escalation demonstrated, then blocked; legit applies)
tests/run_massassign.sh runs it in a pinned Python image
.github/workflows/     CI: the mass-assignment proof + shellcheck
```

## Limits (what this does and does not prove)

- **Allowlist, never blocklist.** The safe path names the fields a request *may*
  set; a new sensitive column is protected by default. A blocklist forgets the
  field you add next week — that is the bug this demonstrates.
- **Bind per role / per action.** The writable set is not global: an admin form
  and a self-service profile form allow different fields on the same model.
  Choose `allowed` from the caller's role and the operation, not once for the
  type.
- **Framework binders have this feature — use it.** Rails strong parameters,
  DRF serializer `fields`, Pydantic models and ASP.NET bind-include express the
  same allowlist; stencil is the shape, not a replacement for your framework's
  binder.
- **It governs *which* fields, not *what values*.** Still validate the values of
  the allowed fields (length, type, range); allowlisting the field is necessary,
  not sufficient.

## License

MIT — see [LICENSE](LICENSE).
