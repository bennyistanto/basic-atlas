# Translation files

The Bahasa Indonesia edition of every chapter as plain text, for review. One file per chapter:

- `id/chNN.yml`: the translation. **Edit this one.**
- `en/chNN.yml`: the English it translates, generated, never edited. Entry `n` here is entry `n` there, so the two
  files can be opened side by side and read block by block.

Every chapter of this tutorial is a `.qmd` page without code cells. A block is the front matter (`n` = 0) or a section
that starts with a heading.

## Reviewing

1. Open `en/chNN.yml` and `id/chNN.yml` next to each other.
2. Change the Indonesian under `id:`. Keep the indentation of the block.
3. Keep `ledger Lnn` as it is (the site turns it into a link), and keep code in backticks, file, field and layer
   names, and QGIS menu and tool names in bold (**Processing Toolbox**, **Select by Expression**): QGIS 4.4 has no
   Indonesian interface (ledger L5), and the pictures are in English.
4. Keep the bold openings **Tujuan pembelajaran.**, **Lihat dulu sebelum lanjut.**, **Sebelum menjalankan** and
   **Satu langkah tambahan di Windows.**: the site turns them into boxes.
5. Keep the text inside `fig-alt="..."` true to the picture: a number QGIS prints there is quoted as the screen
   shows it; a number the alt text states itself (a scale, a size) uses the Indonesian format.
6. Rebuild the chapter, then look at the site:

```
python tools/i18n.py build NN
python tools/site.py render
```

Numbers in the text use a decimal comma and a thousands dot (49,7%; 1.129.730 jiwa; 1:110.000). Versions, code, and
numbers that QGIS prints in a field or panel and that alt text quotes, stay as they are (QGIS 4.4, `1.231`,
Preview: 0.0008). Agreed terms and conventions: [glossary.md](glossary.md).

## When the English changes

Each entry stores `en`, a short hash of the English block it translates. `python tools/i18n.py build NN` stops and names
the entries whose English has changed: compare them in `en/chNN.yml` (refreshed by `python tools/i18n.py en NN`),
translate again, and copy the new hash from `en/chNN.yml` into `id/chNN.yml`.

`python tools/i18n.py check` builds every chapter in memory and reports whether it matches the files in `id/`.
