# Design Hack: Scripts
## Note: this design still needs to be implemented
Scripts are wily little bastards. There are three ways to make them respond to layout updates, and they are all *wrong*.

The way it was originally done in YAWYSIWYGEE is to have a body as part of the script construct. So `x²` was represented with `⁜^⏴x⏵⏴2⏵`, and the script position can update whenever the height of the body changes. However, using the body dimensions to set the script position is not appropriate- the script does not necessarily apply to the body, only the rightmost term. The folly of this approach can be seen below:

![](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/ScriptOldMethod.svg)

The matrix is multiplied by 2^2, but since the matrix is inside the script body, the layout is wrong.

The second approach, which MS Word takes, is to still use a script body, but position the script based on the rightmost symbol in the body:

![](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/ScriptWord.png)

Why would you even include a body if the script position is only dependent on the last symbol? Because it fits with a nice version of event propogation where subphrases notify their parents of resizes. This *wrong* approach preserves abstraction at the expense of letting you put terms in the body which are unrelated to the script, and making you navigate through a body which is actually meaningless.

The third *wrong* approach, the one that YAWYSIWYGEE uses, is to make the script an independent construct, e.g. `x²` is represented by `x⁜^⏴2⏵`. The design implications are:

1. When text resizes, it needs to check if there is a construct to the right and notify it that it has resized.
2. When a construct resizes, it notifies the text to the right, which will pass the signal along if it is empty and has a construct to the right.
3. If the signal reaches a script, after resizing it will continue the event chain in case there are nested scripts.

This third approach is hacky. It takes a nice polymorphic construct hierarchy and warps it for the benefit of one single construct implementation. However, it has the following advantages:
* Better user experience without navigating illegitimate subphrase
* Cannot form construct which violates precedence `⁜^⏴x + y⏵⏴2⏵`
* Easier to make editor substitution `x\^2` to `x⁜^⏴2⏵` than to `⁜^⏴x⏵⏴2⏵` (although Word does make a substitution moving the left character to the new script construct's body)
* The performance impact of sending the extra signals is likely negligible
* Easier to mathematically parse scripts on right `x⁜^⏴2⏵` rather than scripts behaving like groupings `⁜^⏴x⏵⏴2⏵`, which wouldn't be significant if scripts were only exponentiation and index specifiers, but scripts may also be ID-modifiers `x⁜^⏴*⏵ ∈ ℝ⁜^⏴+⏵`, operators `A⁜^⏴⊤⏵B⁜^⏴†⏵C⁜^⏴∨⏵`, dimensions `I⁜_⏴3×3⏵ ∈ ℝ⁜^⏴3×3⏵`, arguments `log⁜_⏴2⏵16`, exponents *in weird places* `sin⁜^⏴2⏵x + cos⁜^⏴2⏵x ⇒ 1`, etcetera! You have better context for parsing when the "body" comes first.

So YAWYSIWYGEE has some additional design complexity to facilitate script positioning without a body subphrase, but hopefully the user will never have to know that **scripts are bastards**.