ROUGH DRAFT

# Data Structures

Eventually the QUndoCommand implementations to modify the document deserve more attention, but for now there are before/after pictures of the document data structure to make sense of the code.

## Phrase Insertion
A phrase insertion occurs when the inserted code has mathematical constructs, but no line breaks. The following diagram labels the different elements of this operation:

![Before/After inserting a phrase](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/CommandPhrase.svg)

Consider if you had the text `x = 1 + ⁜√⏴2⏵` and inserted `3 + ⁜√⏴4⏵, y = ` before the 1 to end up with the phrase `x = 3 + ⁜√⏴4⏵, y = 1 + ⁜√⏴2⏵`. Then the labeled elements are:
* t: `x = 1 + `
* str_ta: `x = `
* str_tb: `1 + `
* c: `⁜√⏴2⏵`
* ti: `3 + `
* ci: `⁜√⏴4⏵`
* ei: `, y = `

Phrase deletion is the same as phrase insertion, except the effect of "redo" and "undo" actions is reversed.

## Multiline Insertion

Multiline insertion is fairly complicated since we need to manage phrase connections *and* line connections.

![Before/After inserting multiline text or MathBran](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/CommandMultiline.svg)

# Indexing and Ownership
For a tree, we need something more complicated than an integer index to mark the location of a modification. The obvious options are to store a tree index or an address. A tree index would consist of a list of branches to take, which we would traverse down to the indexed node. That's complicated, so we store the address of the element being modified.

Indexing by addresss means that "removed" elements need to remain in memory as long as the modifying QUndoCommand exists, so instead of deleting and creating, the commands will hide and show elements during the course of undo/redo actions. Our QUndoCommands take ownership of elements they hide, and they relinquish ownership back to the document when they show those elements. Any owned elements are freed in the command's destructor.

This way all elements are owned either by the document or a command, so they are eventually freed. If the user successively undoes and then redoes their progress, we still can make the modification at the correct place because the stored address is valid.