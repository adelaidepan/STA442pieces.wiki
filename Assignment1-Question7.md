####b(i) 
critical value at \alpha = 0.05 for n = 25.

```
> qchisq(0.95,24)
[1] 36.41503
```

####(ii)

test statistics and p-value = 0.017
```
> (25-1)*6.82/4
[1] 40.92
> pchisq(40.92,24)
[1] 0.9830033
> 1-pchisq(40.92,24)
[1] 0.01699673
```
p-value < 0.05, reject null hypothesis.



####(iii)

true variance = 5

![](http://mathurl.com/hxgftn7.png)

![](http://mathurl.com/hslp592.png)

![](http://mathurl.com/jbtmbfx.png)
```
> #power
> 1-pchisq( qchisq(0.95,24)*4/5, 24)
[1] 0.2152017
```

```
> n <-24
> power <- 1-pchisq( qchisq(0.95,24)*4/5, 24)
> while(power<0.8)
+ {
+     n <- n+1
+     power <- 1-pchisq( qchisq(0.95,(n-1))*4/5, (n-1))
+ }
> n
[1] 245
> 1-pchisq( qchisq(0.95,244)*4/5, 244)
[1] 0.801211
```