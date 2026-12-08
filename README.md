# Python Cheat Sheet: From C to OOP

A 2-page A4 cheat sheet for C coders writing their first Python classes.

It summarises a Python and OOP workshop I gave to peers at 42 Belgium.

## Contents

| File | Description |
|---|---|
| `python_oop_cheatsheet.pdf` | Ready to read or print |
| `python_oop_cheatsheet.tex` | LaTeX source |
| `Python Workshop - From C to OOP.odp` | The workshop slides |

## Topics covered

- **Intro:** what Python is, running code, `flake8` and `mypy`
- **Python basics:** variables and type hints, numbers and strings, mutable and immutable collections, truthiness, functions
- **Quirks and tricks:** habits that differ from C, handy one-liners
- **OOP:** what it is, why it's used, and the four pillars
- **Classes and encapsulation:** from a C struct to a class, "private" attributes, properties
- **Inheritance and polymorphism:** `super()`, overriding, polymorphism, duck typing with `Protocol`
- **Abstraction:** abstract base classes

C equivalents are included where useful.

## Building from source

Requires a LaTeX distribution (e.g. TeX Live) or Overleaf.

```bash
pdflatex python_oop_cheatsheet.tex
```

## AI Usage

AI was used to help with the layout and formatting for the cheatsheet and slides.

## License

[CC BY 4.0](LICENSE). Free to share and adapt, as long as credit is given.

The Python logo is a trademark of the Python Software Foundation and is not covered by this license.

Shane Petersen
