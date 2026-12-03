# Bingo Card Generator

Turns a list of words into bingo tiles, then builds a 5x5 bingo card with a free space in the centre. Each run shuffles the tiles, so every card is different.

## Requirements

- Python 3
- Pillow (`pip install pillow`)
- `Lato-Bold.ttf` in the project folder for the card title (not included)

## Usage

1. Put one word per line in `words.txt`. You need at least 24 words, because the card has 24 squares plus a free space.
2. Run `python images.py` to generate one tile image per word in `images/`. Running it again deletes the existing tiles first.
3. Run `python bingo.py` to create `bingo_card.png`.

## Known issues

- Written for Pillow versions before 10. `textsize`, `getsize`, and `Image.ANTIALIAS` were removed in newer versions, so the scripts will fail on current Pillow.
- The tile cache check in `images.py` uses a Windows path (`images\*.png`), so cache clearing does not work on macOS or Linux.
- The free space is always placed at position 12, the centre of the 5x5 grid.
- The title font path is hardcoded and the font file is not included.
