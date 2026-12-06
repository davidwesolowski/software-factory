# PR description format

The whole body should fit on about one screen. Write in plain English, one person to another. Leave out any section that doesn't apply — except **Merge danger**, which always names the door and the blast radius so the reviewer knows the risk before reading the code.

## Template

````markdown
Closes #<issue>

## Why

<Exactly one sentence: the problem, and what becomes possible once this ships.>

## What changes

- <1–4 bullets on behaviour the user or the code's callers will notice; for a refactor, what moved and what stays the same. Don't list files.>

## How it works

<Only when there's a hard part (step 3 of the skill). One sentence that sets up the view, then one to three views from the catalogue below.>

```<diff|text|ts|mermaid>
<the view>
```

## Evidence

<The strongest proof you have that this change works, as before/after. See "Evidence" below.>

| Before | After |
| --- | --- |
| <screenshot, failing test or output> | <screenshot, passing test or output> |

- <One line per check that actually ran: the test suite, a manual check. Name the gaps: "not checked on Windows".>

## Merge danger

- **Door:** <one-way | two-way> — <what reverting would or wouldn't undo>
- **Blast radius:** <a word or two> — <what could break, and for whom>
- <0–2 bullets: where to look first, deliberate omissions, known shortcuts.>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
````

## Evidence

Show the strongest evidence you have, best first:

1. **Screenshots**, when the change is visual. Use one table row per screen or state, with a short label above the table when there's more than one. A new screen has no "before": use a single **After** column.
2. **A test that fails before and passes after**, written as pseudocode:

   ```text
   save(unchanged document)
     before: writes the file again, mtime changes
     after:  returns the cached version, nothing written
   ```

3. **Command output** before and after, cut to the lines that differ.

Show a "before" only if you saw it: the old screenshot, or the test or command run on the base branch. Otherwise show the "after" alone. A refactor has no before/after behaviour: its evidence is the unchanged test suite passing.

Images:

- An image committed in the repo: link it by full commit SHA so it doesn't change when the branch moves: `![after](https://github.com/<owner>/<repo>/blob/<sha>/<path>?raw=true)`.
- An image you don't have a URL for: put `<!-- drag screenshot here -->` in the cell and tell the user in your report.

## Merge danger

- **Door:** two-way when reverting the merge restores everything as it was. One-way when something survives a revert: data migrated, rewritten or deleted, files written outside the repo, a published package or API, messages sent, a format other code or people now depend on. Name what survives.
- **Blast radius:** everything the change could affect if it's wrong, not only the files it touches: stored data, consumers of an API, other platforms, layout and responsiveness, performance. Lead with a word or two (`export output`, `none outside the editor`), then one clause on what could break.

## Views catalogue

Pick the smallest view that makes the point. Put each one next to the sentence it supports, and show only the calls, fields, files and states the reviewer needs. Use `diff` when the shape already existed and the point is what changed. Show the whole block when most of it is new.

**A rule or algorithm** as pseudocode:

```text
on save(document)
  if content is unchanged → return cached version
  write to a temp file, then rename over the old one
  push one undo step
```

**A changed rule** as a pseudocode diff:

```diff
 on export(report)
+  if any section has a missing image → block, list the sections
   render each page
   write the file
```

**A data shape** (a stored format, an API payload, a shared type):

```diff
 type Order = {
   items: Item[]
+  discount?: { code: string; percent: number }
 }
```

**Flow across processes or files** as a call tree, or as a Mermaid sequence diagram when the order matters:

```text
<UploadButton>          client
  POST /files           ─┐
    hashFile            server
    storeAtomically     bucket/<hash>
  update store          client
```

```mermaid
sequenceDiagram
  Client->>Server: POST /files
  Server->>Storage: put <hash>
  Server-->>Client: { id, size }
```

**Moved responsibilities** as a shallow file tree:

```diff
 src/
+├── storage.ts        # owns files on disk
 └── routes.ts         # only routes, no file logic now
```

**A component tree** when state or ownership moved:

```diff
 <Editor>
   useDocument()
+  <ImageLayer>         # drag + resize
```

## Don't

- Don't write a file-by-file changelog; the diff already is one.
- Don't paste code the reader can find in the diff. Pseudocode or a shape beats a code excerpt.
- Don't say "as discussed". State the decision.
- Don't claim tests that didn't run, and don't write "should work".
