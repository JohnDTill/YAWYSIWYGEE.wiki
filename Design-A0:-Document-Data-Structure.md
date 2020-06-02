[Previous - Design](https://github.com/JohnDTill/YAWYSIWYGEE/wiki/Design)

The basic idea of the editor is that pieces of Text will be separated by typeset Constructs, i.e. some mathematical notation which requires special formatting. The class to represent an alternating list of Text and Construct objects is dubbed a Phrase, illustrated below.

![Phrase Data Structure](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/DataStructurePhrase.svg)

The Phrase will always start and end with Text. Even when the Text on one side of the construct is blank, we want to be able to place the text cursor there, so there will be an empty Text object.
The Constructs themselves will contain Phrases, e.g. a Fraction will have a Phrase in the numerator and a Phrase in the denominator. Thus the document data structure is built for arbitrarily deep nesting of typeset Constructs. An example of the Fraction class implementing InlineConstruct is shown below.

![Fraction data structure](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/DataStructureFraction.svg)

Aside from drawing the separator bar, the fraction has two child phrases for the numerator and denominator.
Thus the overall data structure is a tree. This is illustrated in the figure, which shows the phrase for x = \frac{1}{\sqrt{2}}:

![Example of nested structure of a fraction](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/DataStructureFractionExample.svg)

When creating a whole document, there is a top level of phrases which are joined together vertically.
These phrases are aggregate members of the Line class, which also includes links to adjacent lines, and a line number as shown below.

As one final example, consider the equation:
arctan(x)' = \frac{1}{x^2 + 1},  i = \sqrt{-1}
This will have a data structure:

![Data structure for a line of text: "arctan(x)' = \frac{1}{x^2 + 1},  i = \sqrt{-1}"](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/DataStructureDocument.svg)

The document has a tree structure, where the first Phrases are Lines, and subsequent Phrases are SubPhrases which are owned by InlineConstructs. Three implementations of inline construct are shown.

[Next - Design A1: Parser](https://github.com/JohnDTill/YAWYSIWYGEE/wiki/Design-A1:-Parser)