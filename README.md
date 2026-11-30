# static-assets

Shared static files for our web pages: a small CSS base, SVG icons and the
data files the pages load.

## Use

Load them through jsDelivr:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/WikiPanel/static-assets@main/css/base.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/WikiPanel/static-assets@main/css/utilities.css">
<img src="https://cdn.jsdelivr.net/gh/WikiPanel/static-assets@main/icons/check.svg" alt="" width="24" height="24">
```

## Layout

- `css/`: the base styles and a few utilities
- `icons/`: SVG icons, 24×24, drawn in `currentColor`
- `assets/data/`: data files the pages load

`index.html` shows the icons and styles.

## License

MIT
