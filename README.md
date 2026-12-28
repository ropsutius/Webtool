# Weave Designer

A browser tool for designing multi-layer woven fabrics. You edit the weave as a grid of squares, and a 3D model of the fabric shows how the yarns run through each layer.

**[Try the live demo](https://webtool-orcin.vercel.app/)** (best on a computer with a mouse)

![A two-layer plain weave as a 3D model and as an editable grid](docs/screenshot.png)

## Background

E-textiles have conductive yarns woven into the fabric, and in a multi-layer weave those yarns can be hidden between the layers. Designers often plan these weaves on paper and redraw them in an image editor. That is slow, and mistakes are hard to spot in a flat pattern.

I built the first version for my bachelor's thesis, *A webtool for e-textiles design* (Aalto University, 2019), using a user-centered design process. Textile design students tried it in a workshop. Most of them found the 3D view useful and thought the tool would suit people new to woven structures. They also missed basic editing tools and a library of ready-made weaves.

In 2022–2023 I rebuilt the interface with Vue and reworked the weave logic.

## Features

- **Linked views:** edit in the grid or directly in the 3D model, and both update
- **One to four layers:** start from a blank canvas or a plain weave. The size is rounded up to fit the number of layers
- **Valid layers:** clicking steps a yarn through the layers, so it can't end up in an impossible position
- **Layer conversion:** view the same pattern with a different number of layers. The tool warns you if the pattern doesn't work that way
- **Export:** `.png` and `.tif` images with one pixel per square, or `.txt`
- **Import:** open a design exported as `.txt`

## Getting started

You need [Node.js](https://nodejs.org/).

```bash
git clone https://github.com/ropsutius/Webtool.git
cd Webtool
npm install
npm run dev
```

Open the address shown in the terminal.

To use **File → Save**, also start the local database in a second terminal:

```bash
npm run db
```

The latest saved design then opens when you load the page. Without the database, the tool starts with a two-layer plain weave.

To build the site for publishing, run `npm run build`. The result is in `dist/`.

## Controls

| Input | Grid | 3D model |
| --- | --- | --- |
| Left click | Move the yarn up one step, or back to the bottom | Same |
| Left drag | – | Pan |
| Right drag | Pan | Rotate |
| Scroll wheel | Zoom | Zoom |

Use the **View** menu to show the grid, the 3D model or both.

## How it works

Lengthwise yarns (warp, blue) pass over and under crosswise yarns (weft, green). Each column in the grid is a warp yarn and each row is a weft yarn. A dark square means that the warp goes over the weft.

In a fabric with *n* layers, the tool reads each column in groups of *n* squares. The number of dark squares in a group tells how high the warp yarn is at that point. The tool draws a smooth curve through those heights and turns it into a 3D tube. After an edit, only the tubes next to the change are rebuilt.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/components/` | Vue components for the menus and dialogs |
| `src/webtool/Matrix.js` | The weave: layers, yarn heights and editing rules |
| `src/webtool/threeDView.js`, `Geometry.js` | 3D model |
| `src/webtool/pixelView.js` | Grid |
| `src/webtool/interaction.js` | Mouse input and highlighting |
| `src/webtool/import.js`, `export.js` | Reading and writing files |

## Limitations

- There is no undo, redo, copy or paste yet.
- `.txt` files don't store the number of layers. After importing, choose it with **Edit → Layers**.
- Saving needs the local database, so it isn't available in the published version.

## Built with

[Vue](https://vuejs.org/), [Three.js](https://threejs.org/), [Vite](https://vitejs.dev/), [UPNG.js](https://github.com/photopea/UPNG.js) and [UTIF.js](https://github.com/photopea/UTIF.js)
