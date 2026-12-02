# Validator Rule IDs

Every finding emitted by `bin/validate-config.js` (via `src/rules.js`) carries a `rule` identifier, a `severity` (`error` or `advice`), and the [SPEC.md](../SPEC.md) rule number (`spec`) it enforces (or `-` when the finding concerns configuration syntax or ignore handling rather than a numbered spec rule).

Any rule ID listed below can be suppressed in `codepact.config.json` via the `"ignore"` array.

## Summary Table

| Rule ID | Default Severity | Spec Rule | Purpose |
| --- | --- | --- | --- |
| `malformed` | `error` | `-` / `3` | Configuration file or field does not match the expected JSON shape or `u32` bounds. |
| `unknown-key` | `error` | `-` | Top-level configuration contains an unrecognized property. |
| `inverted-block` | `error` | `3` | Range declares `low > high`. |
| `reserved-range` | `error` | `2` | Range overlaps the reserved `0-99` diagnostic block. |
| `block-overlap` | `error` | `4` | Two or more enum ranges overlap. |
| `gapless-allocation` | `advice` | `5` | Adjacent ranges leave no free gap for future growth. |
| `unknown-rule` | `error` | `-` | `"ignore"` references a rule ID that does not exist. |
| `duplicate-ignore` | `advice` | `-` | `"ignore"` lists the same rule ID more than once. |
| `suppressed-error-rule` | `advice` | `-` | `"ignore"` suppresses an `error`-severity rule. |

---

## Rule Reference

### `malformed`
- **Severity:** `error`
- **Spec rule:** `-` (top-level / `ranges` / `ignore` shape) or `3` (block bounds)
- **When it triggers:** The configuration root is not a JSON object, `ranges` is not an object, `ignore` is not an array of strings, or a block entry is not a two-element `[low, high]` array of `u32` integers (`0` to `4294967295`).
- **Example messages:**
  ```text
  error: malformed
    The configuration must be a JSON object.

  error: malformed [SPEC rule 3]
    TokenError must be a two element array of the form [low, high].
  ```

### `unknown-key`
- **Severity:** `error`
- **Spec rule:** `-`
- **When it triggers:** The top-level configuration object includes a key other than `ranges`, `ignore`, or `$schema`.
- **Example message:**
  ```text
  error: unknown-key
    Unknown top-level key "range". Expected "ranges", "ignore" or "$schema".
  ```

### `inverted-block`
- **Severity:** `error`
- **Spec rule:** `3` ([SPEC.md#3-contiguous-blocks](../SPEC.md))
- **When it triggers:** A range declares `[low, high]` where `low > high`.
- **Example message:**
  ```text
  error: inverted-block [SPEC rule 3]
    TokenError declares 199-100, which is inverted. Blocks are [low, high].
  ```

### `reserved-range`
- **Severity:** `error`
- **Spec rule:** `2` ([SPEC.md#2-reserved-range](../SPEC.md))
- **When it triggers:** A range allocates any code inside the reserved `0-99` diagnostic range (`low <= 99`).
- **Example message:**
  ```text
  error: reserved-range [SPEC rule 2]
    TokenError allocates 50-149, which overlaps the reserved 0-99 range.
  ```

### `block-overlap`
- **Severity:** `error`
- **Spec rule:** `4` ([SPEC.md#4-non-overlapping-blocks](../SPEC.md))
- **When it triggers:** Two named enum blocks share at least one code (`a.high >= b.low`).
- **Example message:**
  ```text
  error: block-overlap [SPEC rule 4]
    TokenError owns 100-199 and RouterError owns 150-249. Overlapping blocks make every other allocation rule unenforceable.
  ```

### `gapless-allocation`
- **Severity:** `advice`
- **Spec rule:** `5` ([SPEC.md#5-leave-room-to-grow](../SPEC.md))
- **When it triggers:** Two adjacent blocks leave zero unused codes between them (`current.low === previous.high + 1`).
- **Example message:**
  ```text
  advice: gapless-allocation [SPEC rule 5]
    TokenError ends at 199 and RouterError starts at 200 with no gap between them. Leave room for future variants.
  ```

### `unknown-rule`
- **Severity:** `error`
- **Spec rule:** `-`
- **When it triggers:** An entry in `"ignore"` does not match any known validator rule ID.
- **Example message:**
  ```text
  error: unknown-rule
    "nonexistent-rule" is not a known rule id. An ignore entry that matches nothing looks like a typo for a rule you meant to suppress.
  ```

### `duplicate-ignore`
- **Severity:** `advice`
- **Spec rule:** `-`
- **When it triggers:** The same rule ID appears more than once in `"ignore"`.
- **Example message:**
  ```text
  advice: duplicate-ignore
    "gapless-allocation" is listed more than once.
  ```

### `suppressed-error-rule`
- **Severity:** `advice`
- **Spec rule:** `-`
- **When it triggers:** `"ignore"` suppresses a rule whose default severity is `error`.
- **Example message:**
  ```text
  advice: suppressed-error-rule
    "block-overlap" reports genuine collisions rather than style. Suppressing it workspace-wide hides the exact class of bug this tooling exists to catch.
  ```
