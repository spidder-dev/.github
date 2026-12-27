<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/logo-dark.svg">
    <img alt="spidder" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/logo-light.svg" width="380">
  </picture>
</p>

<h2 align="center">Web UIs in Python. Updated surgically.</h2>

<p align="center">
  spidder is a Python frontend framework: build web UIs in pure Python.<br>
  It compiles your components into a small static site.<br>
  No JavaScript to write. No Python server to run.
</p>

<h3 align="center">Built in India by <a href="https://github.com/TheCodeHeist-Coder">Rajkumar</a>, founder of spidder</h3>

<p align="center">
  Software developer ·
  <a href="mailto:hello@spidder.in">hello@spidder.in</a> ·
  <a href="https://www.linkedin.com/in/raj-kumar-54225532a">LinkedIn</a> ·
  <a href="https://x.com/CodeHeistCoder">X</a>
</p>

<p align="center">
  <a href="https://spidder.in/?utm_source=github"><b>Website</b></a> ·
  <a href="https://spidder.in/docs/learn?utm_source=github"><b>Learn</b></a> ·
  <a href="https://spidder.in/docs?utm_source=github">Docs</a> ·
  <a href="https://spidder.in/examples?utm_source=github">Examples</a> ·
  <a href="https://spidder.in/components?utm_source=github">Components</a> ·
  <a href="https://discord.gg/Gth6aVUfzR">Discord</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/spidder/"><img alt="spidder on PyPI" src="https://img.shields.io/pypi/v/spidder?color=E40C1C&label=pypi"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=spidder.spidder"><img alt="VS Code extension" src="https://img.shields.io/badge/VS%20Code-extension-0B0B0D"></a>
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-0B0B0D">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-0B0B0D">
  <img alt="Pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-E40C1C">
</p>

<p align="center">
  <a href="https://youtu.be/Yg49TKp4JcU"><img alt="Watch the 4-minute introduction to spidder on YouTube" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/launch-video.jpg" width="640"></a>
  <br>
  <sub><a href="https://youtu.be/Yg49TKp4JcU">▶ Watch the 4-minute introduction</a></sub>
</p>

## Python in, a fast web page out

```python
from spidder import component, state, div, h1, button


@component
def Counter():
    count, set_count = state(0)

    return div(
        h1(f"Clicks: {count}"),
        button("Increment", on_click=lambda: set_count(count + 1)),
    )
```

spidder works out at build time which part of the page each value feeds, and you can ask it:

```
$ spidder explain counter.py
Counter (line 5)
  count  state, line 6
    → text in <h1>                             line 9

1 component · 1 live value · 1 wire
3 elements and 1 text node are built once and never written again.
```

When `count` changes, spidder writes that one text node. Nothing re-renders, there is no virtual DOM, and no Python runs in the browser. The whole counter page is 2.3 KB of gzipped JavaScript, runtime included.

<p align="center">
  <img alt="Animated diagram of how spidder works. At build time, the spidder command compiles app.py in four stages: parse, analyse (where every decision is made), the IR, and codegen to JavaScript; spidder explain reads the same IR, spidder dev serves the result with live reload, and spidder build writes one minified bundle with Tailwind CSS. In the browser, the component body runs once and wires each live value to the node that shows it, so a click updates the signal, re-runs its one effect, and writes exactly one text node." src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/how-it-works-animated.svg" width="900">
</p>

## Try it in a minute

```sh
pip install spidder
spidder new myapp && cd myapp
spidder dev        # http://127.0.0.1:8000, with live reload
spidder build      # dist/: ready for any static host
```

No Node.js, no `node_modules`, no config. Already have a backend?
`spidder dev --api http://127.0.0.1:5000` forwards `/api/...` to your FastAPI, Django or Flask server.

## Why spidder

- **Static output.** `spidder build` makes a folder you can put on GitHub Pages, Netlify or Cloudflare Pages. A new project's whole app is 4.5 KB of gzipped JavaScript.
- **Errors that point at your Python.** Python that spidder doesn't support is refused at build time, with the file, line and column. Where Python and JavaScript disagree, spidder follows Python, checked against CPython itself.
- **Tests in Python.** `spidder test` clicks, types and checks your components in a real browser on your machine.
- **Your editor knows spidder.** The VS Code extension (also on Open VSX for Cursor) underlines errors as you save, previews your app beside the code and runs your tests with a click.
- **Components included.** `spidder.ui` has buttons, forms, tabs, dialogs, menus, tables and more, built for keyboards and screen readers.

