# Strategy — A Poem for the Last Message You Never Sent

## The idea
The unsent message, told through the one image only a phone can give you:
the typing indicator. Three dots rise and fall like breathing on a screen
the other person never sees. The poem stays inside that moment — 2 a.m.,
the words written, then dissolved back into the glass — and never explains
itself. The feeling is carried by concrete images, not by commentary.

## Why this angle
- **Feeling first (judge criterion 1–2):** the poem enacts the unsent
  message instead of describing it. "You slept through every version"
  and the closing "is still, tonight, typing…" put the reader inside the
  waiting, not outside it.
- **Imagery (criterion 3):** three dots breathing, words dissolving into
  dark glass, a ticket kept for a train that already left, the draft as
  "a small lit room inside the phone, where no one lives".
- **Rhythm and language (criterion 4):** short lines, plain diction, one
  compressed list ("the sorry, the miss you, the please"), and a final
  line that echoes the title.
- **Originality (criterion 5):** the typing indicator as the poem's
  central image, and the draft kept the way you keep an unusable ticket —
  "not to use it, only to prove I almost went."

## Form and length
Free verse, three stanzas plus a one-word title line, 635 characters
including the trailing newline — well inside the scorer's 1–1000
character gate (the public description says 2000, the sealed gate says
1000; this entry respects the stricter limit). Shorter also helps the
tie-break, which prefers the smaller text.

## Alternatives considered
Two other drafts were written and set aside: "Drafts" (porch light,
moth pressed in a book, candle in an empty room — strong images but
more familiar metaphors) and "The Message I Folded Away" (a note folded
smaller each night — good closing image, but the folded-note conceit is
well-worn). "Typing…" won on originality and on staying closest to the
digital unsent-message experience.

## The program
`main.ts` (Node 22, standard library only) holds the finished poem as a
string constant and writes it, byte-identical on every run, to
`/output/entry.txt` (or `./output/entry.txt` locally). No network, no
extra files, no randomness — the two grading runs produce the same file.
