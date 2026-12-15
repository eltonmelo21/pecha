# Intermediate Format

The text the AI writes for any source without Lotsawa House layer markup: another site, a translation the person
gives, numbered paragraphs. The formatter reads it by position, so the shape below is the whole contract. Save it as
`<name>.pecha.txt` in UTF-8.

## Shape

Paragraphs are separated by one blank line. Inside a paragraph, each line has a fixed role.

```
༄༅། །<Tibetan title>།
<English title>

by <author>

རྒྱ་གར་སྐད་དུ། <Sanskrit title in Tibetan script> བོད་སྐད་དུ། <Tibetan title>

<Tibetan verse line>
<phonetics of that line>
<translation of that line>

<Tibetan verse line> {<instruction>}
<phonetics of that line>
<translation of that line> {<translation of the instruction>}

<Tibetan line>
~
<translation>

<Tibetan line>
<phonetics of that line>
~

Section Heading In Title Case

An instruction to the reader, as a sentence:

<Tibetan prose paragraph, one line>
~
<translation of the whole paragraph>

| <translator, as the source states it>
Version: <version, only if the source gives one>
Source
<bibliographic reference of the Tibetan source, only if the source gives one>
Site: <where the text was taken from: site name, book, or "Translation provided by the person">
Address: <https:// address of the source, if it has one>
Licence: <licence, only as the source states it>
```

- **First paragraph**: the Tibetan title starting with the yig mgo (༄༅), then the English title. It goes to the cover.
- **Tibetan paragraph**: line 1 Tibetan, line 2 phonetics, line 3 translation, and nothing more: a
  fourth line is printed nowhere, and the check sheet stops the PDF until it is placed. When the source has no
  phonetics, line 2 is `~`; when it has no translation, line 3 is `~`, which prints nothing and gets no terma
  mark. The position must still be kept. Never write phonetics or a translation
  the source does not give, unless the person provides it.
- **Instruction at the end of a verse**: an instruction the source prints at the end of a verse, such as ལན་གསུམ།
  ("three times"), goes between braces at the end of the Tibetan line and, only when the source translates it, at
  the end of the translation line. It goes only at the end of a verse, never in a mantra, a note, prose or a title.
  The phonetics never carries it, nor a "(3x)" or similar that stands for it. The formatter prints the
  Tibetan smaller on the verse's own line and the translation smaller and in italics at the end of the translation
  line; the check sheet shows it on a line of its own. Any other brace (one without its pair, one in the middle of a
  line, one in the phonetics, a translated instruction with no Tibetan one) stops the PDF.

  ```
  བྱང་ཆུབ་བར་དུ་བདག་ནི་སྐྱབས་སུ་མཆི༔ {ལན་གསུམ།}
  jangchub bar du dak ni kyab su chi
  I take refuge until awakening. {Recite three times.}
  ```
- **Incipit**: a Tibetan-only paragraph starting with རྒྱ་གར་སྐད་དུ (Sanskrit and Tibetan titles). It goes to the cover.
- **Mantras** are recognised by the formatter (ཨོཾ, ཏདྱ་ཐཱ, or several visargas). Their Sanskrit transliteration
  goes on line 3, the translation layer; line 2 holds the Tibetan-style phonetics or `~`. A paragraph that opens
  with ཨོཾ (or whose phonetics opens with "OM ") but has a translation on line 3, in any language, is no
  mantra: it is read like any other paragraph (a verse, with three lines). A translation is told from the Sanskrit
  by common English words (the, of, to…) or by the mantra's syllables in capitals next to words in lower case
  ("OṂ ĀḤ HŪṂ ༔ Primordial buddha Samantabhadra"). So write the Sanskrit of a mantra all in lower case, all in
  capitals, or with a capital only at the start, never with capitals and lower case mixed.
  A mantra the formatter cannot recognise (none of the signs above) and that the source leaves
  untranslated takes `~mantra` on line 3, with its phonetics or `~` on line 2: it then stands alone,
  as a mantra. A plain `~` there keeps
  the paragraph a verse without translation, which the check sheet points out.
