# Accessibility

shardline should be usable by anyone who can run a command in a terminal. That includes people using a screen reader, a braille display, a screen magnifier, high-contrast or custom terminal colors, or voice control. Contributing should be just as open to them.

shardline has no graphical interface. You use it through two command-line programs, `shardline` and `shardline-worker`, and you learn it through Markdown documentation on GitHub. This document covers those parts: what I try to get right, what contributors are asked to do, how to report a barrier, and what doesn't work well yet.

If something here stopped you from doing what you came to do, please [tell me](#reporting-accessibility-issues). You don't need to explain why it's a problem for you.

## Priorities

shardline hasn't been evaluated against any accessibility standard and makes no conformance claim. WCAG is written mainly for web content and doesn't map neatly onto a command-line tool, so I don't name a WCAG level as a target. If shardline gains a web interface, this section will name one.

What I work toward instead:

- **Output that reads well as plain text.** The commands print plain lines of text: no color, no emoji, no box-drawing characters, and no spinners or progress bars that redraw the line. Meaning never depends on color or on where something appears on screen.
- **Results and messages kept apart.** Results go to standard output, and messages and errors go to standard error. A failed command exits with a nonzero status. You can save or pipe the result without the messages mixed in, and a script or screen reader user can tell success from failure without reading the whole output.
- **Errors that say what to do.** An error should say what went wrong and what to try next, in words, not only as a code.
- **Prompts and answers as text.** Today you give a prompt as token ids and get token ids back, which is a real barrier (see [Known limitations](#known-limitations)). Text prompts are planned in [#18](https://github.com/visheshrwl/shardline/issues/18).
- **Documentation anyone can follow.** Commands are in code blocks you can copy, tables have header rows, and the docs use no images today. Any image or diagram that gets added needs a text description.

## Contributor expectations

These apply to any change that alters what someone sees, hears or types: command output, flags, error messages, help text and documentation.

- **Don't carry meaning in color, symbols or layout alone.** If you add color, also say the same thing in words. Only use color when the output goes to a terminal, and turn it off when the `NO_COLOR` environment variable is set.
- **No animations that redraw the line.** Spinners and progress bars that rewrite the current line are read out over and over by screen readers, or not at all. For progress, print an occasional plain line to standard error.
- **Keep output plain and predictable.** Results go to standard output, and everything else goes to standard error. A failure exits with a nonzero status. Keep the order of fields in a line stable, so someone who has learned it can rely on it.
- **Write errors for the person reading them.** CONTRIBUTING.md's style rule applies: say what's wrong and what to do. Don't pass a library's raw error through as the only explanation.
- **Docs:** give every image alt text, and describe what a diagram shows in the text around it. Use link text that makes sense on its own ("the architecture notes", not "here"). Give tables a header row.
- **Show the output in your PR.** If your change alters what a command prints, paste the before and after output into the PR as text, not as a screenshot. If you tried it with a screen reader or other assistive technology, say which one and on what system.

No automated accessibility checks run in CI today. Reviewers check these points by hand.

## Reporting accessibility issues

[Open an issue on GitHub](https://github.com/visheshrwl/shardline/issues/new/choose). You don't have to use the bug report form: choose **Open a blank issue** at the bottom of the page and describe the problem in your own words. If you'd rather discuss it first, or aren't sure it's a bug, start a thread in [Discussions](https://github.com/visheshrwl/shardline/discussions) instead.

These details help, but include only what you're comfortable sharing:

- what you were trying to do, for example add a model, start a worker or read the result of `shardline generate`
- the command you ran, and what happened compared with what you expected
- your operating system and terminal, for example macOS 27 with Terminal, or Ubuntu 24.04 with GNOME Terminal
- any assistive technology you use and its version, for example VoiceOver, Orca or a braille display
- the output as text, if you can copy it (screenshots and recordings are welcome but never required)

You never need to tell me about a disability or explain why something is a barrier for you. Accessibility problems are welcome in public issues. If you'd rather not report one in public, say so in Discussions and we'll find another way.

### Severity

I use severity to decide what to fix first. I assign it when I triage the issue. You don't need to pick one.

- **Blocking:** you can't complete the task at all, and there's no workaround. For example, a step whose outcome is only shown by color, or a failure that prints nothing you can act on.
- **Serious:** you can complete the task, but only with a lot of extra effort or someone else's help. For example, a long wait with no output, where you can't tell whether the command is still working.
- **Minor:** it works, but with friction. For example, help text that's hard to read with your terminal's color scheme.

Blocking problems come before new features.

### How we respond

shardline is pre-alpha and maintained by one person, so these commitments are deliberately modest:

- I'll reply to a new accessibility report within a week to confirm I've read it and understood the problem, or to ask a question.
- I'll tell you the severity I've given it, and whether there's a workaround you can use now.
- Fixes go to `main` and into the next release. I'll link the pull request in your issue and, if you're willing, ask you to try it before I close the issue.
- If something can't be fixed soon, I'll say so plainly and list it under [Known limitations](#known-limitations) with any workaround.

## Ownership and maintenance

The maintainer, [visheshrwl](https://github.com/visheshrwl), is responsible for accessibility. That means triaging reports, checking the points above in code review, and keeping this document accurate.

I review this document whenever a release is prepared, and whenever a change adds a new kind of interface, such as the planned `shardline serve` API. If maintenance passes to someone else, the pull request that hands it over updates this section to name them.

## Supported environments

shardline runs from a terminal on:

- macOS on Apple Silicon
- Linux on x86-64 (releases are built on Ubuntu 24.04)
- Python 3.11 or later for the `shardline` command

You only need a keyboard: there's nothing to click, and nothing depends on a pointer, timing or sound.

**Not yet tested:** I haven't tested shardline with any assistive technology, including VoiceOver, Orca, NVDA, braille displays, screen magnifiers and voice control. I haven't compared terminal emulators either. Plain-text output should work with all of them, but that hasn't been checked. If you use one of these, a report on how it goes is very welcome, whether or not anything breaks.

**Color in help text:** `shardline` adds no color of its own. On Python 3.14 and later, Python colors `--help` output when it goes straight to a terminal. Set `NO_COLOR=1` to turn that off.

## Known limitations

These are known problems, described by what they're like to use:

- **Prompts and answers are numbers, not text.** `shardline generate` takes the prompt as comma-separated token ids and prints the answer the same way. To use it, you need a separate tool to convert text to token ids and back. This is a barrier for everyone, and especially for people who use a screen reader or find long strings of numbers hard to follow. Text prompts are tracked in [#18](https://github.com/visheshrwl/shardline/issues/18).
- **Long silences during `generate`.** Nothing is printed while the workers load the model, which can take minutes, or while tokens are generated. All the output appears at the end. You can't tell a slow run from a stuck one until it finishes or fails. A worker that stops answering ends the run with an error after `--step-timeout` seconds per step (120 by default).
- **`discover` prints unlabeled columns.** It lines up values using spaces and has no column headings, so a screen reader reads each worker as a run of values without saying what each one is. The order is always the address, the worker id, the device kind, then the device name and its usable memory. `discover` also prints nothing during the seconds it listens (`--wait`, 3 by default). `stats` pads its device lines the same way, but labels the memory figures in words.
- **Some errors are passed through unchanged.** When a worker can't be reached, `shardline stats` prints gRPC's own message, for example `UNAVAILABLE: failed to connect to all addresses; ... Connection refused`. In plain words, that means nothing answered at that address and port. Check that the worker is running and that you used the address shown when it started.
- **The repository layout in the README is drawn as a text tree** inside a code block. A screen reader may read the spacing and folder paths awkwardly. The table under [Layout](CONTRIBUTING.md#layout) in CONTRIBUTING.md has the same information.

## Feedback and improvements

If something in this document is unclear, wrong or missing, or you have an idea for doing accessibility better, start a thread in [Discussions](https://github.com/visheshrwl/shardline/discussions) or open a pull request that changes this file. If something is stopping you from using shardline right now, please report it as described in [Reporting accessibility issues](#reporting-accessibility-issues) so it gets triaged.
