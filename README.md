# Maltese word-form frequencies

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25338652.svg)](https://doi.org/10.5281/zenodo.25338652)

Frequency lists of Maltese word forms, counted from the Maltese web corpus
**MaCoCu-mt 2.0**. Free to use, including commercially, under
**CC BY 4.0**.

There was no open frequency list of Maltese word forms in the usual
"form count" format: FrequencyWords has no Maltese, and Korpus Malti is
licensed for non-commercial use only. These lists fill that gap. They were
made for the readability review of [OGAMIUS Legible](https://github.com/OGAMIUS),
a browser extension for easy-to-read text, and are published for anyone
building tools for Maltese.

## Files

| File | What it holds |
|---|---|
| `data/mt_50k.txt` | the 50,000 most frequent forms, `form count` per line, most frequent first. Same format as FrequencyWords `*_50k.txt` |
| `data/mt_full.txt` | every form seen 3 times or more (423,869 forms) |
| `data/suggested_exclusions.txt` | 76 forms among the top 5000 that most applications will want to drop: names of people and places, English words that have not entered written Maltese, one misspelling. Loanwords that Maltese does use (`internet`, `hotel`, `fitness`) are kept. **Not** removed from the lists above |
| `tools/macocu-mt-count.html` | the page that made the lists. Open it in Chrome or Edge, choose the corpus zip, and it recounts everything in your browser |
| `REPORT.txt` | the report of the run that made this release |

Checksums (MD5): `mt_50k.txt` a6b82abd93ea0176f6d53ffdef0afeed, `mt_full.txt` 1ed2473ed65e2c728b931d17f3b792da.

## Source

Bañón, M., Chichirau, M., Esplà-Gomis, M., Forcada, M. L., Galiano-Jiménez, A.,
García-Romero, C., Kuzman, T., Ljubešić, N., van Noord, R., Pla Sempere, L.,
Ramírez-Sánchez, G., Rupnik, P., Suchomel, V., Toral, A. and
Zaragoza-Bernabeu, J. (2023). *Maltese web corpus MaCoCu-mt 2.0*. Slovenian
language resource repository CLARIN.SI, http://hdl.handle.net/11356/1803.
Licence: CC0 1.0. The corpus was crawled in 2021, starting from the `.mt`
top-level domain and following links to other domains: 537,336 texts,
347.9 million words (counted by its authors' tokenizer).

## How the lists were made

- **Whole corpus**, read straight from `MaCoCu-mt-2.0.xml.zip`.
- **Maltese paragraphs only**: those the corpus marks `lang="mt"`.
  Paragraphs marked as another language (268,417) are left out.
- **Low-quality paragraphs left out**: 2,669,763, those whose `quality`
  label is `bad`, `short`, `boilerplate`, `low` or `junk`. The corpus gives
  these paragraphs no language label.
- **Paragraphs flagged `sensitive`** (personal data detected by the corpus
  pipeline) **left out**: 16,473.
- **Identical paragraphs counted once**: 2,031 repeats dropped (the corpus
  is already deduplicated).
- **Word forms**: runs of letters, lower-cased. A hyphen or an apostrophe
  ends a form, so `il-bniedem` gives `il` and `bniedem`, and `ta'` gives
  `ta`. Some sites write the apostrophe as U+02BC (`taʼ`), which Unicode
  counts as a letter; it is read as an apostrophe here. Forms with digits
  are not counted.
- Result: 7,659,049 paragraphs, 391,098,286 running words, 1,187,576
  distinct forms, of which 423,869 occur 3 times or more. The running-word
  count is higher than the corpus's own figure because hyphens and
  apostrophes split forms here.

The full run report is in `REPORT.txt`.

## Known limits

- Web text of 2021: more news, commerce, religion and recipes than
  everyday conversation.
- The corpus's own language labels are not perfect. Some short Maltese
  paragraphs are labelled as other languages and are missing here; some
  English words remain (`the` and `of` rank near 1000; in Maltese,
  `it`, `is` and `in` are also forms of the article).
- Some sites in the corpus are machine translations: forms such as
  `rubles`, `petersburg` and `feng` reach the top 5000.
- The corpus holds much EU legislation (`regolament`, `direttiva`,
  `dispożizzjonijiet`), so administrative words rank higher than in
  everyday use.
- The rare end of `mt_full.txt` holds some debris: Chinese characters and
  lone Unicode marks such as the variation selector U+FE0E.
- No lemmatisation: `għandu`, `għandha` and `għandhom` are separate forms.

## Licence

The lists in `data/` are © OGAMIUS, licensed under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may use, share and adapt them for any purpose, including commercial
use, if you give appropriate credit. The source corpus is in the public
domain (CC0 1.0); no permission from its authors is needed, but please
cite it as well.

The counting page in `tools/` is under the same licence.

## How to cite

See `CITATION.cff`, or the "Cite this repository" button on GitHub.
Each release is archived on Zenodo with a DOI.

> OGAMIUS (2026). *Maltese word-form frequencies from MaCoCu-mt 2.0*
> (version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25338652
