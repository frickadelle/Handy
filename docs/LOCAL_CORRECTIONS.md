# Local corrections

This contribution ports the Dictionary implementation from
[katapultlabs/Handy](https://github.com/katapultlabs/Handy), snapshot
`2f5df6053f27b164515b738a33dd42145fb812a2`. The original feature and its tests
were developed in that fork, including
[PR #3](https://github.com/katapultlabs/Handy/pull/3). This port retains the
project's MIT license. It is an adaptation of existing work, not a new
speech-recognition model or a new training algorithm.

## Behavior

Enable Experimental Features and Dictionary under Advanced. Dictionary adds
a settings page for manual rules and reviewing learned suggestions. Its
macOS-only Learn from edits toggle is off by default.

After a successful dictation paste, the macOS capture thread watches the
focused Accessibility element for up to three minutes. It aligns a bounded
read-back with the inserted text and derives candidate corrections. The
History correction editor sends edits through the same learner.

Pairs and limited context are kept in local SQLite storage. Inference applies
a cached matcher after Custom Words and before filler filtering. Only clear
corrections to vocabulary the user has already taught may activate
automatically, with a context guard and Undo. Other candidates need explicit
approval. Ignored pairs stay ignored on repeated observations.

No LLM or remote endpoint is used for learning or applying these rules. The
speech model's weights are unchanged. Optional existing LLM post-processing
continues to follow the user's provider settings.

English and German common-word grammar edits are excluded. Named corrections
such as Cloud → Claude, Co Dex → Codex, Munchen → München and Finn → FINN
remain eligible. Automatically approving arbitrary grammar edits would be
unsafe because an explicitly approved replacement applies to every match.

## Scope and verification

The port excludes the fork's release workflow, updater endpoint, paste-last
shortcut, tray navigation and unrelated transcription/language changes.
`DICTIONARY_DESIGN.md` is the source fork's reference design; some sections
describe planned extensions rather than current behavior.

Rust tests cover matching, extraction, capture alignment and timing, SQLite
lifecycles and correction notices. Playwright tests exercise the Dictionary
and overlay UI with mocked Tauri commands. These do not prove Accessibility
capture works in every application. Live dictation and in-place correction in
Codex, plus Windows and Linux builds, remain to be verified.
