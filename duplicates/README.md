# Duplicate songs

`songs.tsv` lists songs that Billboard wrote in more than one way, for example "Got To Give It Up (Pt. I)" and "Got To Give It Up (Pt. 1)". In the M14N database they are one song. The chart files keep the names as Billboard published them.

- One line for each duplicate, separated by tabs, encoded in UTF-8 and sorted by bytes.
- `title` and `artist` are the name that is kept, normally the most complete one. `duplicate_title` and `duplicate_artist` are the other name.
- Songs are listed by name, because the numbers in the database change when it is rebuilt.
- `source` names the reason. A whole group can be undone.
- `decision` is `approved` or `rejected`. To correct a mistake, change the decision. Do not delete the line.

## What counts as one song

- Different spelling, capital letters or punctuation
- Artists in a different order, or a guest added or missing while the song was on the charts
- A film, subtitle or "Part 1" added to the title
- Club mixes of the same recording, such as "SOS (J. Nevins/Chris Cox Mixes)"

These stay separate songs: live, slowed, sped-up and most new recordings, two songs on one single, such as "Juicy/Unbelievable", and all songs that were on the same chart in the same week.
