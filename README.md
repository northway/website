# README

This is my personal website that I've created for myself. It's a collection of commands, templates, some helpful summary pages and how to articles.

## Zensical

### Serve

```bash
source .venv/bin/activate
zensical serve --dev-addr 127.0.0.1:8000
```

### Build

Test the same build as CI. It does not rebuild on save.

```bash
source .venv/bin/activate

zensical build --clean
python -m http.server 8000 --bind 127.0.0.1 --directory site
```

### Upgrade

```bash
source .venv/bin/activate
pip install --upgrade --force-reinstall zensical
```
