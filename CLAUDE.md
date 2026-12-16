# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**embr.el** is an Emacs browser that uses headless Chromium (via CloakBrowser) as its rendering engine. Emacs acts as the display server, while a Python daemon handles browser automation.

## Architecture

Client-server over JSON lines on stdin/stdout:

```
Emacs (embr.el) ←→ JSON over stdin/stdout ←→ Python daemon (embr.py)
  UI / keybindings                            Playwright/CloakBrowser browser control
  Frame display                               CDP screencast or screenshot capture
  Canvas or JPEG rendering                    JPEG frames → file or Unix socket
```

**embr.el** (~3900 lines): Emacs Lisp major mode. Process management, async JSON protocol, two render backends (default + canvas), two frame sources (screencast + screenshot), link hints, tabs, bookmarks, zoom, mute, reader mode, page info, incognito mode.

**embr.py** (~1800 lines): asyncio daemon using CloakBrowser (Playwright API). Browser commands, CDP screencast, screenshot capture loop, canvas frame socket, domain-level ad blocking, extension loading (uBlock Origin, Dark Reader), incognito temp profiles.

**native/embr-canvas.c** (~400 lines): Emacs dynamic module for the canvas backend. Decodes JPEG frames with libjpeg-turbo straight into the Emacs 32 canvas pixel buffer (ARGB32), taking the canvas size from the image spec.

**setup.sh** (~140 lines): Creates Python venv at `$XDG_DATA_HOME/embr/.venv/` (default `~/.local/share/embr/.venv/`), installs `cloakbrowser[geoip]`, downloads browser. Separate flags for blocklist, uBlock Origin, and Dark Reader (downloaded from GitHub releases API). Builds in temp venv and swaps atomically; downloads fail loudly rather than replacing a good file with a truncated one.

## Frame Pipeline

Two frame sources (`embr-frame-source`):

- **`'screencast`** (default, recommended): CDP `Page.screencastFrame` pushes frames from Chromium. Python decodes base64 JPEG data and writes to disk or sends over Unix socket.
- **`'screenshot`**: Python polls `page.screenshot()` in a loop at target FPS. Older, slower.

Two render backends (`embr-render-backend`):

