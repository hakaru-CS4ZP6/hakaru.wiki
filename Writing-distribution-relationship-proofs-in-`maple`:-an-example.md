When a test case fails, we will need to derive a proof based on the PDFs that the test case should have passed. This is to be done in `maple`. 

The following example (from `t_stdChiSq_to_exponential.proof.mpl`) is provided to give new maple users a boost in figuring out the maple syntax relevant to our purposes. I've added comments to elaborate more on what goes where.

```
# Proof by PDF that X <~ standardChiSq(2) == Y <~ exponential(1/2)

# First we explicitly define the PDF of the distribution we are trying to transform
PDF_chisq := (n, x) -> x^(1/2*n-1)*exp(-1/2*x)/(2^(1/2*n))/GAMMA(1/2*n); 
# In more complicated test cases, this initial declaration would be followed by transformations of the above
simplify(PDF_chisq(2,x)); # We simplify the final result of the transformation

# Here we explicitly define the PDF of the distribution we are transforming into
PDF_exponential := (l, x) -> l*exp(-l*x); 
simplify(PDF_exponential(1/2,x)); # Run simplify twice so we can inspect visually

# This should return true if our proof is well-formed.
evalb(PDF_chisq(2,x) = PDF_exponential(1/2,x));

```