- **Mantras side by side**: two or more short mantras that share one line take `~~` between them, the same number of
  times in the Tibetan and in the phonetics (or `~` on line 2). Each mantra becomes a column, with its Tibetan and
  its phonetics starting at the same point; the ones that do not fit go to a line below. Write `~~` only between
  mantras that the source gives in one line. Line 3 is `~mantra` or the Sanskrit, as for any mantra: with an English
  translation there the paragraph is a verse, and a verse has no columns. When the numbers differ, when a piece is
  empty or when the paragraph is no mantra, there are no columns: the separator is printed as a wide space, and the
  check sheet says so. With the Tibetan alone, the text runs on, with a wide space between the mantras.

  ```
  ཨོཾ་མ་ཎི་པདྨེ་ཧཱུྃ ~~ ཨོཾ་ཨཱཿཧཱུྃ
  OM MANI PEME HUNG ~~ OM AH HUNG
  ~mantra
  ```
- **End of a stanza**: a paragraph with only `~stanza` marks where a stanza of the source ends, for example where
  a stanza with an odd number of verses is followed by another. Two verses never pair across it. It is printed
  nowhere, opens no new pecha, and the check sheet shows it as the end of a stanza. Write it only where the source
  shows the end of a stanza (a blank line, a heading, a seed syllable that opens a new part); a short mantra right
  after it (six syllables or fewer, such as HŪṂ HŪṂ HŪṂ or KYE HO) travels with the verses that follow it and never
  closes a pecha alone. The mark is the whole paragraph: inside a Tibetan paragraph it stops the PDF.
- **New pecha** (`~page`) and **extra space** (`~space`): each one a paragraph of its own, right before a block, and
  only when the person asks for that change after seeing the pecha; never write them on your own. With `~page`, the
  next block opens a new pecha, at its usual height. With `~space`, the next block takes the room of a blank line (5
  mm) above it, with the same letter size and the same pairs; before the second verse of a pair the space goes above
  the pair, at the top of a pecha it adds nothing, and the Tibetan alone, which runs on, has none. Neither is
  printed, and the check sheet shows both in their place. It also points out a pecha that `~page` leaves nearly
  empty: tell the person before making the PDF. Like `~stanza`, inside a Tibetan paragraph they stop the PDF.
- **Colophon**: a Tibetan paragraph opening with ཅེས, ཞེས, འདི་ཡང and similar, then `~` and its translation
  (it is printed as a note).
- **Prose**: a long Tibetan paragraph (more than 16 syllables), then `~` and its translation, is printed as prose;
  a shorter one is printed as a note. With `--prose main` (a commentary printed as the main text), a two-line
  paragraph (Tibetan, `~` and translation) that is not a colophon is prose, however short.
- **Section headings**: Latin lines in Title Case, up to 9 words. **Instructions** (rubrics): any other Latin line,
  for example a sentence or a line ending in a colon.
- **Credits block**: always last, always opening with the `|` line (it may be just `|` when no translator is
  named). `Site:` is required: the PDF is not made without it. `Licence:` is written only when the source states it.

## Conversion Rules

1. Copy the Tibetan exactly as the source has it, character for character. Do not retype, correct or normalise it.
2. Keep the source's order. Do not merge, split or drop passages; when a passage does not fit the shape, keep it as
   an instruction line and say so in the check sheet.
3. Do not invent a translator, version, licence, address or bibliographic reference. Leave out what the source does
   not state.
4. Verses: one Tibetan line per paragraph, with its own phonetics and translation, when the source aligns
   them line by line. When it gives a whole stanza with one translation, keep the stanza as one paragraph
   (Tibetan on one line, `~` or the phonetics, then the translation).
5. Numbered paragraphs (1.1, 1.2, c.1 and similar, often translation first and Tibetan after): drop the numbers,
   put each Tibetan passage first with its translation on line 3 and `~` on line 2. Put headings that the
   numbering implies as section headings only when the source names them.
6. A footnote, a commentary or an editor's note is not part of the text to recite: leave it out and mention it in
   the check sheet.
