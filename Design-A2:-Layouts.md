[Previous - Design A1: Parser](https://github.com/JohnDTill/YAWYSIWYGEE/wiki/Design-A1:-Parser)

# Design A2: Layouts

Whenever a document is loaded or modified, the placement of elements in the QGraphicsScene needs to be updated so that the elements arranged appropriately. We can figure out coordinates for each element in its parent element coordinates. Elements will often be vertically aligned, but some elements will have a vertical offset, for example a superscripted element "x^2" is vertically aligned so that the unscripted text is vertically centered. Thus elements have 3 size dimensions: the width <i>w</i>, the distance upward from the horizontal line <i>u</i>, and the distance downward from the horizontal line <i>d</i>. This is shown in below:

![Layout Variables](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/LayoutElementDimensions.svg)

## Phrase

A phrase contains an arbitrary number of elements, which are layed out horizontally, separated by some extra padding, and vertically aligned. An example with three elements is illustrated:

![Phrase Layout](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/LayoutPhrase.svg)

Let there be n+1 elements The independent variables are the horizontal padding Δₚ and the elements sizes wᵢ, uᵢ, and dᵢ for i ∈ [0,  n]. We need to find the phrase size variables wₚ, uₚ, and dₚ, as well as the element locations (xᵢ, yᵢ). We want the phrase boundaries to align with the largest element boundaries. This layout has the formula:

* wₚ = w₀ + ∑_{i=1}^n Δₚ + wᵢ
* uₚ = max(uᵢ)
* dₚ = max(dᵢ)
* x₀ = xₚ
* xᵢ = xᵢ₋₁ + Δₚ   ∀i > 0
* yᵢ = yₚ + uₚ - uᵢ

## Fraction

A fraction construct is shown below. There are parameters Δᵥ and Δₕ to specify vertical and horizontal buffers from the fraction bar.

![Fraction Layout](https://raw.githubusercontent.com/JohnDTill/YAWYSIWYGEE/master/Wiki/Images/LayoutFraction.svg)

This layout has the solution
* w_f = max(wₙ, w_d) + 2Δₕ
* u_f = uₙ + dₙ + Δᵥ
* d_f = u_d + d_d + Δᵥ
* xₙ = x_f + (w_f - wₙ)/2
* yₙ = y_f
* x_d = x_f + (w_f - w_d)/2
* y_d = y_f + u_f + 2Δᵥ

## Conclusions

A few examples are considered to illustrate layouts, but there is a lot of room for improvement. The end result does not look as good as TeX. Improvements may involve considering more variables.