Mobile Config Scanner

Client-side HTML tools that scan `AndroidManifest.xml` and iOS `Info.plist`/`.entitlements` files for common security misconfigurations. Paste or drop a file in, get a severity-ranked findings list. No build step, no server, no dependencies — all parsing happens in the browser and nothing is uploaded.

## Tools

| Tool | File | Scans |
| --- | --- | --- |
| Manifest Scanner | `manifest-scanner.html` | `AndroidManifest.xml` |
| Plist / Entitlements Scanner | `plist-scanner.html` | `Info.plist`, `.entitlements` |

## Usage

Open the relevant `.html` file in any browser.

1. Paste the file contents (or drag a file onto the panel / click browse).
2. Click **Scan**.
3. Review findings, sorted critical → high → medium → low.
4. Click a severity tile to filter; **export report** downloads the results as Markdown.

## What they check

**Manifest Scanner:** debuggable/backup flags, cleartext traffic, exported components without permissions, StrandHogg-style task hijacking, deep link / intent filter issues, exported content providers, permission protection levels, `QUERY_ALL_PACKAGES`, hardcoded secrets.

**Plist / Entitlements Scanner:** App Transport Security exceptions, URL scheme / Universal Links issues, keychain and data-protection entitlements, macOS hardened runtime opt-outs (sandbox, library validation, W^X, JIT, debugger), background modes, exposed Documents directory, weak permission-prompt strings, hardcoded secrets.

Full check lists are documented as comments in each `scan()` function.

## Limitations

Both are heuristic, static scanners — not full security audits or compliance verdicts. They can't see runtime behavior, code-level validation, or config defined outside the manifest/plist (e.g. `@string` resource refs, external Network Security Config files). Treat findings as a starting checklist for human review.

## Contributing

New checks are welcome. Each finding should state *why* it matters and give a concrete fix, matching the existing style in `scan()`.
