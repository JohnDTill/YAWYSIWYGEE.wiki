# Ideal
YAWYSIWYGEE aims to allow typesetting of valid mathematical notations with a modular design suitable to be incorporated in any project.

### Roadmap

The direction of the project should proceed to make YAWYSIWYGEE more useful while adhering to its ideal.

1. **Refactor**: Much time has been spent hacking out new features to verify their viability, so refactoring next will ease the path to future additions.
2. **Clarify the memory model**: Which actions should directly modify the document, and which actions should route through the Cursor class to make changes?
3. **Fix visual ambiguity of scripts**: Right now it is hard to determine if the cursor is in a script base or to the left of the script construct. Word fixes this problem by giving SubPhrases a gray highlight when the cursor is inside. Another option is to make it so that scripts do not have a base SubPhrase, but rather read size values to the left to determine placement.
4. **Layout improvements**: The layout system doesn't always look right, so more thought should be put into layout formulas. Possibly look to TeX for inspiration.
5. **Source mapping**: Syntax and error highlighting cues will come from a parser external to this project. Such a parser will examine the serialized representation. Prerequisite to highlighting is a method of mapping source indices to the document tree.
6. **Advanced IDE features**: Auto-completion, syntax highlighting including static analysis, context-menu options, etc.
* Think about commenting. Commenting can easily be supported in a language by parsing typical patterns e.g. `//COMMENT\n` or `/*COMMENT*/`, but the experience might be better with a comment construct, e.g. change the background style.
* Think about an alignment feature. Systems of equations look better aligned, e.g. how LaTeX would format `x + y &= 4 \\ 2x + y &= 5`.
* Add a mode to record macros for end-to-end testing, benchmarking, and leak detection.
* Update serialization to use conformant [MathBran](https://github.com/JohnDTill/MathBran).

Minor
* Limit should be a standalone construct? Right now it is an underscripted word, so the representation is `⁜w⏴lim⏵⏴UNDERSCRIPT⏵`. I think the underscript *always* requires an arrow for a valid limit, `⁜w⏴lim⏵⏴ARG1→ARG2⏵`. If this is true, then the arrow could be absorbed into the construct: `⁜l⏴ARG1⏵⏴ARG2⏵`.
* Single integrals should be separate from multiple integrals? Currently all integrals have two optional arguments for a subscript and a superscript, but I don't think multiple integrals will ever have a superscript.
* Integral characters are at a bad angle, so they are rotated in the construct paint() methods. This is an awkward solution.
* The Text implementation could be better. Inheriting from QGraphicsTextItem is probably overkill.
* CursorView implementation could be optimized.