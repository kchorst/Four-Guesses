# Four Guesses

[Play Four Guesses](https://labs.kchorst.com/) · [Portfolio card](https://kchorst.github.io/#four-guesses)

A knock at the door starts a short deduction game. Reveal clues, make four kinds of guesses, and compare what you inferred with what the clues supported. The game ends with a practical privacy step and a link to [Online ID Check](https://labs.kchorst.com/self-check/).

![Four Guesses preview](https://kchorst.github.io/media/four-guesses.jpg)

## Run locally

Run `python -m http.server 8000` here, then open [http://localhost:8000](http://localhost:8000/). The game loads its case bank from [puzzles.json](puzzles.json).

## Validate the case bank

```sh
python scripts/validate_puzzles.py puzzles.json
python -m unittest discover -s tests -v
```

The public demo is served by the [Labs repository](https://github.com/kchorst/labs). This standalone source uses the same case bank.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md)
