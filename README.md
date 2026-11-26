# Protein & Enzyme Sim

An interactive simulation of proteins and enzymes — built for **IB Biology SL, B1.2 Proteins and
C1.1 Enzymes** (first assessment 2025), and just as useful for **Cambridge IGCSE 0610 topics 4
and 5** (biological molecules, enzymes). Single self-contained HTML file; no installation, no
dependencies.

![The Protein & Enzyme Sim's enzyme lab: amylase breaking starch into maltose under the microscope, with the temperature and pH controls and a graph of the molecules over time](docs/img/screen.jpg)

**Live:** https://nlcsbiology.com/protein-enzyme-sim/ — or open `index.html`.

**Where it sits:** a *sim* on the Foundations shelf of the
[Biology Hub](https://nlcsbiology.com/biology-hub/), the front door to every Biology app on
nlcsbiology.com. A sim is a sandbox — nothing happens unless you act, and nothing is marked — which is
what separates it from a *lab*. The repository was renamed from `protein-enzyme-lab` on
6 September 2026 for that reason; the old address no longer works.

## Mode 1 · Bond builder (B1.1.5–7 · B1.1.9 · B1.2.1–2)

Six guided builds, all using the same pick-the-leaving-atoms chemistry (–OH + –H → water):
**Polypeptide** (peptide bonds, gene-ordered) · **Maltose** (α-1,4) · **Starch + branch** (α-1,4 then α-1,6) · **Cellulose** (β-1,4 — the incoming glucose must be flipped first) · **Triglyceride** (3 ester bonds) · **Phospholipid** (2 fatty acids + phosphate).

### The polypeptide build

- A partly finished maltase chain; the **gene dictates the order** of the last four amino acids (Ser–Cys–Asp–Lys). Wrong amino acid → rejected, with the reason.
- **Drag** the amino acid to the chain's carboxyl end, then — in a large close-up — **click the two atoms that leave as water**: the chain's carboxyl –OH and the newcomer's amine –H. Wrong atoms (the double-bonded O, the R-group, the wrong end) are refused with an explanation.
- Watch the condensation slowly: water forms and leaves, the C–N **peptide bond** draws in, the word equation and the H₂O counter update.
- Fold the finished chain: 3 hydrogen bonds, 1 ionic bond (Asp⁻·Lys⁺), 1 disulfide (Cys–Cys), and a hydrophobic core tucked **inside** the fold. Then send *your* maltase into the lab. The bonds that hold the fold are **HL (B1.2.9)**, and the sim labels them so wherever they are named; SL needs only that heat and pH change the shape (B1.2.5).

## Mode 2 · Enzyme lab (C1.1 · B1.2.5 · B1.1.5–7)

- **Molecule inspector**: click ANY molecule or enzyme for a large view with a **Simple ⇄ Chemical 2-D** toggle — Haworth rings with labelled α-1,4 / α-1,6 / β-1,4 bonds for glucose, maltose, amylose, amylopectin, glycogen and cellulose; peptide-bond segments and per-bond close-ups (Ser –O–H ⋯ O=C, Asp⁻ ⋯ Lys⁺, Cys–S–S–Cys) for enzymes.
- **Carbohydrate set**: amylose and amylopectin (starch), glycogen, cellulose. Cellulose is never digested (no β-1,4 enzyme here); amylase stalls at α-1,6 branch points, leaving a **limit dextrin**.

- **Amylase** (starch → maltose, one maltose per binding), **maltase** (maltose → glucose + glucose), **starch synthase** (builds starch from glucose by condensation), and a **competitive inhibitor** of amylase.
- Water is explicit: droplets fly **in** for hydrolysis and **out** for condensation, with running counts.
- **Temperature** and **pH** sliders: heat raises collision speed and vibration until weak bonds snap (staggered, weakest first); pH flips R-group charges and breaks ionic bonds. Mild pH shifts are reversible; extremes and heat damage are **permanent** — cooling never refolds a cooked enzyme. The covalent disulfide survives both.
- **Under the microscope / inspector:** enzymes are shown OPENED UP — the chain spread as a wide hairpin so every numbered bond line (matching the live bond list) visibly joins its two amino acids; broken bonds show as snapped red stubs. An in-inspector strip switches between every molecule in the beaker.
- Live, minimizable **concentration–time graph** (starch / glycogen / maltose / glucose) with hover readout, timer, pause, speed and reset.
- **A link can open the Bond builder at one bond** (20 Nov 2026): `?build=polypeptide` (or `maltose`, `starch`, `cellulose`, `triglyceride`, `phospholipid`); `?build=fold` opens it with the chain complete, ready to fold. Without `build` the sim opens on the Enzyme lab, as before. The Year 7 cell game's IB boxes link here (its `js/game/quest.js` `OUT`).

## Scientific honesty

The **?** button in the app lists exactly what is accurate (bond types, mechanisms, water bookkeeping, permanence of denaturation) and what is deliberately simplified (16-bead cartoon enzymes vs ~500 amino acids; short straight starch; one-maltose-per-cut amylase; starch synthase without its real ADP-glucose/ATP cost). Salts are omitted intentionally — the IB syllabus names pH and temperature.

---

Made by **Dr Daniel Mompel Riera**. Built with plain HTML5 canvas; works offline once loaded.

## Licence

| What | Licence |
|---|---|
| **The software** — everything that runs: JavaScript, Apps Script, Python, Swift, HTML structure, CSS, build tools | [AGPL-3.0](LICENSE) |
| **The teaching material** — question text, explanations, diagrams and images I made, wherever they are stored | [CC BY-NC-SA 4.0](LICENSE-CONTENT) |

**In plain English.** Use it, change it, run it for your students — free, and you never need to ask.
If you change the software and let anyone else use it, *including over a network*, you have to publish
your source under the same licence. You may not sell the teaching material or use it commercially, and
the credit has to stay.

**Not covered:** third-party images and media keep their own licences — see the picture credits.

© 2026 Dr Daniel Mompel Riera. I hold the copyright, so I can grant other terms: if you want to use any of
this commercially, ask me at <dmompelriera@nlcsjeju.kr>.
