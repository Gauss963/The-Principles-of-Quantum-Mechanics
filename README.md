# The Principles of Quantum Mechanics

A LaTeX transcription of P. A. M. Dirac, *The Principles of Quantum Mechanics*, 4th edition (revised), re-set from the printed page of about 137 x 219 mm to A4. The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, series page, title page, table of contents; inputs the other files |
| `imprint.tex` | Imprint of the printed edition, on the back of the title page (scanned PDF p. 6) |
| `prefaces.tex` | Preface to the fourth edition, note to its revision, and the preface to the first edition (book pp. v-ix, scanned PDF pp. 7-11) |
| `chapter1.tex` | I. The Principle of Superposition, §§ 1-6 (book pp. 1-22, scanned PDF pp. 15-36) |
| `chapter2.tex` | II. Dynamical Variables and Observables, §§ 7-13 (book pp. 23-52, scanned PDF pp. 37-66) |
| `chapter3.tex` | III. Representations, §§ 14-20 (book pp. 53-83, scanned PDF pp. 67-97) |
| `chapter4.tex` | IV. The Quantum Conditions, §§ 21-26 (book pp. 84-107, scanned PDF pp. 98-121) |
| `chapter5.tex` | V. The Equations of Motion, §§ 27-33 (book pp. 108-135, scanned PDF pp. 122-149) |
| `chapter6.tex` | VI. Elementary Applications, §§ 34-41 (book pp. 136-166, scanned PDF pp. 150-180) |
| `chapter7.tex` | VII. Perturbation Theory, §§ 42-47 (book pp. 167-184, scanned PDF pp. 181-198) |
| `chapter8.tex` | VIII. Collision Problems, §§ 48-53 (book pp. 185-206, scanned PDF pp. 199-220) |
| `chapter9.tex` | IX. Systems Containing Several Similar Particles, §§ 54-58 (book pp. 207-224, scanned PDF pp. 221-238) |
| `chapter10.tex` | X. Theory of Radiation, §§ 59-65 (book pp. 225-252, scanned PDF pp. 239-266) |
| `chapter11.tex` | XI. Relativistic Theory of the Electron, §§ 66-73 (book pp. 253-275, scanned PDF pp. 267-289) |
| `chapter12.tex` | XII. Quantum Electrodynamics, §§ 74-82 (book pp. 276-312, scanned PDF pp. 290-326) |
| `index.tex` | Index (book pp. 313-314, scanned PDF pp. 327-328) |
| `backcover.tex` | Text of the back cover (scanned PDF p. 332) |
| `cover/` | A4 cover (`the-principles-of-quantum-mechanics-cover.pdf` is included as a full page) |

The book is complete, from the series page to the text of the back cover. It contains no figures.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan (printed page + 14).
- **Sections** run straight through the book: `\sect{7}{Linear operators}`; `\sr{17}` prints "§ 17" and links to it.
- **Equations** start again at (1) in every chapter. `\eqn{7}` gives the printed number; `\er{7}` refers to it, `\er[III]{40}` to an equation of Chapter III. The primed numbers of § 65 are written `\eqn{11'}`, `\er[X]{11'}`.
- **Printed page references** ("p. 35"): `\pr{35}` keeps the book's page number and links to where that page begins here. All numbers in the index are given this way.
- **Bras and kets:** `\bra{A}`, `\ket{B}`, `\braket{A}{B}`, `\me{A}{\alpha}{B}`; standard ket and bra `\stket`, `\stbra`; the conjugate bar `\cc{\alpha}`.
- **Footnotes** of the book carry daggers (`\fn`); transcription notes carry an asterisk (`\ednote`).

## Transcription notes

The printed readings are kept; these places carry an asterisked note in the text:

| Location | As printed | Note |
|---|---|---|
| Eq. (41), Chapter III (book p. 68) | no bar over the right-hand side | The sense requires the conjugate complex; the bar may be lost in the scan |
| Eq. (36), Chapter IV (book p. 93) | q′ without the suffix 1 in the last bra | q₁′ is meant |
| § 23 (book p. 95) | "the right-hand sides of (13) and (14)" | (14) and (15) are meant |
| § 52, Chapter VIII (book p. 203) | "when E differs from this value" | E′ is meant |
| Eq. (38), Chapter X (book p. 232) | superscript α in the first bra | The index a is meant |
| § 61, after eq. (39) (book p. 233) | hω_a | ħω_a is meant |
| Eq. (43), Chapter X (book p. 233) | no vertical stroke before ζ″ | The stroke is missing; compare (42) |
| Eq. (75), Chapter X (book p. 244) | α₀ in the last ket | α⁰ is meant |
| § 74, Chapter XII (book p. 278) | "like the the" | One "the" is superfluous |
| Eq. (34), Chapter XII (book p. 284) | B without the suffix r | B_r is meant |
| § 78, integral before "showing that the density" (book p. 294) | remains of a prime after p in the second exponent | Set without the prime, which seems to have been removed from the plate |
| Back cover | "bought out", "standard of work" | "brought out" and "standard work" are meant |

## Verification

- Page anchors run without a gap from book page 1 to 312, sections from 1 to 82, and every equation number is present once and in order. The last numbers in Chapters I to XII are 8, 51, 69, 80, 74, 89, 45, 59, 32, 85, 58, 122; § 65 has in addition the book's primed numbers (2′)-(35′). All references to equations and sections resolve. Each of the 183 index entries was checked against the text of the pages it names.
- The prose was compared word by word with the text layer of the scan, and the formulas by eye with enlarged page images. All 312 pages were then proofread a second time from beginning to end, each beside its scan; this led to three full stops and no change in words or formulas. In a blind test of that reading, 15 errors planted in copies of 24 pages were all found. Where the print is worn (a few bars of ħ, small primes, commas), the reading follows the sense.
- The book compiles to 253 A4 pages without errors, warnings, or overfull or underfull boxes.
# The-Principles-of-Quantum-Mechanics
