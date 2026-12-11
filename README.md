# openrunners benchmark data

The data behind [openrunners.io](https://openrunners.io): the list prices of hosted GitHub Actions runners at matched sizes (2, 4 and 8 vCPU Linux), and a benchmark of the same CI jobs run on each option, with failures, queue time, billed minutes and cost per job.

Every price links to the vendor page it was read from, with the date it was last checked. The files here are copied from [openrunners.io/data/](https://openrunners.io/data/benchmark.json) once a day, so they match the site.

| File | What it holds |
|---|---|
| `data/benchmark.json` | Every option: billing rule, source page, `checked` date, per-minute price per size, and measured medians (samples, failures, wall time, queue time, billed minutes, cost per job). |
| `data/benchmark.csv` | The same, one row per option and size. |
| `data/projects.json` | The open-source apps used for the price comparison. |
| `data/catalog.json` | Open-source tools for running your own runners. |
| `data/changelog.json` | Every measured run and every correction, dated. |

How options are ranked: [openrunners.io/benchmark/#ranking-rule](https://openrunners.io/benchmark/#ranking-rule).

A price that looks wrong? Open an issue with the vendor page that shows the right figure.

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it freely, and credit openrunners.io.

---

openrunners.io is run by Sengi.
