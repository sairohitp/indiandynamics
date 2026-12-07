## Indian Dynamics Website

Website for Indian Dynamics, presenting adaptive intelligence systems for next-generation manufacturing.

- Website: https://indiandynamics.in/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Single-page company site
- Responsive layout
- Served on the custom domain indiandynamics.in

### Tech stack

HTML, CSS and JavaScript.

### Run locally

| Task | Command |
|---|---|
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `CNAME` | File |
| `LICENSE` | License |
| `css` | Folder |
| `index.html` | App entry page |
| `js` | Folder |

### Notes

This site is served on its custom domain (see `CNAME`), so its hosting is left unchanged.

### License

See [LICENSE](LICENSE).
