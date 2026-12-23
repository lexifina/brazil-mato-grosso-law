# Mato Grosso: law in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Mato Grosso, Brazil, which global-law lists at `brazil/mato-grosso/acts/` (code `BR-MT`).

The text is in Portuguese, exactly as the source prints it.

## What this repository holds

- 5,366 text files in 151 folders (44.2 MB); `corpus.json` records 5,366 acts.
- Kinds of act (front matter `kind`): decreto 2,248, portaria 2,125, lei 874, resolucao 89, instrucao-normativa 26, decreto-lei 4.
- Dates of the acts (front matter `date`): 1966-12-19 to 2026-12-07.
- Version held: working text of the finance secretariat's legislation database (the database says its documents are "meramente informativo"; only the Diário Oficial text has legal effect). Categories taken: Lei, Decreto-Lei, Decreto, then Portaria, Resolução SEFAZ, Instrução Normativa SEFAZ; the "-Revogado/-Revogada" categories, federal acts and CONFAZ acts are not taken. The database covers tax and related administrative legislation only, not the whole state law. status is a rule of the collection, not a statement of the site: in_force when the page names amending or repealing acts or shows struck wording (text carries the database's amendment notes), as_enacted otherwise. Signatures are images on the site and are absent.

## Source

- Publisher: Secretaria de Estado de Fazenda de Mato Grosso (base Legislação Tributária).
- Address read: https://app1.sefaz.mt.gov.br/Sistema/legislacao/legislacaotribut.nsf/Ato?OpenView
- Hosts the files link to (`official_url`): app1.sefaz.mt.gov.br (5,366).
- Checks made before reading and the legal basis: [SOURCES.md](SOURCES.md).

## Dates

- Each act is one commit, in date order, dated (noon, local time) by the date its own heading gives; the `In-force` and `Enacted` trailers hold that day (3 acts from before 1970 are committed on 1970-01-01, as git cannot store earlier dates, with `Date-clamped`).
- 2267 acts whose heading gives no readable day are in one commit with no In-force date (`Text-as-of: 2026-12-14`, the day the collection was closed).
- The text is the current one as the publisher gave it on 2026-12-14, not the text as enacted on that day.
- Rebuilt on 2026-12-23 from the single commit "as collected 2026-12-14"; the earlier history is kept at `refs/backup/main-pre-rebuild-20261223`.

## Files

- Top level: `LICENSE`, `acts/`, `corpus.json`.
- Example of a text file: `acts/decreto/1986/2129.md`.
- Each text file starts with front matter (between `---` lines) that gives at least the title, the date and the official address of the act; the text follows as the source prints it.
- `corpus.json` describes the collection (publisher, language, number of acts, version held).

## How it is checked

- 5,366 of 5,366 text files start with front matter; 3,064 carry all of `title`, `date`, `kind`, `official_url`, `level`, `jurisdiction`, `unit`, `language`, `status`.
- The number of text files (5,366) equals the number of acts in `corpus.json`.
- The checks are mechanical: counts and the presence of keys. The wording of each act was not compared with the source a second time.

## What "author" means

The author and committer of the commits are the identity of this collection, not a legislator and not the publisher. Who made each act is stated in the act itself.

## Licence and reuse

- Visibility decided for this repository: **public**.
- Basis: statute: Lei 9.610/1998 art. 8 IV.
- Reason: texts of laws, decrees and other official acts are not protected by copyright.
- The statement in full, with the words of the statute or of the publisher: [LICENSE](LICENSE).

## Limits

This is not an official publication. The binding text is the one published by Secretaria de Estado de Fazenda de Mato Grosso (base Legislação Tributária). Only the acts in this folder are included; notes on coverage are in `corpus.json`.
