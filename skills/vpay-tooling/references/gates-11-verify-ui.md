# 11. verify-ui

Part of the `vpay-tooling` skill: read [SKILL.md](../SKILL.md) first. It continues [gates.md](gates.md).

## 11. `verify-ui`

Shell, not a `cargo xtask`, and that is a decision rather than laziness: the
highest-risk check is that a daisyUI 4 class daisyUI 5 removed **still parses
and still renders** — it just silently stops styling anything, and every test
keeps passing. Nothing else in `just ci` would notice.

The recipe's own header says "Eleven numbered checks over twelve greps"; count
the body and you get twelve, because the numbering is non-contiguous — 6 was
deleted, 7a split three ways, and 5b and 7b-ii were added. **Count the greps in
the recipe, not the header**, which is the authority rule applied to the very
file it is about. Each check accumulates into `fail` and the
recipe `exit $fail`s at the end, so it reports **every** violation, not just
the first. The numbering is non-contiguous — check 6 was deleted, 7a was split
three ways, 5b and 7b-ii were added. Read the recipe body, not its header
paragraph.

| #      | Refuses                                                                                                                                                                                                                                                                                                                                | Scope                             |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| 1      | a hard-coded palette colour: `(bg\|text\|border\|ring\|fill\|stroke\|from\|via\|to\|decoration\|outline\|shadow\|accent\|caret\|divide\|placeholder)-(red\|green\|blue\|amber\|slate\|…\|black\|white)`                                                                                                                                | `frontends/apps`, `examples/shop` |
| 1b     | an arbitrary colour value: the same prefixes followed by `-[#`, `-[rgb`, `-[hsl`, `-[oklch`, `-[color-mix`                                                                                                                                                                                                                             | same                              |
| 2      | a daisyUI 4 class daisyUI 5 removed: `form-control`, `label-text`, `label-text-alt`, `btn-group`, `input-group`, `card-compact`, `input-bordered`, `select-bordered`, `textarea-bordered`, `tabs-bordered`, `tabs-lifted`, `tabs-boxed`                                                                                                | same                              |
| 3      | `!important`, outside three documented exemptions                                                                                                                                                                                                                                                                                      | same                              |
| 4      | a `cva(` call outside a component package                                                                                                                                                                                                                                                                                              | `frontends/apps`, `examples`      |
| 5      | importing `@vpay/ui` — the package was **deleted 2026-09-12**. Covers `from`/`import`/`require(`/`resolve(`, `@import`, and a `"@vpay/ui":` dependency key                                                                                                                                                                             | tree                              |
| 5b     | path-reaching into it: `"../ui/src"`, `"frontends/packages/ui"`                                                                                                                                                                                                                                                                        | tree                              |
| 6      | **deleted.** It was a 200-line ceiling on `@vpay/ui` files; after the package went, its pathspec matched nothing, the loop body never ran and `fail` stayed 0. A check that cannot fail reads as coverage it no longer provides                                                                                                        | —                                 |
| 7a-i   | a computed class name: `className\s*=\s*{`                                                                                                                                                                                                                                                                                             | `frontends/apps`                  |
| 7a-ii  | a status-colour theme token: `(bg\|text\|border\|ring\|fill\|stroke\|divide\|outline\|shadow)-(state-[a-z]+-(fg\|bg\|border)\|destructive(-foreground)?)`                                                                                                                                                                              | `frontends/apps`                  |
| 7a-iii | a class attribute over 60 characters: `className="[^"]{61,}"`                                                                                                                                                                                                                                                                          | `frontends/apps`                  |
| 7b     | a daisyUI **component** class. The alternation deliberately omits `table`, `select` and `mask` (real Tailwind utilities — `table-fixed`, `select-none`, Tailwind 4's `mask-*`) and omits `collapse` outright, because daisyUI's `.collapse` and Tailwind's `visibility: collapse` are the same token and a grep cannot tell them apart | `frontends/apps`                  |
| 7b-ii  | `table`/`select`/`mask` when daisyUI-modifier-suffixed or bare. One exemption: `frontends/apps/checkout/src/components/locale-switch.tsx`                                                                                                                                                                                              | `frontends/apps`                  |

**How you trip it, in rough order of frequency:** writing `bg-red-500` instead
of a theme token; copying a daisyUI 4 tutorial and using `form-control` or
`label-text`; a Tailwind class string in an app that runs past 60 characters;
`className={cn(…)}` in an app.

Check 1 has been widened twice against measured holes: it no longer requires
`className=` earlier on the same line (a class held in a lookup object — the
checkout's `TONE_CLASS` is exactly that shape — used to be invisible), and it
no longer requires a numeric suffix (`bg-black/40` used to pass).

## 12. `verify-migrations`

**Refuses:** any `backends/migrations/*.sql` whose SHA-256 differs from its
line in `backends/migrations/MANIFEST.sha256`, and any manifest line whose file
is no longer on disk. Only `*.sql` — that is what `sqlx::migrate!` reads;
`backends/migrations/README.md` is not a migration and no database ever hashed
it.

**Implements:** `cargo xtask verify-migrations`, `verify_migrations` in
`.xtask/src/main.rs`.

**Why it exists:** `sqlx::migrate!` stores a SHA-384 of each file's whole bytes
in `_sqlx_migrations.checksum` and **refuses to boot** when a file no longer
hashes to what the database recorded. A reflowed comment bricks every database
that applied the original. That is not hypothetical — PR #39 did it to
migration `0028` (issue #76), which is why this gate exists.

**How you trip it:** editing a shipped migration at all. Reformatting,
reflowing a comment, fixing a typo in a comment — all of it.

**The fix is never to regenerate.** `just migrations-manifest` is
**append-only**: it refuses to rewrite a line whose hash changed and refuses to
drop a line whose file is gone. If it rewrote lines, this gate would be one
anybody could silence with one command, and the command's name would make that
look like the fix rather than the mistake. Revert the file and write a **new**
migration that corrects it. See `docs/runbooks/migrations.md`.

What the gate does not stop is someone who edits a migration _and_ hand-edits
its manifest line — nothing can, since whoever can edit two files can edit
three. What it buys is that the edit becomes a one-line diff on a file whose
only purpose is to be reviewed.

## 13. `verify-versions`

_The thirteenth gate, 2026-09-17 ([#201](https://github.com/vaam-apps/vpay/pull/201))._

**Refuses:** a release-please-owned version reference that disagrees with the
others (`.release-please-manifest.json`'s `"."`, each `json` extra-file's
`$.version`, and every `x-release-please-version`-annotated line in a `generic`
extra-file); a file listed in `release-please-config.json`'s `extra-files` that
carries **no** `x-release-please-version` line at all, because the `generic`
updater rewrites only annotated lines, so an unannotated entry is a version
that has silently stopped being bumped; an annotated line with no semver on it
to replace; and — the direction that actually bites — **an internal Cargo
`version = "…"` pin with no annotation**, in _any_ `Cargo.toml` in the tree,
not only the listed ones.

**Implements:** `cargo xtask verify-versions`, `verify_versions` and
`release_please_extra_files` in `.xtask/src/main.rs`.

**Why the Cargo half exists, in one sentence you should not have to rediscover:**
`deny.toml`'s `[bans] wildcards = "deny"` forces every internal dependency to
carry `version = "X.Y.Z"` beside its `path`; a bare `"0.1.0"` is `^0.1.0`, and
a 0.x caret range does not cross a minor boundary. There are **fourteen such
pins as of 2026-09-17** — eleven in the root manifest and three in member
manifests, the latter findable only by running `cargo metadata`, not by
reading. Miss one and the release pull request does not look untidy, it **fails
to resolve**: `failed to select a version for the requirement vpay-core =
"^0.1.0"`.

> **The `extra-files` entry shape is load-bearing, and the obvious spelling is
> the trap.** A **bare string** is refused outright. release-please's `base.ts`
> does not give a bare string the annotation-only `Generic` updater — it infers
> one from the extension: `.json`/`.yaml`/`.yml`/`.toml`/`.xml` each get a
> _typed_ updater composed with `Generic`, and a typed updater **reparses and
> re-serialises the document**, destroying every comment in it. Measured on
> vpay's own v0.1.1 release (2026-09-17/18): `deploy/helm/vpay/Chart.yaml` went
> from 48 lines to 13, its `version:` was **downgraded** 0.2.0 → 0.1.1 because
> `$.version` is the top-level key, and `appVersion` — the field actually
> annotated — was left alone, because the annotation had just been serialised
> away. `pubspec.yaml` lost its comments the same way. The only form this
> repository allows is `{"type": "generic", "path": …}`
> ([#204](https://github.com/vaam-apps/vpay/pull/204)).

**How you trip it:** adding a fifteenth internal dependency and annotating
nothing — an ordinary thing to do that gives no hint it has armed the next
release. Or adding a `.yaml`/`.toml`/`.json` extra-file as a bare string.

**What it deliberately does not check:** an annotated line in a file the config
does **not** list. That needs a whole-tree walk, and writing an annotation
while never touching the config is not a mistake anyone has made.

**A gate is allowed to be right about a broken tree.** `verify-versions` went
red one commit after it landed, on `master`, for exactly the regression it was
built for, and vpay recorded that rather than working around it — for a full
day, in its own gate table. [#204](https://github.com/vaam-apps/vpay/pull/204)
found the cause and restored both files;
[#206](https://github.com/vaam-apps/vpay/pull/206) gave the bare-string refusal
its first tests and moved `AGENTS.md`'s gate count to thirteen. **It is green
as of `0799a8d2` — 21 version references, all `0.1.1`.** If you find it red on
a branch, check whether that branch predates #204 before looking for a cause in
your own change.
