# Design of YAWYSIWYGEE

YAWYSIWYGEE has grown to be quite a complicated editor which fits together cohesively. The first attempts to build it were unsuccessful, but the project finally gained traction with the following strategy:

1. Build the data structures and representations to display a static document
2. Implement non-mutating interactions which do not modify the document
3. Add mutating interactions to edit the document

The design series will consider YAWYSIWYGEE's components in this order in the hopes of effectively communicating the architecture.