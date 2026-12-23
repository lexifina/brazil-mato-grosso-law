# How this repository was made

Collected by Lexifina; the collection was closed on 2026-12-14.

- Source: Secretaria de Estado de Fazenda de Mato Grosso (base Legislação Tributária), read at https://app1.sefaz.mt.gov.br/Sistema/legislacao/legislacaotribut.nsf/Ato?OpenView.
- Layout: as README.md describes it; every text file starts with front matter giving its title, the date of the act (`date`) and its official address, followed by the text as the source prints it.
- Version held: working text of the finance secretariat's legislation database (the database says its documents are "meramente informativo"; only the Diário Oficial text has legal effect). Categories taken: Lei, Decreto-Lei, Decreto, then Portaria, Resolução SEFAZ, Instrução Normativa SEFAZ; the "-Revogado/-Revogada" categories, federal acts and CONFAZ acts are not taken. The database covers tax and related administrative legislation only, not the whole state law. status is a rule of the collection, not a statement of the site: in_force when the page names amending or repealing acts or shows struck wording (text carries the database's amendment notes), as_enacted otherwise. Signatures are images on the site and are absent..
- The checks made before reading, and the legal basis for reuse: SOURCES.md and LICENSE.

The history was rebuilt on 2026-12-23 from the single commit "as collected 2026-12-14": one commit per act in date order, dated by the day its own heading gives (`In-force`, `Enacted`, `In-force-basis`), with no date guessed; acts whose heading gives no readable day are in one last commit with no In-force date. The single commit is kept at `refs/backup/main-pre-rebuild-20261223`.
