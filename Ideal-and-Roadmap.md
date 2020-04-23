# Ideal
YAWYSIWYGEE aims to allow typesetting of valid mathematical notations with a modular design suitable to be incorporated in any project.

### Roadmap

The direction of the project should proceed to make YAWYSIWYGEE more useful while adhering to its ideal.

Much time has been spent hacking out new features to verify their viability. The result is a good MVP , but a major redesign will ease the path to future additions.
1. Consider using arrays instead of linked lists. This is a major change, but could provide a much easier road to source mapping and allowing multiple cursors like QTextCursor. Clicking would be more expensive.
2. **Clarify the memory model**: Which actions should directly modify the document, and which actions should route through the Cursor class to make changes?
3. **Layout improvements**: The layout system doesn't always look right, so more thought should be put into layout formulas. Possibly look to TeX for inspiration.
4. **Source mapping**: Syntax and error highlighting cues will come from a parser external to this project. Such a parser will examine the serialized representation. Prerequisite to highlighting is a method of mapping source indices to the document tree.
5. **Advanced IDE features**: Auto-completion, syntax highlighting including static analysis, context-menu options, etc.
* Think about commenting. Commenting can easily be supported in a language by parsing typical patterns e.g. `//COMMENT\n` or `/*COMMENT*/`, but the experience might be better with a comment construct, e.g. change the background style.
* Think about an alignment feature. Systems of equations look better aligned, e.g. how LaTeX would format `x + y &= 4 \\ 2x + y &= 5`.
* Add a mode to record macros for end-to-end testing, benchmarking, and leak detection.
* The generated WASM isn't friendly to use in web pages. As it stands, incorporating YAWYSIWYGEE into web apps would require a separate JS thrust.

Minor
* Integral characters are at a bad angle, so they are rotated in the construct paint() methods. This is an awkward solution, and doesn't work for multiple integrals. Also, for German and Russian users integrals should be the same layout as big operators, that is underscripts and overscripts instead of subscripts and superscripts.
* Quivira is ~1.5MB and the latest WASM file is ~15MB, so using a subset of glyphs could have a substantial impact
* The Text implementation could be better. Inheriting from QGraphicsTextItem is probably overkill.
* CursorView implementation could be optimized.
* MathBran source should be commented in SVGs and PNGs so that any shared images can easily be reconstructed.
* Add a Typeset::LineEdit. This would help enable a search feature, or use for forms.