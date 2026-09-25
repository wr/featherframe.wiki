Featherframe never shows the wrong bird. If it isn't sure of a match, it shows the species' name instead.

## Audubon's illustrations

Audubon's *The Birds of America* was printed as 435 numbered sheets, called plates. `server/scripts/folios/havell.yaml` matches modern species names to those numbers. It includes every species Audubon painted. Each match was checked against the name printed on the illustration, because Audubon's names are often different. For example, the Northern Cardinal is his "Cardinal Grosbeak."

Some illustrations show more than one species. Featherframe always shows these whole.

## Other books

Each book has its own file in `server/scripts/folios/`. Featherframe checks Audubon's book first. If a species isn't there, it checks the next book.

- John Gould's *The Birds of Europe* (`gould_europe.yaml`) adds European species Audubon never painted.

An illustration is added only after the name printed on it has been checked.

## Species with no illustration

Some species aren't in any book, like the European Starling, the House Sparrow, bats, and cicadas. They're marked `plate: none`. They get a name card: their name set in type, and the date they were first recorded. With an OpenAI key, Featherframe can generate an [AI illustration](AI-illustrations) instead.

## Download every illustration

`make plates-all` downloads all 435 of Audubon's illustrations (about 2.9 GB). You can run it again safely, and it retries failed downloads.
