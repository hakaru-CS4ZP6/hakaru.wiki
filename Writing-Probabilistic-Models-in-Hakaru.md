In this tutorial, I will give a brief overview of the necessary background information for creating your own probability models in Hakaru. A full language guide can be found at https://hakaru-dev.github.io/.

Hakaru is a probabilistic programming language. It is designed so that probabilistic models can be easily expressed programmatically. But what exactly does that mean? A probabilistic model uses a probability distribution with a random variable to describe the likelihood of the possible outcomes of an event or an experiment. Each distribution is defined by a mathematical function, which assigns probabilities to the outcomes. In the case of a continuous random variable, this is known as the probability density function (p.d.f.). In the case of a discrete random variable, this function is called the probability mass function (p.m.f.). 

In its current state, the Hakaru language offers a small set of simple, primitive distributions. The main goal of our project is to expand this library of distributions so that more complex models can be created. Furthermore, because many distributions are closely related to one another, we must investigate transformations between different distributions. This will serve as the main way for testing our distributions, because if our implementations are correct, then we should be able to show that two different Hakaru programs are computationally equivalent. (There will be more on transformations later on).

## Generating Samples 

Let us begin the tutorial by examining one of the most commonly occurring distributions, the normal distribution. This distribution is native to Hakaru, meaning that it is built in to the language. To get a feel for a new distribution, I recommend navigating to its Wikipedia page. This will show an explicit form of the p.d.f., as well as plots, information about the parameters, and ways that it relates to other distributions. The normal distributions looks like ...

