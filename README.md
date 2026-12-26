# Foldscript

Part of the [Foldverse](https://github.com/aurora-mm/Foldverse) project.

In Foldverse, the main characters are connected telepathically and their thoughts bleed through to one another. **Foldscript** is a tool for writing those moments. It turns them into glitches in the text itself. A word arrives from another mind, slips away halfway through a thought or passes between two people without being said.

```
i know this room ·◦∘○⠂⠒⠣⠮𝕠̇𝕛𝕒𝕘𝕒again
```

Everything it produces is plain Unicode text. Copy it or export it as UTF-8 `.txt`.

## Transitions

| Transition | On the page |
| --- | --- |
| **dissolve & return** | the word breaks up into signal, then comes back |
| **bleedthrough** | the word breaks up and returns in the folded font |
| **emerge** | signal gathers into the word | 
| **dissolve** | the word breaks up into signal | 
| **centre** | the word stays in the folded font, with full trails on both sides | 
| **folded** | the selection in the folded font, with minimal trails | 
| **transfer** | the words cross between `○` nodes as Braille and are never written |

A few of them in use:

```
in it i catch a glimpse of 𝕢̈𝕖̣̈⠹⠉◦⟡˙˙ · ˚ ˙˙∘◦⠉⠹𝕖̣̈𝕢̈𝕒𝕖̈𝕒𝕖𝕒 woman.
i almost had her name𝕟𝕒𝕞𝕖𝕕𝕟𝕖𝕦⠏⠋⠃◦⁀∘⸱...⸱
and then, ···◦─˚∼⠂⠔⠦⠶𝕢𝕦𝕚𝕖𝕥𝕝𝕪⠶⠦⠴⠂∼˚─◦···, here
it was ·⠂𝕪𝕠𝕦𝕣 𝕧𝕠𝕚𝕔𝕖⠂· in it
she looked at me. ·○⁀·˙⠂⠒⠒⠂··∘⊸○·˙ i looked away.
```

## Using it

- Write or paste prose on the left. The first word comes through from signal, and the last one is lost to it.
- Select a word or phrase, then choose a transition.
- With nothing selected, **transfer** places a wordless signal at the cursor, like punctuation: `·○∼·⠂⠒⠒⠂·∼○·`.
- Choosing a transition for the first or last word turns off its automatic one. The switch in the list turns it back on.
- Each fold in the list can be regenerated, changed to another transition, given its own settings (**adjust**), or removed. Removing a fold leaves the prose as it was.
- The pronoun is always written **i** in the composition (also i'm, i'd, i've, i'll).
- Drafts save automatically to the browser's local storage. They are not uploaded anywhere.
- **Focus** opens a distraction-free reading view. **Breathe** replays the text as it comes through. This animation is visual only and does not change the text.

## License

MIT.

### Fonts

Prose is set in EB Garamond. The signal comes from two small bundled subsets:

- **Foldscript Letters**: STIX Two Math (SIL OFL 1.1). It holds the double-struck letters, their combining marks and the symbols for light, connection and shape, so each damaged letter renders in one font.
- **Foldscript Braille**: DejaVu Serif. It draws only the raised dots.

System math and symbol fonts are the fallbacks. `⸱` is not in either subset, so it relies on system fonts. Full license texts are in `licenses.txt`.
