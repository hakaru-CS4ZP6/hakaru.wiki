*Basic info for writing test cases can be found in `hakaru/tests/README.md`*

Writing tests will involve 2 basic steps:

### Step 1 - Writing test programs in `hakaru/tests/RoundTrip/`
Write a pair of hakaru programs that you expect `hk-maple` (formerly known as `simplify`) will have the same output for. These test cases will follow the list of relations for each distribution's wikipedia page.

Use the following convention when naming the hakaru test programs (not finalized):

```
 t_startDistribution_to_endDistribution.0.hk        <-- Implement transformation from wikipedia
 t_startDistribution_to_endDistribution.expected.hk <-- Call stdlib implementation of end distribution
```

The way these test programs will actually be written will vary from relation to relation, so not much more can be said here. 

### Step 2 - Adding your test case to `hakaru/haskell/Tests/RoundTrip.hs`
If you are the first person adding test cases for the distribution you are testing the relations of, be sure to add a section for the distribution to `Roundtrip.hs`. (e.g. below for standardChiSq() relation testing):

![](https://i.imgur.com/gRS4vem.png)

Finally, add your test-case to the appropriate set of test-cases in `RoundTrip.hs`. Take note of the array-syntax of these sets of test-cases **(i.e. make sure you have comma's between test cases!)** Your test case should look something like this:

```
"t_startDistribution_to_endDistribution" ~: testConcreteFiles "tests/RoundTrip/t_startDistribution_to_endDistribution.0.hk" "tests/RoundTrip/t_startDistribution_to_endDistribution.expected.hk",
```

And you should be good to go! Now this test should run when you run `stack test`.