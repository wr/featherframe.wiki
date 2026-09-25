## A note on AI

AI image generation is polarizing. I know. Here's why it's in Featherframe, and what it asks of you.

**It's off by default.** Featherframe never asks you to turn it on, and nothing is missing if you don't. Species Audubon painted get his illustration. Other species get a name card: their name set in type.

**It's there for the birds Audubon never painted.** Many species you'll hear aren't in his plates. For those, I'd rather show *something* than *nothing*.

**It's not slop.** A lot of work goes into getting each bird right and keeping it true to Audubon's style. The model is shown Audubon's own illustrations of similar birds, given a written description of the species, and asked for a composition in the way he laid out his plates. The prompt is long and deliberate. [How an AI illustration is made](#how-an-ai-illustration-is-made) has the details.

**If you use it, it's your key and your bill.** Featherframe keeps costs low: it generates an illustration once per species and keeps it until you regenerate it, and it generates a new collage only when the collage is due to be redrawn and the day's species have changed since the last one. The estimates below are as honest as I can make them, but prices change and your use is your own. You use your API key at your own risk.

## AI features

With an image API key, you can turn on two features in **Image generation**:

- **AI illustrations** for species Audubon never painted, generated in his style.
- **AI collages** that show the day's species together in one scene, instead of a grid.

## When you pay

- **AI illustration:** once per species. Featherframe keeps it forever. It generates a new one only when you click **Regenerate**.
- **AI collage:** only when the collage is redrawn (once per collage interval, and overnight in quiet hours) and the day's species have changed since the last one, or when you ask for a new one. Otherwise Featherframe reuses the day's collage. A species heard again doesn't change the list; a new species, or one dropping out of the collage's species limit, does.
- **Nothing** when the switches are off or there's no key. Turning a switch off keeps the illustrations you already have.
- **If generation fails** (wrong key, timeout, outage), Featherframe waits 15 minutes before it tries again. Meanwhile, the species gets its name card, and the collage keeps its current picture.

## Estimated cost

Prices change. These are estimates from the providers' prices when this was written.

**OpenAI, per image:**

| Quality | Cost |
|---|---|
| Low | $0.03 |
| Medium (default) | $0.04 |
| High | $0.07 |
| Extra high | $0.10 |
| Max | $0.20 |

Measured with `gpt-image-2.5-sunburst` and three of Audubon's illustrations as references. The references cost about $0.02 of every image, so Low saves little. In tests, Low blurred faces and small details. Medium to Max differed mostly in fine lines, which the grayscale screen mostly hides.

**AI collages, per month:**

How many collages you pay for depends on the collage interval and how often the day's species change. On a quiet day, it can be one. On a busy day with the default 6-hour interval, it can be up to about five: one at each redraw, plus the one overnight.

| Provider | One a day | Five a day |
|---|---|---|
| OpenAI | $1–2, by quality | $5–10 |
| Google Gemini | $0.30–1, by quality | $1.50–5 |
| Replicate | $2–5, by model | $10–25 |
| Your own server | Free | Free |

A longer collage interval means fewer collages.

**AI illustrations** cost much less, because you pay once per species. Most homes add a few new species a month, which costs less than $1.

## Providers

| Provider | Model | Notes |
|---|---|---|
| **OpenAI** (default) | `gpt-image-2.5-sunburst` | Chosen over `-flare`, which often generated two birds when asked for one. Only the 2.5 models support Extra high and Max. Older models use High instead. |
| **Google Gemini** | `gemini-2.5-flash-image` | |
| **Replicate** | `black-forest-labs/flux-kontext-pro` | One key works for many models. Can't write the species description (see step 1 below). |
| **Your own server** | AUTOMATIC1111 or ComfyUI | No key, no cost per image. |

To write the species description with a different provider, open **Advanced**. You can choose OpenAI, Gemini, Anthropic, or a local server like Ollama or LM Studio. Without one, Featherframe still generates illustrations, but without a description of the species.

## How an AI illustration is made

An image model knows what things look like, not what names mean. Ask one for a species it doesn't know and it paints something plausible and wrong. So Featherframe never leaves the image model to guess. Each illustration is made in five steps.

### 1. The AI ornithologist

Before anything is drawn, a text model plays a naturalist briefing an illustrator who has never seen the species and can't look it up. In at most 80 words, it says:

- What group the species belongs to, in everyday terms.
- Its body plan and true size.
- The features that tell it apart from similar species.
- How it carries itself.

It also lists four to six real plants tied to the species: food, host, nest site, or habitat. Each comes with its Latin name, a season, and how it looks at that one stage of its year: leaf shape, growth habit, and whether it carries bud, flower, or fruit. The list leans toward flowering shrubs, vines, brambles, and herbs where that's true, the way Audubon's plates do, instead of filling up with trees.

