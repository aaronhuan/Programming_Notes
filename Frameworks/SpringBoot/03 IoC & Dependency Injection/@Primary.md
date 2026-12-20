---
type: code
---
Instead of specifying using @Qualifier
you can specify that out of multiple implementation THIS component specifically is the primary implementation to use

Which means you do not have to use @Qualifier annotation during injection 
because we know who the primary annotation is pointing at 

one caveat:
When using @primary, you can ONLY mark ONE as primary for multiple implementation


will result in this error
```
Unsatisfied dependency expressed through constructor parameter 0:
No qualifying bean of type 'com.luv2code.springcoredemo.com.common.Coach' available
more than one 'primary' bean found among candidates
[baseballCoach, cricketCoach, tennisCoach, trackCoach]
```

When mixing primary and qualifier @Qualifier has higher priority
![[Pasted image 20261220104806.png]]

In general, recommend using @Qualifier 
- more specific
- high priority


---
**Prev:** [[@Qualifier]] · **Up:** [[SpringBoot Overview]] · **Next:** [[@Bean and @Configuration]]
**Related:** [[@Autowired]] · [[@Qualifier]]
