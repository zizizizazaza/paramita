# Paramita Capital website

Static site for Paramita Capital, an AI for Science fund that simulates every deal before investing.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The home page: hero (10,000 simulated futures, drawn with WebGL), Thesis, Focus, How it works, the 13.5-year gap, Fees, Team, Insights, Contact |
| `discovery-not-chatbots.html` | Insight article |
| `the-access-gap.html` | Insight article |
| `discovery-is-the-product.html` | Thesis article |
| `three-stages.html` | Focus article |
| `img/` | Photos used on the pages |

Everything is plain HTML, CSS and JavaScript in each file. There is no build step and no dependencies apart from Google Fonts.

## Run locally

```bash
python3 -m http.server 4321
```

Then open http://localhost:4321.

## Notes

- Example deals, prices and allocations on the home page are illustrative and describe no current holding.
- Team photos are monogram placeholders until real headshots are provided.
- Photos in `img/` are placeholders from Unsplash (free to use under the Unsplash License):
  - `lab-band.jpg`: https://unsplash.com/photos/APO0TCVHBv0
  - `contact-bg.jpg`: https://unsplash.com/photos/JT3wYV0LHYI
  - `note-discovery.jpg`: https://unsplash.com/photos/_N7I1JyPYJw
  - `note-access.jpg`: https://unsplash.com/photos/b-vIBgWR_BA
  - `note-thesis.jpg`: https://unsplash.com/photos/13UugSL9q7A
  - `note-focus.jpg`: https://unsplash.com/photos/Kuot-Fccwvo
