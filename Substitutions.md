One feature of the YAWYSIWYGEE editor is evaluation of substitution commands. There are three categories of substitutions commands: 
1. Simple '\\' commands which insert various mathematical unicode symbols, e.g. typing "\pi" and hitting space will result in "\pi" being deleted and the symbol 'π' being inserted
2. Short ad hoc commands which convert a combination of symbols to a unicode symbol, e.g. typing "<-" will result in a substitution to '←'
3. Commands to insert typesetting constructs, e.g. "\mat{2}{1}" results in creation of a 2x1 matrix.
If a substitution is undesirable, it can be redacted by an undo action.

# Unicode '\\' keywords

There are hundreds of unicode substitution commands. These are contained in a [LibreOffice spreadsheet](https://github.com/JohnDTill/YAWYSIWYGEE/blob/master/TypesetWidget/meta/TableKeywords.ods). From LibreOffice, the spreadsheet can be converted to a CSV file, and the "LatexSymbols.pro" project contains a script to parse the CSV file to a C++ dictionary incorporated in YAWYSIWYGEE.

# Ad hoc commands

There are several two-character combinations which will be joined into a single unicode character, e.g. typing ">_" will result in a substitution to '≥'. The two-character substitutions are contained in a [LibreOffice spreadsheet](https://github.com/JohnDTill/YAWYSIWYGEE/blob/master/TypesetWidget/meta/TableAdhocSymbols.ods), and running the "meta.pro" project will also generate YAWYSIWYGEE code from the CSV file.

# Constructs

Commands for typeset constructs are implemented in an ad hoc fashion. Such commands include:

* \\^
* \\_
* \\_^
* \\bigsum
* \\binom
* \\cases
* \\frac
* \\mat
* \\sqrt

A list of shorthand commands is given in a [LibreOffice spreadsheet](https://github.com/JohnDTill/YAWYSIWYGEE/blob/master/TypesetWidget/meta/TableConstructCodes.ods), although the table is not currently used for code generation.