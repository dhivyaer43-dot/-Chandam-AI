 # Chandam AI

**A classical Tamil meter (Yaappu) checker.** Built in 24 hours at **Aurex'26**, a Classical Tamil language-tech hackathon.

> சொல்லில் சந்தம் • செய்யுளில் சிறப்பு

## The problem

Classical Tamil poetry follows strict rhythm rules called **Yaappu**, described in texts such as Tolkāppiyam and Nannūl. Today, checking whether a student's poem follows these rules is done manually by a teacher, line by line. Existing Tamil tools check modern spelling and grammar, not classical meter.

## What Chandam AI does

A student types or pastes a poem. The app:

1. Splits the Tamil text into syllable units (**Asai**) and labels each as **Ner** or **Nirai**
2. Groups them into **Seer** and checks the expected line structure (Kural Venba: 4 seer, then 3 seer)
3. Checks the **Thalai** connection between adjacent seer
4. Shows a match score and line-by-line feedback with colour-coded results

The app also has a **Learn** section (core concepts), a **Practice** quiz (Ner/Nirai), and a **Profile** screen with progress stats saved in the browser.

## Key terms

| Term | Meaning |
|---|---|
| Yaappu (யாப்பு) | The full system of meter rules for Tamil poetry |
| Asai (அசை) | A basic sound unit; either Ner (நேர்) or Nirai (நிரை) |
| Seer (சீர்) | A group of asai, the building block of a line |
| Thalai (தளை) | The rule for how two adjacent seer connect |

## Tech stack

- HTML, CSS, vanilla JavaScript (single file, no build step)
- Rule-based engine working on Tamil Unicode text (consonants, vowel signs, pulli)
- Browser `localStorage` for quiz and progress stats
- No backend, no external API, no login

## Run it

No installation needed.

1. Download `chandam-ai-designed.html`
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari)

Try this example in the Analyze screen:

```
யாதும் ஊரே யாவரும் கேளிர்
தீதும் நன்றும் பிறர்தர வாரா
```

## How it works

```
Poem text → Grapheme split → Asai (Ner/Nirai) → Seer grouping → Structure + Thalai checks → Score + feedback
```

All logic runs in the browser. Main functions in the source: `splitGraphemes`, `classifyAsai`, `groupIntoSeer`, `checkVenbaStructure`, `checkThalai`.

## Known limitations

This is a hackathon prototype, not a verified grammar authority.

- **Seer grouping is simplified:** each space-separated word is treated as one seer. In real Yaappu, a seer can span words or split a word.
- **Asai classification is a simplified per-syllable heuristic** and has not been verified against the full classical rules.
- **Thalai check is one simplified rule**, not the complete set of thalai types.
- **Only Kural Venba (2 lines)** is supported.
- Results should be verified with a Tamil literature expert before being used for teaching or grading.

## Roadmap

- Verify and refine the Asai, Seer and Thalai rules with a Tamil faculty advisor
- Support more forms: Nerisai Venba, Aciriyapa, Kalippa
- Final-line (ஈற்றடி) rule, Monai and Edhugai checks
- Login, saved poems across devices, and a backend
- Teacher dashboard for creating challenges and tracking student progress
- Flutter/Dart mobile app

## Team Data Divas

- Akshaya Dharshini M
- Dhivyabharathi A
- Akalya R

Built at Aurex'26.
