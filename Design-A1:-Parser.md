[Previous - Design A0: Document Data Structure](https://github.com/JohnDTill/YAWYSIWYGEE/wiki/Design-A0:-Document-Data-Structure)

YAWYSIWYGEE relies on the [MathBran](https://github.com/JohnDTill/MathBran) specification to load and save documents in a serialized format. This is accomplished in the "Parser" class. Parsing uses a two-pass approach where the MathBran code must first pass an assertion of validity, then the parser performs a second stage to construct document elements. This means that elements can be allocated without a complicated strategy for memory cleanup in case of an error.

[Next - Design A2: Layouts](https://github.com/JohnDTill/YAWYSIWYGEE/wiki/Design-A2:-Layouts)