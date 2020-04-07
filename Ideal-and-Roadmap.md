# Ideal
YAWYSIWYGEE aims to allow typesetting of valid mathematical notations with a modular design suitable to be incorporated in any project.

### Roadmap

The direction of the project should proceed to make YAWYSIWYGEE more useful while adhering its ideal.

1. **Refactor**: Much time has been spent hacking out new features to verify their viability, so refactoring next will ease the path to future additions.
2. **Clarify the memory model**: Which actions should directly modify the document, and which actions should route through the Cursor class to make changes?
3. **Fix visual ambiguity of scripts**: Right now it is hard to determine if the cursor is in a script base or to the left of the script construct. Word fixes this problem by giving SubPhrases a gray highlight when the cursor is inside. Another option is to make it so that scripts do not have a base SubPhrase, but rather read size values to the left to determine placement.
4. **Layout improvements**: The layout system doesn't always look right, so more thought should be put into layout formulas. Possibly look to TeX for inspiration.
5. **Source mapping**: Syntax and error highlighting cues will come from a parser external to this project. Such a parser will examine the serialized representation. Prerequisite to highlighting is a method of mapping source indices to the document tree.