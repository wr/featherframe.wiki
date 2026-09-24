Featherframe works without AI. Species Audubon painted get his plate. Other species get a plate with their name set in type.

With an image API key, you can turn on two features in **Image generation**:

- **AI plates** for species Audubon never painted, drawn in his style.
- **AI collages** that show the day's species together in one scene, instead of a grid.

## When you pay

- **AI plate:** once per species. Featherframe keeps it forever. It draws a new one only when you click **Regenerate**.
- **AI collage:** at most once a day. Featherframe reuses it all day. It draws a new one only when the day's list of species changes. A species heard again doesn't change the list.
- **Nothing** when the switches are off or there's no key. Turning a switch off keeps the plates you already have.
- **If a drawing fails** (wrong key, timeout, outage), Featherframe waits 15 minutes before it tries again. Meanwhile, the species gets its name plate, and the collage keeps its current picture.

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

Measured with `gpt-image-2.5-sunburst` and three reference plates. The reference plates cost about $0.02 of every image, so Low saves little. In tests, Low blurred faces and small details. Medium to Max differed mostly in fine lines, which the grayscale screen mostly hides.

**AI collages, per month, at about one a day:**

| Provider | Cost |
|---|---|
| OpenAI | $1–2, by quality |
| Google Gemini | $0.30–1, by quality |
| Replicate | $2–5, by model |
| Your own server | Free |

A frame that shows the collage all day draws a new one each time a new species is heard, at most once per collage interval.

**AI plates** cost much less, because you pay once per species. Most homes add a few new species a month, which costs less than $1.

## Providers

| Provider | Model | Notes |
|---|---|---|
| **OpenAI** (default) | `gpt-image-2.5-sunburst` | Chosen over `-flare`, which often drew two birds when asked for one. Only the 2.5 models support Extra high and Max. Older models use High instead. |
| **Google Gemini** | `gemini-2.5-flash-image` | |
| **Replicate** | `black-forest-labs/flux-kontext-pro` | One key works for many models. Can't write the species description (see step 1 below). |
| **Your own server** | AUTOMATIC1111 or ComfyUI | No key, no cost per image. |

To write the species description with a different provider, open **Advanced**. You can choose OpenAI, Gemini, Anthropic, or a local server like Ollama or LM Studio. Without one, Featherframe still draws plates, but without a description of the species.

## How an AI plate is made

1. **Description.** A text model describes the species and lists plants it's found with. Featherframe saves this with the plate.
2. **Composition.** Each drawing chooses its own layout: how many birds, how busy, which plant. **Regenerate** avoids the last drawing's choices.
3. **Drawing.** The image model gets two or three of Audubon's plates as examples, chosen from similar birds. For example, a duck gets other waterfowl.
4. **Paper.** Featherframe matches the paper color to the screen. It doesn't crop the drawing.
5. **Caption.** The plate gets the same title, Latin name, and caption as Audubon's plates. Where Audubon's plates show a plate number, AI plates show ✦.

If any step fails, the species gets its name plate.

## Privacy

Your API key is stored only in Featherframe's database on your server. It's sent only to the provider you choose, and the page shows it hidden.

When Featherframe draws an image, it sends only:

- The species' common and Latin names.
- The species description.
- Up to three of Audubon's plates, at reduced size.

It doesn't send your detections, location, or settings.

## Manage AI plates

**Generated plates on file** lists every AI plate, with its model, date, and estimated cost. **This month** shows the images bought since the 1st and their total cost.

- **Regenerate:** draws a new plate with a new composition. If it fails, the old plate stays.
- **Remove:** deletes the plate. If AI plates are on, the next detection draws a new one.
- **Download a backup:** saves every AI plate as a zip file. AI plates are stored only on your server, so back them up before you move or reinstall it.
- **Restore from a backup:** restores AI plates. It never replaces a plate with an older one.