Last, it says whether the species is a bird. BirdNET also hears katydids, cicadas, and bats. Before the brief, they came back with feathers, because AI can be dumb.

The ornithologist is asked to state only established fact. Its brief is written once per species and kept.

### 2. Art direction

Each illustration draws its own art direction, like rolling dice with weighted sides:

- **Subject:** most often a plain portrait of the species. Sometimes it's feeding, at its nest with eggs or young, beside a juvenile, or in a dispute. Audubon painted all of these. Nests and juveniles are for birds only.
- **Figures:** one, two, or three. A second figure has to show something the first can't, like another side of the species or another motion.
- **Support:** a long diagonal branch, an S-curve, a single upright stem, or open air.
- **Plant:** one from the ornithologist's list. A nest or a juvenile gets a plant in its spring or summer stage, so nestlings don't sit in autumn leaves.
- **Mood:** how full the plant is, how still or dramatic the moment is, whether moss or lichen appears, and whether the figures notice each other.

The odds favor restraint: most illustrations are fresh, spare, and calm. The direction is drawn at random because a fixed instruction gets obeyed every single time. An early prompt asked for a few natural imperfections, and nearly every leaf came back tattered.

**Regenerate** rules out the last illustration's subject, figure count, fullness, support, and plant, so a new illustration looks new.

### 3. The style prompt

The rest of the prompt describes how Audubon's plates were made, not how they look at a glance. It was written from a study of 120 of the plates, then revised after rounds of blind tests against real plates. Each line removes something that gave a fake away. It asks for:

- **The process:** watercolor washes over engraved lines and aquatint grain, gently uneven, never airbrushed. Nothing is drawn finer than a brush and an engraving tool can hold. Eyes are small and matte, and never look straight at you.
- **Color:** drab bodies with one or two confident accents, muted sage greens, whites left as bare paper, and one small paintbox for the whole sheet.
- **Composition:** figures on one shared branch at staggered heights, with half to two-thirds of the sheet left bare. The species is always shown plainly, with the features that identify it. It's never hidden or camouflaged.
- **Setting:** one real plant drawn to a botanist's standard. Woodpeckers get dead wood, ground species a strip of ground, waders a low shore, and fliers open air. The whole sheet is one moment in one season.
- **Anatomy:** true feet, claws, and wing feathers for birds, and the same care for any other animal: its legs, segments, and wing veins.
- **No text** except small figure numbers.

### 4. Audubon's own plates as references

The image model also gets three of Audubon's illustrations, at reduced size. Similar species come first: a duck gets waterfowl, an owl gets owls, a hawk gets hawks. Otherwise, it gets airy sparrow plates. In testing, busy plates like the Cardinal pulled illustrations toward heavy foliage. The references are shuffled, so regenerating doesn't copy the same sheets.

### 5. Paper and caption

Featherframe matches the paper color to the screen. It doesn't crop the illustration.

The caption is set like Audubon's: the title in script, the Latin name, and a legend that names the figures and the plant, like "Male, 1. Female, 2." and "Chestnut Oak. Quercus prinus." Where Audubon's illustrations show their number, like "Plate CLIX", AI illustrations show ✦.

Featherframe saves each illustration's brief, art direction, plant, and references with it, and they're included in backups.

If the image can't be generated, the species gets its name card.

### AI collages

An AI collage follows Audubon's late composite plates, where several species share one sheet. The prompt lists the day's species, most-heard first, each with the first line of its brief. Every species gets its own place on one bare branch, drawn to true relative scale: a crow dwarfs a wren. The most-heard species gets the most prominent place, and each figure is numbered to match the key under the collage. With seven or more species, the branch divides to fill the whole sheet.

Its references are three of Audubon's own composite plates, such as five woodpecker species on one dead tree.

## Privacy

Your API key is stored only in Featherframe's database on your server. It's sent only to the provider you choose, and the Featherframe webapp shows it hidden.

When Featherframe generates an image, it sends only:

- The species' common and Latin names.
- The species description.
- Up to three of Audubon's illustrations, at reduced size.

It doesn't send your detections, location, or settings.

## Manage AI illustrations

**Generated illustrations** lists every AI illustration, with its model, date, and estimated cost. **This month** shows the images bought since the 1st and their total cost.

- **Regenerate:** generates a new illustration with a new composition. If it fails, the old one stays.
- **Remove:** deletes the illustration. If AI illustrations are on, the next detection generates a new one.
- **Download a backup:** saves every AI illustration as a zip file. AI illustrations are stored only on your server, so back them up before you move or reinstall it.
- **Restore from a backup:** restores AI illustrations. It never replaces an illustration with an older one.
