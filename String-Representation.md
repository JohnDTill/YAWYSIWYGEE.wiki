In order to allow saving, loading, and easy copy/paste, the document tree needs a textual representation. We prefer that any special symbols in the document are not common mathematical notation. We define some arbitrary choices:
* ⁜ - Escape symbol
* ⏴ - Open symbol
* ⏵ - Close symbol

The escape symbol will be used to indicate the start of a construct, and the open and close symbols to enclose arguments. After the escape symbol and before arguments, we parse a single character which will correspond to a Construct's code. For example, the equation "i ≔ \sqrt{-1}" has a string representation: "i ≔ ⁜√⏴-1⏵". Of course this can nest arbitrarily deep, e.g. cos(π/4) = ⁜f⏴⁜√⏴2⏵⏵⏴2⏵ to represent cos(π/4) = \frac{\sqrt{2}}{2}.

Not every argument will be parsed as a SubPhrase. Some arguments contain information about the Construct being parsed. For example, to be parse a matrix unambiguously the file must indicate the number of rows or columns. In this case we store both so that [A B; C D] has a string representation ⁜⊞⏴2⏵⏴2⏵⏴A⏵⏴B⏵⏴C⏵⏴D⏵.

It is permissible to escape the special symbols. If a user entered "x = 3 ⁜ 2" in a document, the string representation would be "x = 3 ⁜⁜ 2". Hopefully the obscurity of the symbols chosen will prevent this from happening often, but it is accounted for in the parser.

This is the basic strategy behind serializing the tree, and the rest is specific details for Construct classes. A list of all the construct codes is given in a [LibreOffice spreadsheet](https://github.com/JohnDTill/YAWYSIWYGEE/blob/master/TypesetWidget/meta/TableConstructCodes.ods), although the table is not used as an input for code generation.