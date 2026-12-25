# Duplicate songs and artists

## Songs

`songs.tsv` lists songs that Billboard wrote in more than one way, for example "Got To Give It Up (Pt. I)" and "Got To Give It Up (Pt. 1)". In the M14N database they are one song. The chart files keep the names as Billboard published them.

- One line for each duplicate, separated by tabs, encoded in UTF-8 and sorted by bytes.
- `title` and `artist` are the name that is kept, normally the most complete one. `duplicate_title` and `duplicate_artist` are the other name.
- Songs are listed by name, because the numbers in the database change when it is rebuilt.
- `source` names the reason. A whole group can be undone.
- `decision` is `approved` or `rejected`. To correct a mistake, change the decision. Do not delete the line.

### What counts as one song

- Different spelling, capital letters or punctuation
- Artists in a different order, or a guest added or missing while the song was on the charts
- A film, subtitle or "Part 1" added to the title
- Club mixes of the same recording, such as "SOS (J. Nevins/Chris Cox Mixes)"

These stay separate songs: live, slowed, sped-up and most new recordings, two songs on one single, such as "Juicy/Unbelievable", and all songs that were on the same chart in the same week.

## Artists

`artists.tsv` lists artists that Billboard wrote in more than one way, for example "Bar-Kays" and "Barkays". In the M14N database they are one artist.

- One line for each duplicate, in the same format as `songs.tsv`. `artist` is the name that is kept, normally the one with the most songs. `duplicate` is the other name.
- `source` names the reason. `confirmed in 2022` are old decisions of the maintainer.
- `rejected` means that both names stay, because they are different artists or because it is not certain. Examples: LiSA and Lisa, Dream and D:REAM, Bon Jovi and Jon Bon Jovi.

### What counts as one artist

- Different capital letters, punctuation, accents or spaces, "&" instead of "And", or a missing "The", if the years and charts fit together
- Another name of the same artist or their band, if the maintainer confirmed it

## Order

Merge the songs first and the artists after that. `songs.tsv` uses the names as Billboard published them.
