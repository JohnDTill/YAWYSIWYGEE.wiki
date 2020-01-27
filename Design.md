# Document Data Structure: A Tree

The basic idea of the editor is that pieces of text will be separated by typeset constructs, i.e. some mathematical notation which requires special formatting. The class to represent an alternating list of text and constructs is dubbed a ``Phrase'', illustrated below.

![Phrase Data Structure](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/DesignDocument/Fig/Source/Phrase.svg)

The phrase will always start and end with text. Even when the text on one side of the construct is blank, we want to be able to place the text cursor there, so there will be an empty text object.
The constructs themselves will contain phrases, e.g. a fraction-construct will have a phrase in the numerator and a phrase in the denominator. Thus the document data structure is built for arbitrarily deep nesting of typeset constructs. An example of the fraction class implementing InlineConstruct is shown below.

*ADD IMAGE*

Aside from drawing the separator bar, the fraction has two child phrases for the numerator and denominator.
Thus the overall data structure is a tree. This is illustrated in the figure, which shows the phrase for x = \frac{1}{\sqrt{2}}:

![Nested structure of a fraction](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/DesignDocument/Fig/Source/NestedPhrase.svg)

When creating a whole document, there is a top level of phrases which are joined together vertically.
These phrases are aggregate members of the ``Line'' class, which also includes links to adjacent lines, and a line number as shown below.

*ADD IMAGE*

As one final example, consider the equation:
arctan(x) = \frac{1}{x^2 + 1}, \;\; i = \sqrt{-1}
This will have a data structure:

![Data structure for a line of text: "arctan(x) = \frac{1}{x^2 + 1}, \;\; i = \sqrt{-1}"](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/DesignDocument/Fig/Source/Connections.svg)

The document has a tree structure, where the first Phrases are Lines, and subsequent Phrases are SubPhrases which are owned by InlineConstructs. Three implementations of inline construct are shown.