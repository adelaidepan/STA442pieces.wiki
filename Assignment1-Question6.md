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