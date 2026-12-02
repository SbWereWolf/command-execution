# Agent instructions

## Markdown formatting

Format project Markdown with `scripts/md-fmt.py --len 70 --eol LF
--lint-mode fix --files
<paths...>` using the project's Python runtime.
Keep the width explicit. Preserve code, preformatted HTML, links and
hard breaks; ordinary blockquote prose may wrap. Indivisible semantic
constructs may exceed the width. Do not rewrite immutable evidence or
test-owned byte fixtures as prose documentation.

## Communication

Write human-facing material in Russian. Write instructions intended
for other AI models in English, unless the task requires another
language. Preserve exact identifiers, protocol names, commands, units
and API fields. Lead with the decision or result. Separate supporting
facts, assumptions, trade-offs and unresolved issues. Use tables only
where comparison is clearer. Avoid decorative text, repeated
conclusions and unexplained abbreviations. Make each final deliverable
understandable without prior chat messages.
