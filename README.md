# Salami Christmas

An advent calendar of Italian cured meats. Twenty-five doors, one salume behind each, December 1 through Christmas Day.

**Open a door: [salami-christmas.vercel.app](https://salami-christmas.vercel.app).** It's free, with no account and no refrigeration required.

![The Salami Christmas home page: "Twenty-five days. Twenty-five salumi."](docs/screenshot.jpg)

## What's behind the doors

Each door holds one salume, from prosciutto di Parma on day one to a grande tagliere on Christmas Day, drawn in full ceremonial detail. Every one comes with:

- the region it comes from
- its story
- what to drink with it

The joke is played straight; the facts are real. Doors you open stay open, saved in your browser. There is no backend.

## Run it locally

It's one static file. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

## Files

| Path | What |
|---|---|
| `index.html` | The whole calendar: markup, styles and script |
| `illustrations/` | The 25 portraits (`detail/`, `thumbs/`) and the social share image |
| `PRODUCT.md` | Audience, voice and constraints |
| `DESIGN.md` | Visual system |

The copy is year-specific ("Il Calendario 2026"). Update it each December before re-running.

## License

MIT. See [LICENSE](LICENSE). No meats were harmed in the making of this calendar. Several were eaten during it.
