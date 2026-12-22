# How this repository was made

A snapshot collected by Lexifina and committed once, as "as collected 2026-12-14" (dated noon UTC on 2026-12-14, the day the collection was closed, not a date of any act).

- Source: Secretaria de Estado de Fazenda de Mato Grosso (base Legislação Tributária), read at https://app1.sefaz.mt.gov.br/Sistema/legislacao/legislacaotribut.nsf/Ato?OpenView.
- Layout: as README.md describes it; every text file starts with front matter giving its title, the date of the act (`date`) and its official address, followed by the text as the source prints it.
- Version held: working text of the finance secretariat's legislation database (the database says its documents are "meramente informativo"; only the Diário Oficial text has legal effect). Categories taken: Lei, Decreto-Lei, Decreto, then Portaria, Resolução SEFAZ, Instrução Normativa SEFAZ; the "-Revogado/-Revogada" categories, federal acts and CONFAZ acts are not taken. The database covers tax and related administrative legislation only, not the whole state law. status is a rule of the collection, not a statement of the site: in_force when the page names amending or repealing acts or shows struck wording (text carries the database's amendment notes), as_enacted otherwise. Signatures are images on the site and are absent..
- The checks made before reading, and the legal basis for reuse: SOURCES.md and LICENSE.

The whole collection is one commit, so no commit carries an In-force date: until the history is rebuilt with one dated commit per act, an act is dated only by the `date` in its front matter.
