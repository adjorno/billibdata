# Links between artists

`decisions.tsv` contains the maintainer's decisions about which artists belong to a joint name, for example that "Quavo & Lil Baby" is linked to "Quavo" and to "Lil Baby". The links in the M14N database can be rebuilt from this file.

- One line for each link, separated by tabs, encoded in UTF-8 and sorted by bytes.
- Artists are listed by name, because the numbers in the database change when it is rebuilt.
- `source` names the group in which a link was approved. The groups were checked with samples only, so single links can be wrong. A whole group can be undone.
- `decision` is `approved` or `rejected`. A rejected link is kept, so that it is not suggested again.
- To correct a mistake, change the decision and its date. Do not delete the line.

The list is not complete. Names without a line, and names where an artist is missing, have not been decided yet.

## New artists

`new-artists.tsv` contains artists that have no songs of their own on a chart and appear only together with others, for example "Lil Jon" in "Usher Featuring Lil Jon & Ludacris". They need their own entry in the database before their links from `decisions.tsv` can be added.

- `wikidata` is the number of the artist at wikidata.org. It can be wrong if several artists share a name.
- To correct a mistake, change the decision here and for the artist's links in `decisions.tsv`.
