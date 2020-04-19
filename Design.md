# Design of YAWYSIWYGEE

YAWYSIWYGEE has grown to be quite a complicated editor which ties many features together cohesively. The first attempts to build it were unsuccessful, but the project finally gained traction with the following strategy:

<ol type="A">
  <li>Build the data structures and representations to display a static document</li>
  <li>Implement non-mutating interactions which do not modify the document</li>
  <li>Add mutating interactions which alter the document</li>
</ol>

The design series will consider YAWYSIWYGEE's components in this order in the hopes of effectively communicating the architecture.

[Next - Design A0: Document Data Structure](https://github.com/JohnDTill/YAWYSIWYGEE/wiki/Design-A0:-Document-Data-Structure)