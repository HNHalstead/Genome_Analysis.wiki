# Results and Discussion

<br>

DEseq2 allows for the visualization of the final results, but also shows statistics in regards to the significance of a gene (Love, 2014). The graphs below are great to visualize the overall results, but looking at the individual sorted tables is still important as that's where we see the actual genes. The statistics that were focused on were the adjusted p-value and the normalized log count of reads of a particular gene. The 
adjusted p-value shows the significance of change between two genes while taking into consideration the body of comparisons that are taking place at the same time. This allowed genes to be ranked by significance. It is also important to note the log fold changes as they indicate if a gene had higher reads in the serum or in the BHI medium. If a drug were to used against these bacteria instead of vancomyacin, it would be more beneficial to have it interact with a gene that:  
  1. Is transcribed at a significantly higher frequency in serum to show that is it necessary in less enriched environments.  
  2. Targets a pathway that will not interact with human metabolic pathways.  
  3. Targets part of one of _E. faecium_'s metabolic pathways that vancomyacin does not target as the bacteria already has a "work-around" that let's it still survive in the presence of vancomyacin.  



<br>

```
resLFC1 <- lfcShrink(dds, coef="condition_t1_vs_control", type="apeglm")
```
resLFC1 will give a result table of log fold changes (LFC) of T(treatment) over C (control). Here a positive LFC means T has higher counts than C. A negative LFC means T has lower counts than C.  
![image](https://user-images.githubusercontent.com/47102761/58279097-c9c55100-7d9d-11e9-8360-fe14b70af1e2.png)
