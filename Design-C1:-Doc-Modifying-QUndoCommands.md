ROUGH DRAFT

# Indexing and Ownership
If the document were a view of the underlying MathBran source, then insertions and deletions would be easy. But for most purposes I think it makes more sense to modify the doc tree directly. For a tree, we need something more complicated than an integer index to mark the location of a modification. Rather than storing a tree index, we store an address to the element being modified. This means that "removed" elements need to remain in memory as long as the modifying QUndoCommand exists, so our commands take ownership of elements they hide during the course of undo/redo actions, and they relinquish ownership when they show those elements. Any owned elements are freed in the command's destructor.

This way all elements are owned either by the document or a command, so they are eventually freed. If the user successively undoes and then redoes their progress, we still can make the modification at the correct place because the stored address is valid.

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