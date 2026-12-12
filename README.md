# Rutherford's Functions
A set of various number providers which provide common math functions. Trig, inverse trig, hyperbolics, natural logarithm, and gamma. 

All function inputs are under the relevant storage names and input paths, which can be replaced for your needs using any text/code editor of preference:

## Trig/Inverse Trig
All trigonometric and inverse functions (including hyperbolic versions) have their storage as "`trig.math`" and path as "`input`". However, `atan2` uses "`x`" and "`y`" as the inputs.

Minecraft has built-in sine and cosine functions, however, these are inaccurate for certain values due to the output referring to a lookup table and suffering from discarded angles due to indexing and truncation, with loss of accuracy after only 4 or 5 decimal places in certain cases.

Due to this, the trigonometry library includes corrected sine and cosine (`s7sin`, `s7cos`) accurate for the full float32 range up to +- 500 rad. This uses a Stride-7 method and corrects the output from the builtin with only 35% extra overhead. 

Other trig functions which derive from sin and cos also have Stride-7 versions for superior accuracy (cosecant and secant). There is also a specialised tangent and cotangent provider `s7tan` and `s7cot` for full float32 decimal precision within +- 500 rad, which are piecewise functions employing Stride-7 amongst other tricks at added cost.

## Miscellaneous

Natural logarithm `ln` has its storage as "`ln.math`" and path as "`input`".

Gamma function `gamma` has its storage as "gamma.math" and path as "`input`".