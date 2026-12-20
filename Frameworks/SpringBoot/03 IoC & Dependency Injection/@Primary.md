---
type: code
---
Instead of specifying using @Qualifier
you can specify that out of multiple implementation THIS component specifically is the primary implementation to use

Which means you do not have to use @Qualifer annotation during injection 
beause we know who the primary annotation is pointing at 

one cavaet:
When using @primary, you can ONLY mark ONE as primary for multiple implementation


will result in this error
```
Unsatisfied dependency expressed through constructor parameter 0:
No qualifying bean of type 'com.luv2code.springcoredemo.com.common.Coach' available
more than one 'primary' bean found among candidates
[baseballCoach, cricketCoach, tennisCoach, trackCoach]
```

When mixing primary and qualifier @Qualifer has high priority
![[Pasted image 20261220104806.png]]

In general, reccommend using @Qualifier 
- more specific
- high priority


---
**Prev:** [[@Qualifier]] · **Up:** [[SpringBoot Overview]] · **Next:** [[@Bean and @Configuration]]
**Related:** [[@Autowired]] · [[@Qualifier]]
