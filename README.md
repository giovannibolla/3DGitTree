# 3DGitTree

[Italiano](README.it.md)

See the history of any git repository as a 3D tree: the main branch is the trunk, the other branches grow out of it.
The interface is in Italian.

[![Preview](docs/preview.gif)](docs/demo.mp4)

*Click the preview to watch the full video.*

## Features

- **Add a repository from its link**, public or private: it uses the git credentials already on your computer.
- **Move freely**: rotate, zoom, pan, or slide along the trunk from the first commit to the last.
- **Click a commit** to read its full message.
- **Search commits** by words, author or date.
- **Light on disk**: it downloads the history only, not the files.

## Run it

```
python branch_viz.py
```

The page opens in the browser. Options: `--port 8765` and `--no-browser`.

You need Python 3.9+ and `git` in the PATH. There is nothing to install with pip. Internet is needed to load Three.js and to download the repositories.

## How it works

A local server, written with the Python standard library only, clones each repository into `./cache`, reads commits and branches with git and sends them to the page. The page draws the tree with [Three.js](https://threejs.org/). The list of repositories is saved in `repos.json`, which is not versioned.

To keep the view readable, it shows up to 250 commits on the trunk and 80 for each branch.

## Licence

MIT, see [LICENSE](LICENSE).
