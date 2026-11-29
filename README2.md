# Journal Spread Browser

An interactive faceted browser for a collection of **300 decorated journal spreads** (bullet journals, Hobonichi, traveler's notebooks). Built as a final project for an Information Organization & Retrieval course.

Each spread is described by three facets: **Type**, **Purpose**, and **Design style**. 199 spreads were labeled by hand, and the remaining 101 were labeled by an image classifier. The browser lets you filter by any combination of facets, compare human-labeled and model-labeled items, and find the spreads the classifier was unsure about.

## Live demo

**[Open the browser](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/)**: the labels, hierarchy, and images load automatically.

## Running it locally

No install or server is needed. It runs entirely in your browser.

1. Download or clone this repository.
2. Open `index.html` in **Chrome** or **Edge**. Safari's folder picker can be unreliable.
3. Click **1. Labels** and choose `data/all_items_labeled.csv`.
4. Click **2. Images** and choose the `images/` folder.
5. *(Optional)* Click **3. Hierarchy** and choose `data/purpose_hierarchy.txt` to group Purpose values into categories.

## Features

| Feature | What it does |
|---|---|
| **Facet dropdowns** | Type, Purpose, and Design style each get a color-coded filter. Counts update to show how many spreads remain for each value. |
| **Match any / Match all** | Purpose is multi-label, so you can find spreads that are *any* of the selected purposes or *all* of them (for example, planning **and** memory-keeping). |
| **Labeled by** | Switch between all spreads, human-labeled only, or model-labeled only. |
| **Model is unsure** | Shows only the model-labeled spreads the classifier flagged for review. The uncertain label on each card gets a dashed amber outline. |
| **Detail view** | Click any spread to see it large with all of its labels, label sources, and review flags. Use the ← → arrow keys to move between spreads. |
| **Hierarchy (optional)** | Groups flat facet values under parent categories without editing the CSV. |

When hosted (for example on GitHub Pages), the page loads `data/all_items_labeled.csv`, `data/purpose_hierarchy.txt`, and every image in `images/` automatically. You can still use the file pickers to load a different CSV or image folder.

Filters combine with **OR within a facet** (in Match any mode) and **AND across facets**.

## Repository structure

```
├── index.html                    # The faceted browser (single self-contained file)
├── README.md
├── data/
│   ├── all_items_labeled.csv     # Labels for all 300 spreads
│   └── purpose_hierarchy.txt     # Optional grouping of Purpose values
└── images/                       # The 300 spread images
```

## Data format

### `all_items_labeled.csv`

One row per spread.

| Column | Meaning |
|---|---|
| `filename` | Image file name |
| `type` | Journal type: `bullet journal`, `hobonichi`, `traveler's` |
| `purpose` | One or more purposes, comma-separated (e.g. `planning, memory-keeping`) |
| `design_style` | `minimalism`, `midimalism`, or `maximalism` |
| `<facet>_source` | `human` or `model`: who assigned the label |
| `<facet>_needs_review` | `True` if the classifier was unsure about this label |

Any label column becomes a facet automatically. Columns ending in `_source` feed the **Labeled by** switch, and columns ending in `_needs_review` feed **Model is unsure**. Multiple values in one cell can be separated by commas, `|`, or `;`.

Images are matched by filename first, then by the number in the filename, so `row_240.png`, `240.png`, and `row 240` all match the same row.

### `purpose_hierarchy.txt`

One grouping per line, in the form `facet: Parent > value`:

```
purpose: Tracking > hobby-tracking
purpose: Reflective > memory-keeping
```

Selecting a parent (e.g. *Tracking*) matches every value nested under it.

## Facet definitions

- **Type**: the physical journal format the spread was made in.
- **Purpose**: what the spread is *for*. Many spreads serve several purposes, so this facet is multi-label.
  - `planning`, `travel-planning`: organizing upcoming time or tasks
  - `hobby-tracking`, `goal-tracking`, `financial-tracking`, `health-tracking`, `meal-tracking`: recording progress over time
  - `memory-keeping`: documenting past events, often with photos or ephemera
  - `reflection`, `affirmation`, `poetry`, `commonplace`: writing for thought and self-expression
  - `art`: the spread is mainly a creative or decorative piece
- **Design style**: how visually dense the spread is, from `minimalism` to `midimalism` to `maximalism`.

## Labeling method

- **Spreads 2–200** (199 items): labeled by hand.
- **Spreads 201–301** (101 items): labeled by an image classifier adapted from a course assignment. The classifier considered both the visual design and any text on the spread. Labels where its confidence was low are marked `needs_review = True`.

## Credits

The browser design is based on the faceted browser example provided in the course, extended with color-coded facets, multi-label matching, label-source filtering, and review flags.
