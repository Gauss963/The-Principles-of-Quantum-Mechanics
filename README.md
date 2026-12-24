# The Principles of Quantum Mechanics

A LaTeX transcription of P. A. M. Dirac, *The Principles of Quantum Mechanics*, 4th edition (revised), re-set from the printed page of about 137 x 219 mm to A4. The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, title page, table of contents; inputs each chapter |
| `chapter1.tex` | I. The Principle of Superposition, §§ 1-6 (book pp. 1-22, scanned PDF pp. 15-36) |
| `chapter2.tex` | II. Dynamical Variables and Observables, §§ 7-13 (book pp. 23-52, scanned PDF pp. 37-66) |
| `chapter3.tex` | III. Representations, §§ 14-20 (book pp. 53-83, scanned PDF pp. 67-97) |
| `chapter4.tex` | IV. The Quantum Conditions, §§ 21-26 (book pp. 84-107, scanned PDF pp. 98-121) |
| `chapter5.tex` | V. The Equations of Motion, §§ 27-33 (book pp. 108-135, scanned PDF pp. 122-149) |
| `cover/` | A4 cover (`the-principles-of-quantum-mechanics-cover.pdf` is included as a full page) |

Not transcribed yet: the prefaces, Chapters VI-XII and the index. The `\input` lines of the later chapters are commented out in `main.tex`. Chapters I-V contain no figures.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan (printed page + 14).
- **Sections** run straight through the book: `\sect{7}{Linear operators}`; `\sr{17}` prints "§ 17" and links to it once that section exists.
- **Equations** start again at (1) in every chapter. `\eqn{7}` gives the printed number; `\er{7}` refers to it, `\er[III]{40}` to an equation of Chapter III.
- **Printed page references** ("p. 35"): `\pr{35}` keeps the book's page number and links to where that page begins here.
- **Bras and kets:** `\bra{A}`, `\ket{B}`, `\braket{A}{B}`, `\me{A}{\alpha}{B}`; standard ket and bra `\stket`, `\stbra`; the conjugate bar `\cc{\alpha}`.
- **Footnotes** of the book carry daggers (`\fn`); transcription notes carry an asterisk (`\ednote`).

## Transcription notes

The printed readings are kept; these places carry an asterisked note in the text:

| Location | As printed | Note |
|---|---|---|
| Eq. (41), Chapter III (book p. 68) | no bar over the right-hand side | The sense requires the conjugate complex; the bar may be lost in the scan |
| Eq. (36), Chapter IV (book p. 93) | q′ without the suffix 1 in the last bra | q₁′ is meant |
| § 23 (book p. 95) | "the right-hand sides of (13) and (14)" | (14) and (15) are meant |

## Verification

- Page anchors run without a gap from book page 1 to 135, sections from 1 to 33, and every equation number is present once and in order: (1)-(8), (1)-(51), (1)-(69), (1)-(80), (1)-(74) in Chapters I to V. All references to equations and sections of these chapters resolve.
- The prose was compared word by word with the text layer of the scan, and the formulas by eye with enlarged page images. It has not been proofread a second time from beginning to end; small primes, bars and suffixes are where a misreading is most likely.
- The book compiles to 104 A4 pages without errors, warnings, or overfull or underfull boxes.
# The-Principles-of-Quantum-Mechanics
