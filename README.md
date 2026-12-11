# scan-bench: sixteen public-domain songs, each a scan and a checked transcription

A small test set for reading printed music by machine: sixteen songs for
voice and piano in Italian, German, French and English, printed between 1786
and 1927. Each has the pages of a library scan and an answer key, a
transcription checked against it. It is what the
[scan-to-score](https://github.com/fermata-music/fermata-skills) plugin is
measured on (`research/transcribe-bench.py` there, and its `QUALITY.md`).

Everything here is in the public domain or under CC0, so it can be copied,
changed and used for anything, training and evaluating models included.

## What is in a song's folder

- `scan.pdf`: the pages of the IMSLP file that hold the song, cut out of it
  unchanged (same images, no re-encoding). Where the song shares a page with
  its neighbour, the neighbour's systems are still there: the bench's manifest
  says where to blank or where the song's systems start and end.
- `key.mxl` (or `key.musicxml`): the answer key as MusicXML.
- `mozart-voi-che-sapete` only: `key.fmn`, the key's source in copyist's
  `.fmn` format, and `header.fmn`, the header a reading of it starts from.

Scoring options for a song (parts or translated verses left out of the key,
the print's clefs, bars where the key and the print differ) are not here:
they are in the bench's manifest, `research/transcribe-bench.json` in
fermata-skills.

## The songs

| Folder | Song | Edition scanned | IMSLP file | Scan from | Key |
| --- | --- | --- | --- | --- | --- |
| `mozart-voi-che-sapete` | Mozart, *Voi che sapete* (Le nozze di Figaro, K. 492, No. 11) | Breitkopf & Härtel, Leipzig, ca. 1900, vocal score (Klengel), plate 29136 | [#846696](https://imslp.org/wiki/Le_nozze_di_Figaro%2C_K.492_%28Mozart%2C_Wolfgang_Amadeus%29), PDF pages 111 to 114 | uploader's scan | ours (CC0) |
| `mayer-du-bist-wie-eine-blume` | Emilie Mayer, *Du bist wie eine Blume*, Op. 7 No. 1 | G. Barnewitz, Neustrelitz, 1848, first edition | [#133722](https://imslp.org/wiki/3_Lieder%2C_Op.7_%28Mayer%2C_Emilie%29), PDF pages 2 to 3 | Staatsbibliothek zu Berlin | OpenScore Lieder Corpus (CC0) |
| `gray-sleep-on` | Louisa Gray, *Sleep on, and dream of me* | C. H. Ditson & Co., New York, 19th century | [#676491](https://imslp.org/wiki/Sleep_on%2C_and_dream_of_me_%28Gray%2C_Louisa%29), PDF pages 3 to 5 | HathiTrust (University of Michigan) | OpenScore Lieder Corpus (CC0) |
| `paradis-auferstehungsmorgen` | Maria Theresia von Paradis, *Der Auferstehungsmorgen* (12 Lieder, No. 7) | J. G. I. Breitkopf, Leipzig, 1786 | [#256073](https://imslp.org/wiki/12_Lieder_auf_ihrer_Reise_in_Musik_gesetzt_%28Paradis%2C_Maria_Theresia_von%29), PDF pages 18 to 19 | SLUB Dresden | OpenScore Lieder Corpus (CC0) |
| `schumann-dein-angesicht` | Robert Schumann, *Dein Angesicht*, Op. 127 No. 2 | Breitkopf & Härtel, Leipzig, 1888 (Werke, Serie XIII, ed. Clara Schumann) | [#271937](https://imslp.org/wiki/5_Lieder_und_Ges%C3%A4nge%2C_Op.127_%28Schumann%2C_Robert%29), PDF pages 3 to 4 | uploader's scan | OpenScore Lieder Corpus (CC0) |
| `schubert-staendchen` | Schubert, *Ständchen* (Schwanengesang, D. 957 No. 4) | Breitkopf & Härtel, Leipzig, 1895 (Werke, Serie XX, ed. Mandyczewski) | [#60828](https://imslp.org/wiki/Schwanengesang%2C_D.957_%28Schubert%2C_Franz%29), PDF pages 15 to 17 | Bayerische Staatsbibliothek | OpenScore Lieder Corpus (CC0) |
| `wolf-unfall` | Hugo Wolf, *Unfall* (Eichendorff-Lieder, No. 15) | Edition Peters, Leipzig, 1915 | [#23172](https://imslp.org/wiki/Eichendorff-Lieder_%28Wolf%2C_Hugo%29), PDF pages 55 to 57 | uploader's scan | OpenScore Lieder Corpus (CC0) |
| `chausson-serenade-italienne` | Ernest Chausson, *Sérénade italienne*, Op. 2 No. 5 | J. Hamelle, Paris, ca. 1882 | [#16897](https://imslp.org/wiki/7_M%C3%A9lodies%2C_Op.2_%28Chausson%2C_Ernest%29), PDF pages 13 to 16 | Sibley Music Library, Eastman School of Music | OpenScore Lieder Corpus (CC0) |
| `chaminade-bleus` | Cécile Chaminade, *Bleus* | Enoch & Cie., Paris, 1898 | [#154301](https://imslp.org/wiki/Bleus_%28Chaminade%2C_C%C3%A9cile%29), PDF pages 1 to 4 | uploader's scan | OpenScore Lieder Corpus (CC0) |
| `faure-barcarolle` | Gabriel Fauré, *Barcarolle*, Op. 7 No. 3 | J. Hamelle, Paris, ca. 1878 to 1895 | [#24051](https://imslp.org/wiki/3_Songs%2C_Op.7_%28Faur%C3%A9%2C_Gabriel%29), PDF pages 1 to 3 | uploader's scan | OpenScore Lieder Corpus (CC0) |
| `burleigh-go-down-moses` | H. T. Burleigh, *Go Down, Moses* | G. Ricordi & Co., New York, 1917 | [#282760](https://imslp.org/wiki/Go_Down%2C_Moses_%28Burleigh%2C_Harry_Thacker%29), PDF pages 1 to 4 | Sibley Music Library, Eastman School of Music | OpenScore Lieder Corpus (CC0) |
| `white-swallows` | Maude Valérie White, *When the Swallows Homeward Fly* (3 Little Songs, No. 1) | Chappell & Co., London, 1897, first edition | [#629930](https://imslp.org/wiki/3_Little_Songs_%28White%2C_Maude_Val%C3%A9rie%29), PDF pages 3 to 5 | HathiTrust | OpenScore Lieder Corpus (CC0) |
| `brahms-liebesklage` | Brahms, *Liebesklage des Mädchens*, Op. 48 No. 3 | Breitkopf & Härtel, Leipzig, 1926 to 1927 (Sämtliche Werke, Band 24, ed. Mandyczewski) | [#81907](https://imslp.org/wiki/7_Lieder%2C_Op.48_%28Brahms%2C_Johannes%29), PDF pages 5 to 6 | uploader's scan | OpenScore Lieder Corpus (CC0) |
| `lang-wanderer` | Josephine Lang, *Der Wanderer an die Quellen*, Op. 13 No. 2 | Schott, Mainz, 1847, first edition | [#616476](https://imslp.org/wiki/6_Lieder%2C_Op.13_%28Lang%2C_Josephine%29), PDF pages 4 to 5 | Bayerische Staatsbibliothek | OpenScore Lieder Corpus (CC0) |
| `hensel-bitte` | Fanny Hensel, *Bitte*, Op. 7 No. 5 | Bote & Bock, Berlin, 1847, first edition | [#558449](https://imslp.org/wiki/6_Lieder%2C_Op.7_%28Hensel%2C_Fanny%29), PDF pages 12 | HathiTrust | OpenScore Lieder Corpus (CC0) |
| `kralik-maigloeckchen` | Mathilde Kralik, *Maiglöckchen* (Blumenlieder, No. 1) | Albert Gutmann, Vienna, 1912 | [#621212](https://imslp.org/wiki/Blumenlieder_%28Kralik%2C_Mathilde%29), PDF pages 2 to 3 | HathiTrust | OpenScore Lieder Corpus (CC0) |

## Rights

- **The music and words.** Every edition was published before 1931, so the
  printed pages are in the public domain in the United States, where this
  repository is published. Each file is tagged Public Domain on IMSLP
  (checked 2026-12-10), whose pages give the status elsewhere. Outside the
  United States, check your own country's term before you reuse a scan.
- **The scans.** A faithful scan of a public-domain page adds no copyright of
  its own in the United States. The table names the library or uploader each
  scan comes from; please keep that credit when you pass a scan on. If you
  hold rights in a file here and think it should not be, open an issue and it
  will be taken down.
- **The answer keys.** Fifteen are transcriptions of the
  [OpenScore Lieder Corpus](https://github.com/OpenScore/Lieder) (CC0).
  Fourteen are byte for byte the files of the
  [When in Rome](https://github.com/MarkGotham/When-in-Rome) repository at
  commit `1c61fe41b8c2910296d7d2bcbf6476c7c1f2fe35`
  (`Corpus/OpenScore-LiederCorpus/.../score.mxl`); *Sleep on, and dream of
  me* is the corpus's file from another revision, its rights statement
  "OpenScore (CC0)". *Voi che sapete*'s was written out for this set from
  its scan, bar by bar, and is CC0 too.
- **Everything else here** (this file, the layout) is CC0 1.0: see `LICENSE`.

## Known differences between a key and its print

The OpenScore keys were transcribed from these or closely related editions,
and a few bars differ from the scan (a modernised spelling, a translated
second verse, a cutaway staff the print sets small). The bench's manifest
lists each one and leaves it out of the score, with the reason.
