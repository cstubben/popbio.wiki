Before creating a projection matrix, it is important to consider the timing of the census. At least for plants, it is not always clear whether the population was sampled using a pre or post-breeding census.  In some cases, matrix models may be arranged using either approach, especially when researchers only count fruits - if most fruits are immature, then seeds have yet to be released or "born" (pre-breeding), or if most fruits have fallen or dehisced, then the seeds were just "born" (post-breeding).  

Consider a plant with three life history stages, seeds (no seed bank), small vegetative plants, and large flowering plants.  Every year, 11% of the seeds germinate and grow into small vegetative plants the next year, 30% of small plants survive and grow into flowering plants, and 40% of flowering plants survive and flower again the next year. Flowering plants typically produce 4 fruits with 5 seeds each (20 total seeds). The following code can be used to construct models for either census.

Save the vital rates in a list and construct the projection model for a post-breeding census using an expression. In this census, the fertilities include the probability that a plant will survive over the census interval to give "birth" to a seed just before the census.

```R
vr <- list( s0=0.11 , s1=0.3, s2=0.4, f2=20 )
stages <- c("seed", "veg", "flwr")
post <- expression( matrix2(c(
0,  s1*f2, s2*f2,
s0, 0,     0,
0,  s1,    s2), stages ))
```

Evaluate the vital rates and calculate the population growth rate

```R
A1 <- eval(post, vr)
A1
     seed veg flwr
seed 0.00 6.0  8.0
veg  0.11 0.0  0.0
flwr 0.00 0.3  0.4

lambda(A1)
[1] 1.0366
```

Next, arrange the vital rates for a pre-breeding census.  Since the seeds are "born" just after the census, the survival rate of seeds over the census interval is included in the fertility estimate and a separate "seed" stage is not included in the model (since there is no long-term seed bank).

```R
pre <- expression(matrix2(c(
0,  f2*s0,
s1, s2  ),   stages[-1] ))
A2 <- eval(pre, vr)
A2
     veg flwr
veg  0.0  2.2
flwr 0.3  0.4
 
lambda(A2)
[1] 1.03666
```

### Vital rate estimates

Vital rates may also be estimated using an expression, for example, the seed survival rates are sampled 100 times from a beta distribution with mean=0.11 and stdev=0.05.

```R
vr <- expression( list( s0=betaval(0.11, 0.05) , s1=0.3, s2=0.4, f2=20 ))

eval(pre, eval( vr))
     veg     flwr
veg  0.0 1.100175
flwr 0.3 0.400000

x <- sapply( 1:100, function(x) lambda(eval(pre, eval( vr))))
quantile(x, c(.05,.95))
       5%       95% 
0.6972243 1.3875105 
```

### Census records

For comparison, let's see how to create the same matrix from census records using transition frequency tables (included in the projection.matrix function, which is explained in more detail in the popbio [paper](http://www.jstatsoft.org/v22/i11)).  In this example, each plant in a small plot was tagged with a unique id for relocating the next year, and then the stage and number of fruits were recorded.  The following code will create the data set.

```R
x1 <- data.frame(id=1:15, year=2011, stage=rep(c("veg","flwr"), c(10,5) ), fruits=c( rep(0,10), 3, 1,10, 4,2 )  )
x1
   id year stage fruits
1   1 2011   veg      0
2   2 2011   veg      0
3   3 2011   veg      0
4   4 2011   veg      0
5   5 2011   veg      0
6   6 2011   veg      0
7   7 2011   veg      0
8   8 2011   veg      0
9   9 2011   veg      0
10 10 2011   veg      0
11 11 2011  flwr      3
12 12 2011  flwr      1
13 13 2011  flwr     10
14 14 2011  flwr      4
15 15 2011  flwr      2
```

The next year, we recorded the fates of the tagged plants and mark 11 new recruits.  

      x2 <- data.frame(id=1:26, fate=rep(c("dead", "flwr", "dead", "veg"), c(7,5,3,11) ))

Join the two censuses and add individual fertilities based on the proportional reproductive outputs of flowering plants and the total number of new vegetative plants at the end of the interval (11 new recruits).

```R
trans01 <- merge(x1, x2, by="id", sort=FALSE)
trans01$veg <- trans01$fruits / sum(trans01$fruits) * 11
trans01
   id year stage fruits fate  veg
1   1 2011   veg      0 dead 0.00
2   2 2011   veg      0 dead 0.00
3   3 2011   veg      0 dead 0.00
4   4 2011   veg      0 dead 0.00
5   5 2011   veg      0 dead 0.00
6   6 2011   veg      0 dead 0.00
7   7 2011   veg      0 dead 0.00
8   8 2011   veg      0 flwr 0.00
9   9 2011   veg      0 flwr 0.00
10 10 2011   veg      0 flwr 0.00
11 11 2011  flwr      3 flwr 1.65
12 12 2011  flwr      1 flwr 0.55
13 13 2011  flwr     10 dead 5.50
14 14 2011  flwr      4 dead 2.20
15 15 2011  flwr      2 dead 1.10
```

Finally, order the stage classes and create the projection matrix. 

```R
trans01$stage <- ordered(trans01$stage, levels = stages[-1])
projection.matrix(trans01)    
       veg flwr
  veg  0.0  2.2
  flwr 0.3  0.4
```

You can also resample these transitions and create 100 bootstrap matrices

```R
x <- boot.transitions(trans01, 100)$lambda
quantile(x, c(.05,.95))
       5%       95% 
0.6046185 1.4914906 
```

### Note about expressions

The `vitalsens` function also requires vital rates in an expression vector, but without any additional R code in previous examples.
```R
vr <- list( s0=0.11 , s1=0.3, s2=0.4, f2=20 )
elm <- expression( 
0,  s1*f2, s2*f2,
s0, 0,     0,
0,  s1,    s2)

vitalsens(elm, vr)
   estimate sensitivity elasticity
s0     0.11  3.58568583  0.3804771
s1     0.30  1.31475147  0.3804771
s2     0.40  0.61952286  0.2390457
f2    20.00  0.01972127  0.3804771
```
You can still evaluate the expression, but use `sapply`

```R
matrix2(sapply(elm, eval, vr), stages)
     seed veg flwr
seed 0.00 6.0  8.0
veg  0.11 0.0  0.0
flwr 0.00 0.3  0.4
```