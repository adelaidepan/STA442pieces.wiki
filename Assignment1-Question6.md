
```
> test.vm <- lm(VERBAL~MATH , data = sat)
> 
> summary(test.vm)

Call:
lm(formula = VERBAL ~ MATH, data = sat)

Residuals:
     Min       1Q   Median       3Q      Max 
-179.816  -45.389    0.229   51.760  203.708 

Coefficients:
             Estimate Std. Error t value Pr(>|t|)    
(Intercept) 398.41742   49.24189   8.091 5.85e-14 ***
MATH          0.30367    0.07542   4.026 8.06e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 70.58 on 198 degrees of freedom
Multiple R-squared:  0.07568,	Adjusted R-squared:  0.07101 
F-statistic: 16.21 on 1 and 198 DF,  p-value: 8.063e-05
```

```
> aov(test.vm)
Call:
   aov(formula = test.vm)

Terms:
                    MATH Residuals
Sum of Squares   80761.5  986351.0
Deg. of Freedom        1       198

Residual standard error: 70.58024
Estimated effects may be unbalanced
```

```
> anova(aov(test.vm))
Analysis of Variance Table

Response: VERBAL
           Df Sum Sq Mean Sq F value    Pr(>F)    
MATH        1  80762   80762  16.212 8.063e-05 ***
Residuals 198 986351    4982                      
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```


---

First state the null hypothesis:
![](http://mathurl.com/zu58hk9.png) which means ![](http://mathurl.com/jp3tvjd.png)

Check the difference in means before start testing to get a rough idea:

```
> mean(sat$VERBAL)-mean(sat$MATH)
[1] -53.875
```
The difference is -53.875, we might be able to reject ![](http://mathurl.com/gldce7o.png).

Now derive the difference between verbal and math:

```
sat$diff <- sat$VERBAL - sat$MATH
```

Check if the distribution of the difference is normal:

```
boxplot(sat$diff)
qqnorm(sat$diff)
qqline(sat$diff)
```

![](https://cloud.githubusercontent.com/assets/22381313/18790401/a3886934-817c-11e6-961b-faa614d96136.png)
![](https://cloud.githubusercontent.com/assets/22381313/18790444/c7085676-817c-11e6-80f8-56630a252d3b.png)

```
> t.test(sat$VERBAL, sat$MATH, mu=0, paired = T, alternative = "two.sided")

	Paired t-test

data:  sat$VERBAL and sat$MATH
t = -9.0483, df = 199, p-value < 2.2e-16
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -65.61634 -42.13366
sample estimates:
mean of the differences 
                -53.875 
```

In the paired t-test, the p-value is 2.2e-16, much smaller than than alpha, we reject ![](http://mathurl.com/gldce7o.png).

In other words, verbal and math SAT test are not equally difficult on average for this population of students, verbal test is more difficult and its average score is -53.785 less than math.

```
> summary(glm(GPA ~ VERBAL*MATH, data = sat))

Call:
glm(formula = GPA ~ VERBAL * MATH, data = sat)

Deviance Residuals: 
     Min        1Q    Median        3Q       Max  
-1.70361  -0.37563   0.03068   0.40966   1.22812  

Coefficients:
              Estimate Std. Error t value Pr(>|t|)
(Intercept) -1.194e+00  2.792e+00  -0.428    0.669
VERBAL       5.350e-03  4.687e-03   1.141    0.255
MATH         3.770e-03  4.284e-03   0.880    0.380
VERBAL:MATH -4.666e-06  7.137e-06  -0.654    0.514

(Dispersion parameter for gaussian family taken to be 0.3015686)

    Null deviance: 67.011  on 199  degrees of freedom
Residual deviance: 59.107  on 196  degrees of freedom
AIC: 333.78

Number of Fisher Scoring iterations: 2
```