![](https://i.imgur.com/8oXlW1l.png) 

Remember that the distribution describes the likelihood of the outcomes of an experiment. In the graph, the x-axis shows the values that the random variable can take. These are the outcomes. The y-axis shows the probability. The parameters can be used to shape the distribution. In this case, the parameters `mu` and `sigma` describe the mean and variance of the population, respectively. Let us see what this looks like in a Hakaru program...

Every Hakaru program is interpreted as a probabilistic model. When you run your program with the command `hakaru program.hk`, Hakaru will generate an infinite stream of samples from the distribution that your program describes and will then print them to the terminal. Each sample can be thought of as the outcome of one experiment or one trial. 

In Hakaru, we sample distributions by using the following notation: `x <~ normal(0, 1)`. This means that the variable, x, is pulled from a normal distribution with a mean of 0 and a standard deviation of 1. It is important to understand that the value of x will be different every time the distribution is sampled! Once the distribution is sampled, we can output the value simply with `return x`. At this point, our simple program looks like:

```
x <~ normal(0, 1)
return x
```

Save this as `normal.hk`. Now, from the command line, run `hakaru normal.hk`. You should see a stream of samples generated that looks like ...

![](https://imgur.com/CRRMpzs.png)

Remember that the values of the random variable are guided by the height of the distribution. The parameters that I have chosen match the red curve in the plots shown above. This means that when the samples are generated, we can expect most samples to be between -2 and +2. The p.d.f. indicates that the likelihood of generating a sample outside this range is very low. (NOTE: The "1.0" beside each sample is its weight, which is currently just the default. Samples can be assigned weights based on their relevance in the experiments, but we won't need to worry about that for these examples).

## Building New Distributions

The goal of our project is to build *new* distributions. Our focus is on univariate distributions, which are distributions that have only 1 random variable. Furthermore, these can be classified into continuous or discrete. A very comprehensive summary of most relevant distributions can be found here: http://www.math.wm.edu/~leemis/chart/UDR/UDR.html.

The chart shows a large map of all the different distributions. An arrow from distribution `A` to distribution `B` shows the transformation that must be applied to `A` to result in `B`. So, the plan of attack for creating new distributions is to build upon the primitive ones that already exist in the language (normal, categorical, etc.). New distributions are created by combining and transforming what has already been built. 

### Continuous

Let us walk through the process of writing a new continuous distribution. These are used to model variables that could take on any value in a given range, like height, or temperature. We will consult the chart to guide our design. We know that we have the use of the normal distribution at our disposal. By hovering over the normal distribution in the chart, we can see highlighted all the distributions that are directly related to it ...

![](https://imgur.com/KOm7PHC.png)

Let us try to implement the Chi-Square distribution (https://en.wikipedia.org/wiki/Chi-squared_distribution). The chart shows that the function takes in a parameter, `n`, which is supposed to be a positive integer. We can begin with a function signature, which follows Python-style declarations: 
```
def Chi_Square(n nat):
```
The transformation arrow from normal to chi-square indicates that the chi-square distribution is equivalent to the sum of the squares of `n` independently, identically distributed (i.i.d.) normal distributions. We can use the keyword `plate`, which lets us create an array of distributions:
```
plate _ of n: normal(0, 1)
```
Then, we can sample to create an array of samples:
```
p <~ plate _ of n: normal(0, 1)
# p might look like [+0.40162594617558117, -0.3851293597571288, +0.7421523433097424]
```
The return value is meant to be the sum of the squares of each sample. This can be done using the keyword `summate`, which is just a loop that adds values together. 
```
q = summate i from 0 to size(p): p[i]^2
return q
```
The whole function would look like:
```
def Chi_Square(n nat):
    p <~ plate _ of n: normal(0, 1)
    q = summate i from 0 to size(p): p[i]^2
    return q
```
This hakaru program will not compile yet! The function declaration is not enough. The program must represent an instance of an actual distribution. To generate samples, simply make a call to the function at the end of the script:
```
def Chi_Square(n nat):
    p <~ plate _ of n: normal(0, 1)
    q = summate i from 0 to size(p): p[i]^2
    return q

Chi_Square(3)
```
### Discrete

Let us now go through a simple example of creating a new discrete probability distribution. These are used to model variables that can only take certain values. For example, the outcome of rolling a die can be modelled using a discrete probability distribution, because the outcome of an experiment could only be an element of the set `{1, 2, 3, 4, 5 ,6}`. 

Let us try to implement the Bernoulli distribution (https://en.wikipedia.org/wiki/Bernoulli_distribution). After consulting the chart, we notice that the only arrows pointing into bernoulli come from the binomial distribution:

![](https://imgur.com/UfIKiVi.png)

We do not have this distribution already available to us, so we will have to create our own implementation! Luckily, Hakaru already provides a means for implementing discrete distributions. `categorical`, which is a native distribution, accepts an array of probabilities. For example, to model the outcome of rolling a die, we could create 6 categories with equal probability:
```
p = [1/6, 1/6, 1/6, 1/6, 1/6, 1/6]
roll <~ categorical(p)
return roll
```
When `categorical` is sampled, it returns the index of the element in p that was selected. We can use all of the information above to implement bernoulli. Bernoulli takes in one parameter, `p`, which is meant to be a real number between 0 and 1. In Hakaru, the data type for positive real numbers is called `prob`.
```
def bernoulli(p prob):
```
According to the description of the bernoulli distribution from Wikipedia, the bernoulli distribution is "the probability distribution of a random variable which takes the value 1 with probability p and the value 0 with probability q=1-p". So, we know there must be 2 categories, one with probability `p` and one with probability `q`:
```
a = [1 - p, p]
bern <~ categorical(a)
return bern
``` 
The previous code will not compile! `categorical` expects an array of `prob`. Because `prob` is the data type for positive real numbers, the compiler is worried that the value `1-p` might end up being negative. To handle this potential flaw, we can coerce the `real` type to `prob`. The following code will run just fine. The samples generated by calling `bernoulli(0.5)` could model the toss of a fair coin. 
```
def bernoulli(p prob):
	a = [real2prob(1 - p), p]
	bern <~ categorical(a)
	return bern

bernoulli(0.5)
```
