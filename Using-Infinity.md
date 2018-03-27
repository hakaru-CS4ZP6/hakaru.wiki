* In Hakaru, `∞` is used to denote infinity.
* The places that you might encounter infinity are either in the transformations or the PDF/PMFs.

### Infinity used for sampling
For sampling we might need to evaluate expressions that involve infinity. Hakaru cannot convert infinity to natural or integer types and it can only be used as prob or real. Because of this expressions that involve infinite sequences like infinite sums, infinite products and infinite arrays cannot be evaluated and attempting to do so will produce an error.
I think it might be a good idea to stay away from doing evaluations that involve infinity because Hakaru doesn't have the correct notion about infinity. This can be seen if you try to evaluate `∞**0` which produces `1`. Because of this, for now, we won't be able to sample from distributions that involve infinity in their derivation.

### Infinity used for equivalence testing
For equivalence testing we don't need the expressions to be evaluated. Since maple is used for symbolic manipulation and simplification, being able to represent the expressions in the correct syntax is enough. For example `summate i from 1 to ∞: (1/i)**3` has the correct syntax and running it with `hk-maple` will work fine but running it with `hakaru` will produce an error. If you don't want to use `hk-maple`, you can create an anonymous function `fn` and run `hakaru` instead. The following code is an example with `fn`.
`fn i nat:
    summate i from 1 to ∞: (1/i)**3`