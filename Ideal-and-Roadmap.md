# Ideal
YAWYSIWYGEE aims to allow typesetting of valid mathematical notations with a modular design suitable to be incorporated in any project.

### Roadmap

The direction of the project should proceed to make YAWYSIWYGEE more useful while adhering to its ideal.

1. **Clarify the memory model**: Which actions should directly modify the document, and which actions should route through the Cursor class to make changes?
2. **Layout improvements**: The layout system doesn't always look right, so more thought should be put into layout formulas. Possibly look to TeX for inspiration.
3. **Source mapping**: Syntax and error highlighting cues will come from a parser external to this project. Such a parser will examine the serialized representation. Prerequisite to highlighting is a method of mapping source indices to the document tree.
4. **Advanced IDE features**: Auto-completion, syntax highlighting including static analysis, context-menu options, etc.
* Think about commenting. Commenting can easily be supported in a language by parsing typical patterns e.g. `//COMMENT\n` or `/*COMMENT*/`, but the experience might be better with a comment construct, e.g. change the background style.
* Think about an alignment feature. Systems of equations look better aligned, e.g. how LaTeX would format `x + y &= 4 \\ 2x + y &= 5`.

Minor
* Integral characters are implemented using SVGs, should use character glyphs
* The Text implementation could be better. Inheriting from QGraphicsTextItem is probably overkill.
* CursorView implementation could be optimized.
* Add a TypesetLineEdit. This would help enable a search feature, or use for forms.
* Allow multiple cursors like QTextCursor.