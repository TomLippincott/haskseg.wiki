The toy data is loaded, consisting of 21 characters/3 whitespace-separated words (the sampler isn't using the latter info, it's just for known-word-boundary scoring).  A bit of the first iteration runs (an iteration is defined by however many pivot-choices it takes to have considered every site at least once).

```
Initial random seed: 1607150429 1
Loaded data set of 21 characters/3 words

Iteration #1

...
```

Zeroing in on one pivot-choice->sample->update, the start-state is:

![](https://github.com/TomLippincott/haskmorph/blob/master/1.png)
```
Starts: "a"=[-1, 0, 7, 10], "aa"=[2, 5], "b"=[1, 4, 8, 9, 11]
Ends: "a"=[0, 1, 8, 11], "aa"=[4, 7], "b"=[2, 5, 9, 10, 12]
Counts: "a"=4, "aa"=2, "b"=5
```

Red characters are *morph-final*, i.e. the site's boolean variable is currently true.  Blue backgrounds correspond to the known-word-boundaries (irrelevant).  "Starts" maps each unique morph under the current state to its start-positions, "Ends" to its end-positions (the "Starts" positions are one less than you might expect, that's so they line up the right way with "Ends" and we can do quick set intersections).  "Counts" maps each unique morph to its count.

```
Pivot: 6
Morphs: left="a", right="a"
Matching, non-conflicting positive sites: [0]
Matching, non-conflicting negative sites: [3, 6]
```
![](https://github.com/TomLippincott/haskmorph/blob/master/2.png)

We've chosen site 6, uniformly at random, as our pivot.  This corresponds to the underlined character, in this case the first "a" of a current "aa" morph, so this is a potential boundary between an "a" to the left, and an "a" to the right.  We've determined that sites 0 and 3 match, and are a non-conflicting set, so they can be sampled along with the pivot.  Note that site 0 is already set to true, so it will subtract different counts than sites 3 and 6.

```
Counts: "a"=2, "b"=5
Params: alpha=0.1, generateProb=0.6, uniformCharProb=0.5
```

First, we update the counts: we're sampling in the middle of current "aa" morphs for sites 3 and 6, so subtract 2 from "aa".  For site 0, where there's an existing boundary, we subtract 2 from "a" (left and right sides).  Our global hyper-parameters are printed here for reference.  "generateProb" and "uniformCharProb" control the length of morphs as described in the Goldwater paper: an n-length morph has probability "((uniformCharProb * generateProb) ^ n) * (1.0 - generateProb)", so with the hyper-params, 
```
mu("a") = ((0.5 * 0.6) ^ 1) * 0.4 =
mu("aa") = ((0.5 * 0.6) ^ 2) * 0.4 = 
```

The posterior probability of the words given the counts is:

```
P(w) = (alpha * mu(w) + count(w)) / (alpha + count(*))
P("a") = ((0.1 * mu("a")) + 2) / (0.1 + 7)
p("aa") = (0.1 * mu("aa") + 0) / (0.1 + 7)
```

Since there are three sites, we can set 0/3, 1/2, 2/1, or 3/0 sites to positive/negative, and there are 1, 3, 3, and 1 possible configurations, respectively.  

```
Distribution: [0.00000025, 0.00011736, 0.01858770, 0.98129469]
Chose positive count: 3
```

Using these counts, the hyper-parameters, and plugging them into the Liang paper's equation with the number of sites=3, we get a categorical over the possible number to set to positive, and select 3.  I also calculated these probabilities by hand, and get the same values, so I'm pretty sure it's correct w.r.t. how I read the paper, but if you'd like to take a shot independently to see if we're on the same page, that would be great.  Basically, just take the parameters/counts/sites explicitly printed here, plug them into the paper as you understand it, and see if that's what you get...

![](https://github.com/TomLippincott/haskmorph/blob/master/3.png)
```
Starts: "a"=[-1, 0, 2, 3, 5, 6, 7, 10], "b"=[1, 4, 8, 9, 11]
Ends: "a"=[0, 1, 3, 4, 6, 7, 8, 11], "b"=[2, 5, 9, 10, 12]
Counts: "a"=8, "b"=5
```

Since we are turning all three sites into boundaries between an "a" on the left and an "a" on the right, we add 6 to the counts for morph "a", and all sites are now red, having sampled away the two occurrences of "aa".  In the larger scope of this iteration over the data, the three sites (0, 3, and 6) are marked as "sampled" so we don't return to them this iteration.

Finally, for monitoring the sampler, there are two values being calculated after each iteration.  First, F1 of the current boundary guesses (the red characters) and the known boundaries from whitespace (the blue backgrounds).  Second, the log-likelihood of the current morphs.
