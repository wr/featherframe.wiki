Featherframe never shows the wrong bird. If it isn't sure of a match, it shows the species' name instead.

## Audubon's plates

`server/scripts/folios/havell.yaml` matches modern species names to the numbers of Audubon's plates in *The Birds of America*. It includes every species Audubon painted. Each match was checked against the name printed on the plate, because Audubon's names are often different. For example, the Northern Cardinal is his "Cardinal Grosbeak."

Some plates show more than one species. Featherframe always shows these plates whole.

## Other books of plates

Each book of plates has its own file in `server/scripts/folios/`. Featherframe checks Audubon's book first. If a species isn't there, it checks the next book.

- John Gould's *The Birds of Europe* (`gould_europe.yaml`) adds European species Audubon never painted.

A plate is added only after the name printed on it has been checked.

## Species with no plate

Some species aren't in any book, like the European Starling, the House Sparrow, bats, and cicadas. They're marked `plate: none`. They get a plate with their name set in type and the date they were first recorded. With an OpenAI key, Featherframe can draw an [AI plate](AI-plates) instead.

## Download every plate

`make plates-all` downloads all 435 of Audubon's plates (about 2.9 GB). You can run it again safely, and it retries failed downloads.
