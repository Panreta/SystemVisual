# System Visual

Interactive stories for system design concepts. Change the numbers, send traffic and watch what happens.

**Live site: https://panreta.github.io/SystemVisual/**

## Visualizations

| Page | What it covers |
| --- | --- |
| [Rate Limiter Playground](https://panreta.github.io/SystemVisual/rate-limiter/) | Token bucket, leaking bucket, fixed window counter, sliding window log and sliding window counter, told through a guided story about a bakery's ordering app |
| [Consistent Hashing](https://panreta.github.io/SystemVisual/consistent-hash/) | The hash ring: add or remove a server and see exactly which keys move |
| [Key-Value Store](https://panreta.github.io/SystemVisual/key-value-store/) | A single-server store with memory and disk, then the CAP theorem told through one bank account on three servers |
| [Unexplored Questions](https://panreta.github.io/SystemVisual/questions/) | A map of distributed-systems problems still to cover, plus editable question boxes saved in your browser |

## Running locally

The site is plain static HTML with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

Then visit http://localhost:8000.

## Deployment

The site is published with GitHub Pages from the root of the `main` branch. Pushing to `main` updates the live site.