- **`'default`**: Python writes JPEG to `frame.jpg` in a private per-daemon runtime directory (`tempfile.mkdtemp`, mode 0700; the path comes back in the init response as `frame_path`), renames atomically. Emacs reads the file via `insert-file-contents-literally` and displays with `create-image` at `:scale 1`, flushing the previous frame from the image cache. A one-shot render timer is armed only while a frame is pending, rate-limited to `embr-fps`.
- **`'canvas`**: Python sends JPEG bytes over a Unix socket in the same runtime directory, with a 20-byte binary header (seq, width, height, length, stream id). Emacs native C module (`embr-canvas-blit-jpeg CANVAS JPEG-DATA`) decodes directly into the canvas pixel buffer (clipping to the canvas size read from the spec's `:data-width`/`:data-height`, black-filling the rest), then calls `canvas-refresh`. Requires Emacs 32+ (native canvas images). `embr-render-backend` defaults to `'auto` (`'default` behaves identically): `embr--canvas-probe` (Emacs support, module build, module load, smoke blit) decides once per session and `embr--select-backend` falls back to the JPEG file backend with a one-time notice.

## Buffer-Local State and Multi-Session

All per-session state is buffer-local in `embr-mode`. This enables normal + incognito sessions running simultaneously in separate buffers with separate daemon processes.

Key patterns:
- `embr--process`, `embr--pending-callbacks`, `embr--frame-path`, `embr--active-backend`, all timers, all canvas state are buffer-local (set via `setq-local` in `embr-mode`)
- Process filter (`embr--process-filter`) routes output to the correct buffer via `(process-get proc 'embr-buffer)` + `with-current-buffer`
- Canvas socket filter (`embr--canvas-socket-filter`) uses the same routing pattern
- Hover and render timers capture the owning buffer in a closure at creation time and use `with-current-buffer` in the tick function
- `embr--default-display-frame` captures `embr--frame-path` in a let binding before entering `with-temp-buffer` (buffer-local vars are not visible inside `with-temp-buffer`)
- Each canvas image gets a unique uninterned `:id` symbol derived from the buffer name (the image cache compares specs with `equal`, so a resize must produce a non-`equal` spec)

Incognito mode (`embr-browse-incognito`) uses the same `embr-mode` with `embr--incognito-flag` set. The daemon gets `EMBR_INCOGNITO=1` env var, uses `tempfile.mkdtemp()` for its profile, separate frame/perf-log paths, and `shutil.rmtree()` on quit.

## Key Design Patterns

- **JSON line protocol**: Each message is a single JSON line. Commands from Emacs have a `cmd` field and an `id` that the daemon echoes in the response, so `embr--send` can hold several callbacks in flight (`embr--pending-callbacks`) while fire-and-forget traffic (hover, frame acks) is interleaved. Responses include `url`, `title`, and optionally `error`. Use `json-serialize` / `json-parse-string` (Emacs 30.1+ native C JSON, not the old `json.el`).
- **Frame batching**: Process filter stashes latest frame in `embr--pending-frame` and arms a one-shot render timer (`embr--render-schedule`, rate-limited to `embr-fps`). The tick picks up the latest frame, skipping intermediate frames if Emacs can't keep up; an idle session has no periodic timer.
- **Sessions persist on change**: `embr--save-session` runs from every tab-list update and URL change (deduplicated against the last write) and removes the file when the last tab is closed; `embr--restore-session` keeps the file. Saving starts only once `embr--session-loaded` is set, because the init response already carries the daemon's blank tab.
- **Async with callbacks**: `embr--send` dispatches commands with optional callback. `embr--send-sync` blocks via `accept-process-output` for synchronous results.
- **Dual click modes**: `atomic` defers mousedown until drag is detected (better iframe compat); `immediate` sends mousedown instantly.
- **Ad blocking**: Domain-level route interception from blocklist.txt (~82K domains).
- **Extension loading**: Python collects extension dirs into a single `--load-extension=dir1,dir2` Chrome arg. Extensions auto-detected at startup if present.
- **Transient dispatch**: `C-c` opens a transient menu (`embr-dispatch`). Top-level bindings shown via `C-c ?` (`embr-dispatch-keys`). Both are `transient-define-prefix` forms.
- **kill-buffer-hook**: `embr--kill-buffer-cleanup` sends quit to the daemon when the buffer is killed by any means, preventing orphan processes.
- **Shared init params**: `embr--build-init-params` builds the init command alist from defcustom values. Used by both `embr-browse` and `embr-browse-incognito`.

## Development Notes

- No formal test suite. Testing is manual via interactive Emacs commands.
- No linter/formatter config. Emacs Lisp follows GNU conventions; Python is PEP-ish.
- `blocklist.txt` is in `.gitignore` -- downloaded by `setup.sh`, not checked in.
- Emacs 30.1+ required (native JSON via `json-serialize`/`json-parse-string`). Emacs 32+ required for the canvas backend. Python 3.10+ required.
- Browser profile persists at `~/.local/share/embr/chromium-profile/`.
- Extensions stored at `~/.local/share/embr/extensions/` (ublock/, darkreader/).
- Incognito uses temp profile wiped on quit. Separate frame path (`embr-incognito-frame.jpg`) and perf log (`embr-incognito-perf.jsonl`).

## Git Policy

Never stage, commit, or push unless explicitly told to do so. Any such instruction is a one-time approval for that specific action only — never treat it as recurring authorization for future operations.

## Validation

After modifying code, always run `make test` before finishing. This runs `make checkparens` (balanced parens), `make bytecompile` (byte-compilation), `make checkpy` (Python syntax), and `make shellcheck` (shell scripts). Do not consider the task complete if any check fails.

## Emacs Lisp Standards

All Elisp code must follow GNU Coding Standards and Emacs Lisp conventions.

Full references:
- GNU Coding Standards: https://www.gnu.org/prep/standards/
- Emacs Lisp Tips and Conventions: https://www.gnu.org/software/emacs/manual/html_node/elisp/Tips.html

### Naming Conventions

- All global symbols use the package prefix `embr-` (public) or `embr--` (private)
- Predicates: one-word names end in `p`, multi-word in `-p`
- Boolean variables: use `-flag` suffix or `is-foo`, not `-p` (unless bound to a predicate function)
- Function-storing variables: end in `-function`; hook variables: follow hook naming conventions
- File/directory variables: use `file`, `file-name`, or `directory`, never `path` (reserved for search paths)
- No `*var*` naming convention; that is not used in Emacs Lisp

### Coding Conventions

- Lexical binding required
- Use `require` for hard dependencies; `(eval-when-compile (require 'bar))` for compile-time-only macro dependencies
- Use `cl-lib`, never the deprecated `cl` library
- Never use `defadvice`, `eval-after-load`, or `with-eval-after-load`
- Loading a package must not change editing behavior; require explicit enable/invoke commands
- Use default indentation; never put closing parens on their own line
- Remove all trailing whitespace; use `?\s` for space character (not `? `)

### Documentation Strings

- Every public function and variable needs a docstring
- First line: complete sentence, imperative voice, capital letter, ends with period, max 74 chars
- Function docstrings: "Return X." not "Returns X." Active voice, present tense.
- Argument references: UPPERCASE (e.g., "Evaluate FORM and return its value.")
- Symbol references: lowercase with backtick-quote (e.g., `` `lambda' ``) -- except t and nil unquoted
- Predicates: start with "Return t if"
- Boolean variables: start with "Non-nil means"
- User options: use `defcustom`

### Comment Conventions

- `;` -- right-aligned inline comments on code lines
- `;;` -- indented to code level, describes following code or program state
- `;;;` -- left margin, section headings (Outline mode)

### Performance and Programming Tips

- Prefer iteration over recursion (function calls are slow in Elisp)
- Prefer lists over vectors unless random access on large tables is needed
- Use `memq`, `member`, `assq`, `assoc` over manual iteration
- Use `forward-line` not `next-line`/`previous-line`
- Don't call `beginning-of-buffer`, `end-of-buffer`, `replace-string`, `replace-regexp`, `insert-file`, `insert-buffer` in programs
- Use `message` for echo area output, not `princ`
- Use `error` or `signal` for error conditions (not `message`, `throw`, `sleep-for`, `beep`)
- Error messages: capital letter, no trailing period. Optionally prefix with `symbol-name:`
- Minibuffer prompts: questions end with `?`, defaults shown as `(default VALUE)`
- Progress messages: `"Operating..."` then `"Operating...done"` (no spaces around ellipsis)

### Compiler Warnings

- Use `(defvar foo)` to suppress free variable warnings
- Use `declare-function` for functions known to be defined elsewhere
- Use `with-no-warnings` as last resort for intentional non-standard usage

## Working with the Code

When modifying the JSON protocol (adding commands), both files must be updated:
1. Add the command handler in `embr.py`'s `handle(cmd, params)` function
2. Add the Emacs-side command and keybinding in `embr.el`
3. Add the dispatch menu entry in the appropriate `transient-define-prefix`

Keybindings are defined near the bottom of `embr.el` in `embr-mode-map`. Printable chars (32-126) are forwarded to the browser. Emacs-style motion keys (C-n/p/b/f) are translated to arrow key equivalents. Browser commands use the `C-c` prefix via transient dispatch.

When adding buffer-local state, follow the existing pattern:
1. Add `(defvar embr--foo ...)` with the global default
2. Add `(setq-local embr--foo ...)` in `embr-mode`
3. Never read buffer-local vars inside `with-temp-buffer` -- capture them in a `let` first
4. Timer callbacks must capture the owning buffer in a closure and use `with-current-buffer`
5. Process/socket filters must route via `(process-get proc 'embr-buffer)`

## Keeping Docs in Sync

- **README.md `use-package` blocks**: The example configs show only commonly-tuned settings (e.g. color scheme, search engine, display method) — not every `defcustom`. Keep them minimal and representative.
- **README.md Configuration table**: Only user-tunable `defcustom` variables belong here — settings a user would adjust to improve their experience (viewport size, color scheme, hover rate, etc.). Omit internal plumbing (venv paths, script paths, installer-tied defaults) and deprecated variables. Exposing either invites misconfiguration; experts will find them via `describe-variable` anyway. When adding, removing, renaming, or changing a default for a user-tunable variable, update this table.
- **README.md Keybindings tables**: After any keybinding change (add/remove/rebind), update the corresponding tables.

## Writing rules against slop and AI-isms

These rules bind every sentence written for this project: its docs and READMEs, site and UI copy, this file, commit messages and pull request bodies. The owner adopted them on 2026-12-16 from the house style of the owner's publishing work, where readers who spot one AI-ism stop trusting the rest. They apply to our own sentences only, never to what we quote, to code or to program output.

### The four tests

- **The deletion test:** Delete the sentence in your head. If every fact, step, command and needed transition survives, the sentence was ceremony. Cut it.
- **The room test:** Read it aloud to the people who use this project. Rewrite any sentence nobody would say to that room.
- **The deep tell:** The writing is smooth and empty. Every sentence is the safest one available, and the reader could have guessed it from the heading. The cure is the particular fact: the file, the flag, the command, the version, the date, the number that does not round off.
- **The absurdity test:** Ask what the opposite claim would be. If no serious project would claim the opposite ("untested", "badly designed", "insecure by design"), the claim is table stakes. Delete it.

### Cut first, never synonym-swap

When a phrase fails these rules, delete the whole sentence or lop off the clause. Nearly every time, that is the fix. Never trade the bad phrase for a thesaurus neighbour ("live and verified" for "fully operational", "seamless" for "frictionless"). That puts a new coat on the same disease. A sentence that adds no concrete fact about the project, its code or its users goes. Shorter beats padded. A reader can scroll to what they want, so do not summarize what sits a screen away. The owner's verdict on padded copy was "too much words", and "be more interesting, shorter and concise".

### Ceremonial AI-speak (twelve kinds)

Ceremonial language performs a virtue of good writing (fairness, rigor, depth, punch) instead of doing the work.
1. **Rating:** grading the thing before stating it ("a powerful feature", "an important note", "famous", "notable", "interesting", "significant").
2. **Performed credit:** "to its credit", "in fairness to the old design".
3. **Performed honesty:** "to be clear", "honestly", "to be candid", "we must admit".
4. **Reflex contrast:** "not X, but Y" where nobody claimed X, "Rather than X, we Y", "It is not merely X. It is Y.", or the same shape repeated nearby. State what the thing does first.
5. **Pointing:** "Note that", "Notice", "It is worth noting", "Keep in mind", "Importantly".
6. **Stingers:** a closing line that restates the paragraph or adds only cadence ("That is the whole point.", "No setup required."). A page's one closing tagline, where the project has one, is the only exception.
7. **Ventriloquism:** what an absent party (the author, an attacker, a reviewer, "most users") would think or do, with nothing behind it.
8. **Fake dialogue:** a question no real reader would ask, answered at once ("Why does this matter?", "What does this mean for you?").
9. **Stage directions:** "Let's look at", "Below we cover", "As we will see", "Next, we turn to".
10. **Metaphor on autopilot:** a figure extended after it stops adding meaning. Prose about the system uses the technical word.
11. **Authority garnish:** a quotation, standard or well-known name decorating a point already made.
12. **Doc-talk:** a sentence whose subject is the page, the section, the document or its plan ("This page explains", "The next section covers", "As described below"). Open a section with the fact, the case or the command. End it on the last fact, not a pointer. A cross-reference is a plain link on the words it is about.

### Machine fingerprints

1. **Signature words:** seamless, seamlessly, robust, comprehensive, meticulous, rigorous, pivotal, crucial, vital, indispensable, delve, tapestry, landscape, testament, underscore, showcase, leverage, utilize, facilitate, foster, bolster, paradigm, synergy, holistic, streamline, empower, supercharge, unlock, magic, revolutionize, game-changing, cutting-edge, battle-tested, production-grade, rock-solid, first-class, high-signal, out of the box, clean, modern, sleek, minimal (state the exact line or dependency count instead), premium, intricate, vibrant, multifaceted, nuanced, embark, garner, boasts, interplay, indelible, quietly, load-bearing, deeply rooted, realm of, resonate with, navigate the, valuable insights. One may be the exact word. A cluster is a fingerprint. Use the plain word.
2. **Empty intensifiers:** truly, genuinely, profoundly, remarkably, incredibly, notably, importantly, furthermore, moreover, additionally.
3. **"Serves as" for "is":** "serves as", "stands as", "acts as", "functions as", "marks a shift", "represents a turning point". Write "is", "was", "has" or "uses".
4. **Significance asserted, not shown:** "a key role", "a lasting impact", "sets the stage", "a broader movement", and the trailing clause that adds it (", ensuring...", ", enabling...", ", highlighting...", ", underscoring...", ", reflecting...", ", culminating in...", ", paving the way..."). Give the fact that shows it, or cut.
5. **Vague attribution:** "experts agree", "researchers note", "many users want". Name who, and where, or state the fact.
6. **Hedging disclaimers:** "should be read as ... rather than ...", "does not by itself", "details are limited". Say what is known, or leave it out. A qualification stays if it adds a distinction and goes if it only lowers the claim.
7. **Vague connection:** "associated with", "connected with", "integrates with", "works with", where the plain relation belongs (calls, reads, writes, stores, sends, runs).
8. **Elegant variation:** cycling names for one thing. Name the project the same way every time, never also "the tool", "the platform" and "our solution" in one page. A file, a command or a function is named by its exact name every time.
9. **The reflexive three:** three adjectives or three clauses as a habit of rhythm. Give two when there are two.
10. **"From X to Y" and "whether ... or":** breadth gestured at with nothing named between. Name the things.
11. **Formula openers and closers:** "In today's world", "At its core", "In summary", "In conclusion", "remains relevant", and the closing paragraph that restates and ends on uplift ("Together, these pieces form...").
12. **Stiff synonyms:** utilize, facilitate, commence, prior to, in order to, authored. Write use, help or let, begin, before, to, wrote.
13. **Uniform rhythm and symmetry:** every bullet the same length, every section the same size, every table cell a full sentence. Give the weight where the matter is. Use short lines for verdicts and turns, and longer sentences joined by commas or "and" for walking through an example. A run of short sentences all the way through reads as a drum.
14. **Project slop:**
    - **Feature stacking:** four or more products, flags, versions or figures crammed into one sentence with parenthetical asides. One claim per sentence. Version pins live in the lockfile, not in prose.
    - **Code font as decoration:** backticks mark only what a reader types or finds in code (commands, flags, paths, package names, identifiers, config keys). Never put numbers, ratios, percentages, years, slogans or plain product names in code font.
    - **Link and path stuffing:** a link sits on the words it is about, once per section. Never trail a claim with a parenthesis of links and paths.
    - **Defining the project by absence:** "zero dependencies, zero servers, zero config". Say what it runs on. "Zero" stays only for a measured fact a reader relies on, said once.
    - **Brand words as filler:** the project's slogan words repeated for cadence. A slogan appears once, where it belongs.
    - **Ceremonial headings:** "Founding doctrine", "Abstract (TL;DR)", "Manifesto", "Philosophy". A heading names what its section holds ("How installs work").
    - **Status narration:** "settled and implemented", "live and verified". A status appears once, where status is tracked, with the test or date that shows it.
15. **Boasting of table stakes:** never advertise competence every serious project already has ("fully tested", "carefully designed", "secure by design", "privacy-first", "production-ready", "well-documented", "blazing fast"). Announcing basic competence sounds like an amateur trying to prove legitimacy. Name what only this project has, or say nothing.
16. **Universal claims:** "every", "all", "always", "never" and "any" appear only with a count, a test or the code behind them.
17. **Say it once and stop:** no tail that restates what the sentence said (", so you stay in control", "in a fully automated way"). End the sentence on its fact.
18. **Name the actor:** write the program, the command, the user or the maintainer as the subject. Use "we" only for a decision the maintainers made, and never to praise the project.

**Never flagged:** a contrast that corrects something a real person or document actually claimed, a quotation that supplies the evidence, a short line that delivers a new claim, concrete plain writing with real objects in it, and a word used in its literal technical sense. Never flag anything only because it sounds like AI. Judge what the sentence does.

### Punctuation and sentence shape

- **No semicolon** in our sentences. Split the sentence or join it with a comma and "and".
- **No long dash,** em or en. Write ranges as "60 to 130".
- **Colons** only after a bold lead-in label, before a list, table or code block, and inside code, quotations, titles, times and references. Never mid-sentence to stage a punchline.
- **Straight quotes only,** never curly quotes.
- **Sentence case** in headings, "and" never "&", no trailing period on headings, labels, buttons or table headers.
- **No exclamation marks and no emoji** in prose, headings, badges, tables or UI labels. Use plain words (Yes, Caveat, No).
- **Plain, active sentences:** name the concrete actor and use a direct finite verb. Average 12 to 25 words. Split any sentence past 35 words. Keep paragraphs to 2 to 4 sentences.
- **No double negatives or murky abstractions:** write the plain positive ("runs on one machine"), never "no X is ever indispensable".
- **No ambiguous "it", "this" or "that".** Name the thing.
- **One sense per key term.** Introduce a technical term once, say it plainly, then use it without apology.
- **Quotations** keep their source's words and punctuation exactly, semicolons and dashes included.
- **The template check:** if a heading, summary or claim would still fit after swapping in another project's name, rewrite it with this project's own nouns and measured figures. Never invent a claim or a placeholder number.

### How writing is checked

For a new page or a rewrite, a fresh agent that did not draft the text audits it read-only and fixes nothing. Each finding gives its place, the exact quote, its kind, why it does no work (one line), the fix (cut it, or a rewrite using only facts already there) and a confidence (high, medium or low). The audit reads the first and last sentence of every section for doc-talk and stingers, and ends with the five most overused patterns. A separate pass applies the findings. The writer never grades its own work. When the owner bans a new phrase, add it to this section in the same change.
