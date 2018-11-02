*Note: the color-coded parts, and lines starting with ">", are direct output from the program, while other code blocks are me writing out equations by hand*

The toy data is loaded, a 13-length sequence of a's and b's.  A sampling iteration begins, where one iteration involves repeatedly choosing a yet-unsampled pivot and sampling the associated sites, until all sites have been visited.

```
> Initial random seed: 1607150429 1
> Loaded data set of 13 characters
>
> Iteration #1
>
```

Zeroing in on one pivot-choice, the start-state is:

![](https://github.com/TomLippincott/haskmorph/blob/master/1.png)
```
> Starts: "a"=[-1, 0, 7, 10], "aa"=[2, 5], "b"=[1, 4, 8, 9, 11]
> Ends: "a"=[0, 1, 8, 11], "aa"=[4, 7], "b"=[2, 5, 9, 10, 12]
> Counts: "a"=4, "aa"=2, "b"=5
```

Red characters are *morph-final*, i.e. the site's boolean variable is currently true.  Blue backgrounds correspond to the known-word-boundaries (irrelevant for this discussion).  "Starts" maps each unique morph under the current state to its start-positions, "Ends" to its end-positions (the "Starts" positions are one less than you might expect, that's so they line up the right way with "Ends" and we can do quick set intersections).  "Counts" maps each unique morph to its count.

```
> Pivot: 6
> Morphs: left="a", right="a"
> Matching, non-conflicting positive sites: [0]
> Matching, non-conflicting negative sites: [3, 6]
```
![](https://github.com/TomLippincott/haskmorph/blob/master/2.png)

We've chosen site 6, uniformly at random, as our pivot.  This corresponds to the underlined character, in this case the first "a" of a current "aa" morph, so this is a potential boundary between an "a" to the left, and an "a" to the right.  We've determined that sites 0 and 3 match, and are a non-conflicting set, so they can be sampled along with the pivot.  Note that site 0 is already set to true, so it will subtract different counts than sites 3 and 6.

```
> Counts: "a"=2, "b"=5
> Params: alpha=0.1, generateProb=0.6, uniformCharProb=0.5
```

First, we update the counts: we're sampling in the middle of current "aa" morphs for sites 3 and 6, so subtract 2 from "aa".  For site 0, where there's an existing boundary, we subtract 2 from "a" (left and right sides).  Our global hyper-parameters are printed here for reference.  "generateProb" and "uniformCharProb" control the length of morphs as described in the Goldwater paper: an n-length morph has probability "((uniformCharProb * generateProb) ^ n) * (1.0 - generateProb)", so with the hyper-params, 
```
mu("a") = ((0.5 * 0.6) ^ 1) * 0.4 = 0.12
mu("aa") = ((0.5 * 0.6) ^ 2) * 0.4 = 0.036
```

The posterior probability of the words given the counts is:

```
P(w) = (alpha * mu(w) + count(w)) / (alpha + count(*))
P("a") = (0.1 * 0.12 + 2) / (0.1 + 7) = 0.28338
p("aa") = (0.1 * 0.036 + 0) / (0.1 + 7) = 0.00050704
```

Since there are three sites, we can set 0/3, 1/2, 2/1, or 3/0 sites to positive/negative, and there are 1, 3, 3, and 1 possible configurations, respectively.  For each positive assignment we include two probabilities (left and right word), for each negative assignment just one (the unsplit word):

```
P(m=0) = 1 * P("aa") ^ 3
P(m=1) = 3 * P("aa") ^ 2 * P("a") ^ (1 * 2)
P(m=2) = 3 * P("aa") ^ 1 * P("a") ^ (2 * 2)
P(m=3) = 1 * P("a") ^ (3 * 2)
```

Which seems to be what the program is indeed getting:

```
> Distribution: [0.00000025, 0.00011736, 0.01858770, 0.98129469]
> Chose positive count: 3
```

The sampler decides to set all of the sites to positive:

![](https://github.com/TomLippincott/haskmorph/blob/master/3.png)
```
> Starts: "a"=[-1, 0, 2, 3, 5, 6, 7, 10], "b"=[1, 4, 8, 9, 11]
> Ends: "a"=[0, 1, 3, 4, 6, 7, 8, 11], "b"=[2, 5, 9, 10, 12]
> Counts: "a"=8, "b"=5
```

Since we are turning all three sites into boundaries between an "a" on the left and an "a" on the right, we add 6 to the counts for morph "a", and all sites are now red, having sampled away the two occurrences of "aa".  In the larger scope of this iteration over the data, the three sites (0, 3, and 6) are marked as "sampled" so we don't return to them this iteration.