## How it compares

| | spidder | Streamlit, NiceGUI, Reflex |
|---|---|---|
| What runs the UI | Compiled JavaScript in the browser | A Python server connected to the page |
| Hosting | Any static host | A server that stays running |
| Python in the UI | A checked subset of Python | Full Python |

Pick spidder for a fast front end that is cheap to host. Pick the others when your UI code must run full Python directly: with spidder, `pandas` and models run on your server and the UI calls them.

## Repositories

| Repository | What it is |
|---|---|
| **[spidder](https://github.com/spidder-dev/spidder)** | The compiler and the `spidder` command, written in Rust and installed with `pip`. |
| **[components](https://github.com/spidder-dev/components)** | `spidder-ui`, the component library. One Python file per component. **The best place to start contributing.** |
| **[vscode](https://github.com/spidder-dev/vscode)** | The editor extension for VS Code, Cursor and VSCodium. |
| **[spidder-info](https://github.com/spidder-dev/spidder-info)** | The website: docs, the Learn tutorial, components and examples. |

## Status

spidder is **pre-alpha** (v0.12) and not ready for production yet. Today it handles components, state, lists, forms, pages, data fetching, file uploads and tests. See the [changelog](https://github.com/spidder-dev/spidder/blob/main/CHANGELOG.md) for each release and the [roadmap](https://spidder.in/?utm_source=github#roadmap) for what's next.

## Get involved

- ⭐ **Star [spidder](https://github.com/spidder-dev/spidder)** to follow along.
- 💬 **Ask anything on [Discord](https://discord.gg/Gth6aVUfzR).** Questions and rough edges help most at this stage.
- 🛠️ **Pick a [good first issue](https://github.com/spidder-dev/components/labels/good%20first%20issue)**, ask to be assigned, and send a pull request. The [contributing guide](https://github.com/spidder-dev/components/blob/main/CONTRIBUTING.md) explains the rest, and everyone follows the [Code of Conduct](https://github.com/spidder-dev/.github/blob/main/CODE_OF_CONDUCT.md).

## Who's building this

Hi, I'm **Rajkumar**. I started spidder because Python developers can build an API or a model in an afternoon, then have to learn a whole JavaScript stack just to put a page in front of it.
Using spidder at work, want to collaborate, or just want to say hi? Email
[hello@spidder.in](mailto:hello@spidder.in) or message me on [LinkedIn](https://www.linkedin.com/in/raj-kumar-54225532a).

<br>

<p align="center">
  <a href="https://discord.gg/Gth6aVUfzR"><img alt="spidder on Discord" title="spidder on Discord" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/discord.svg" width="24" height="24"></a> &nbsp;&nbsp;
  <a href="https://x.com/spidderdev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/x-dark.svg"><img alt="spidder on X" title="spidder on X" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/x.svg" width="24" height="24"></picture></a> &nbsp;&nbsp;
  <a href="https://www.youtube.com/@spidderdev"><img alt="spidder on YouTube" title="spidder on YouTube" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/youtube.svg" width="24" height="24"></a> &nbsp;&nbsp;
  <a href="https://www.instagram.com/spidderdev"><img alt="spidder on Instagram" title="spidder on Instagram" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/instagram.svg" width="24" height="24"></a> &nbsp;&nbsp;
  <a href="https://www.linkedin.com/company/spidderdev"><img alt="spidder on LinkedIn" title="spidder on LinkedIn" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/linkedin.svg" width="24" height="24"></a> &nbsp;&nbsp;
  <a href="https://www.reddit.com/r/spidder"><img alt="r/spidder on Reddit" title="r/spidder on Reddit" src="https://raw.githubusercontent.com/spidder-dev/.github/main/profile/assets/social/reddit.svg" width="24" height="24"></a>
</p>

<p align="center"><sub>Made with care in India 🕷️</sub></p>
