Hi Zeqiang - good to see you yesterday, and well done on your further progress. 

Here's a quick note of our final meeting, with some suggested actions below. I think the priorities for you now are: 

A) Critical reflection on results - give yourself some time to do this, both on understanding the models you're running and relating your results to the literature. You will also need to show how your results address your research questions. 

B) Go back to the literature review - at the moment I think you are still working from just a few references. You will need to expand that to more like 20-30 for this part of the dissertation to do well.  

Some general suggestions on the final write-up: 

1) Give yourself enough time to assemble the whole dissertation *and* to fill any gaps / further refine any bits of the results.

2) Make sure there's a clear flow through the dissertation from context, to research questions, to design (data, methods), to results and discussion. 

3) As above - when writing up, give yourself time to critically reflect on your results. This will involve both thinking about what your results *mean*, and how they *relate to other studies / literature*. So this will mean linking them back to your initial research questions, and to your literature review.  

4) Be transparent about the research design decisions you've taken (including when they derive from limitations in the data) and always justify your choices. Remember there's not always a 'correct answer' here, but rather decisions that are well justified vs not justified. 

Good luck! I look forward to reading the end result. 

All the best, 

Max

---

Specific suggestions: 

1/ Regression notation - you don't need the x's, so write (for example) 'b1VAR_it' not 'b1 x VAR_it' 

2/ Publication style tables - remember to do these!

3/ Year variables - these should be fitted as dummies 

4/ Area dummies - as we discussed, the reference category unit needs to be in your sample. For regressions with all areas python will make the decision for you. For the 'top 10 clusters' analysis, you will need to specify a reference category and omit that dummy from the regression. 

When interpreting your results, we also talked about how you could make sense of the areas dummies - think about e.g. relative proximity to London, and the dummies fall into three groups: those effectively part of 'mega-London', smaller cities nearby, and places in other regions (North West, South West).  

5/ Regressions for all areas vs top 10 clusters - you can justify the move to a smaller number of observations in terms of model fit. A better approach is to argue it through research design, e.g. if the tech industry is very clustered in a few locations across the UK, it's interesting to compare everywhere vs the clusters, since underlying conditions are likely to differ between the two groups.  

6/ OLS and GWR estimators - I would definitely show us OLS, Moran's I and GWR results. As I understand it, spatial autocorrelation is limited in your data as you use TTWAs as spatial units (you should explain why that is in your writeup). This means OLS does a good job overall. Nevertheless, you find some autocorrelation in a few locations, and this then justifies fitting GWR too. You should then think about what might be driving the differences in your results (e.g. coefficient size) and explain this in your writeup.    