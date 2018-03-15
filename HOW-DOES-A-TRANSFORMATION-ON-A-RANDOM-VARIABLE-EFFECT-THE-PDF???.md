See here: https://www.cl.cam.ac.uk/teaching/0708/Probabilty/prob11.pdf

Assume X ~ dist_A(k) has a pdf such as PDF_A(k,x)

Given a transformation Y = f(X) where Y ~ dist_B(l) how to get PDF_B?

First find the inverse transformation of the transformation that's done on the random variable:

i.e. if f(x) = y, then find g(y) = x.

Then we get the new PDF by subbing in the inverse transformation for x and multiplying by the derivative of the inverse transformation:

PDF_B(l,x) = PDF_A(k,g(x))*g'(x)

Do mappings between parameters k and l as necessary.