# Overall priorities

1. refine the research question(s), going back into the literature to do this. 

2. keep working with the data, and build a workflow that gets the data in shape to start exploring your research questions. 

I've made some more detailed comments below. 


# Research question 

it looks as if it will be challenging to identify moving firms in the data based on past address info. Let me know if you can find any way around that. 
But assuming it's not an option, I'd encourage you to look at entry/exit patterns across clusters - that is, dynamics or 'churn' of firms. This will mean going back into the **literature** a bit help to identify a research question or questions. For example you could ask questions like: 

* What are the differences in dynamism across tech clusters in the UK? 

* What are the tech clusters with the best survival rates for firms?

* What are the linkages, if any, between firm churn / survival / cluster outcomes? (e.g. size, firm performance)

根据过去的地址信息在数据中识别搬家公司似乎具有挑战性。 如果您能找到任何解决方法，请告诉我。 
但假设这不是一种选择，我鼓励您看看跨越集群的进入/退出模式 - 即公司的动态或“流动”。 
这将意味着回到文献中有助于确定一个或多个研究问题。 例如，您可以提出以下问题：

- 英国各科技集群的活力有何不同？
- 企业存活率最高的技术集群是什么？
- 如果有的话，公司流失/生存/集群结果之间有什么联系？ （例如规模、公司业绩） 

Some initial references that might be useful are below. You'll need to find more through your own searches: 

* [specifically about tech industries, overview paper] Kerr, William R., and Frederic Robert-Nicoud. 2020. "Tech Clusters." Journal of Economic Perspectives, 34 (3): 50-76. https://www.aeaweb.org/articles?id=10.1257/jep.34.3.50 

* [clusters in general, overview paper] Frenken, K., Cefis, E., & Stam, E. (2015). Industrial Dynamics and Clusters: A Survey. Regional Studies, 49(1), 10-27. doi:10.1080/00343404.2014.904505

* [more about urban economies in general; more technical paper] Combes, P.-P., Duranton, G., Gobillon, L., Puga, D. and Roux, S. (2012), The Productivity Advantages of Large Cities: Distinguishing Agglomeration From Firm Selection. Econometrica, 80: 2543-2594. https://doi.org/10.3982/ECTA8442  

# Locations

given your research interests it makes sense to look at the whole of the UK / all of your data. Depending on the size distribution, you could then focus on e.g. the largest 10 clusters to make the analysis faster. We can discuss further once you've done some exploratory work. 

# Literature review

per our last meeting, you should start building references (using zotero, endnote or similar) and do a first draft of the literature review. This can be just a set of bullet points if you are short of time; you'll need to come back to it before August in any case. 


# For our next meeting

A/ Please book a slot for our third meeting on **15/16 June**, 2-4pm UK time, using https://maxnathan.youcanbook.me. 

B/ Lit review - as above, do a first draft of your lit review section. 

C/ Research question - using the lit review, generate some revised research questions. 

D/ Exploratory data analysis - as above, code a workflow that reads in and transforms your data so you can implement some first descriptive analyses. Then try to implement as much as you can of the following: 

* A map of tech industry clusters by location quotients [i.e. the spatial distribution of LQS across e.g. local authorities or MSOAs for the set of tech industry SICs you are using]

* A map of tech industry clusters by DB-Scan or similar [again using the tech industry **SICs**]

As we discussed, you have different quality location info in **OC1-3**, so I would try implementing the maps for each of the samples and see how they compare for the same clustering method. This would mean generating 6 maps, one for each clustering method across the three samples. 

Once we see what the distribution of activity looks like, we can then turn to the firm dynamics in the clusters we think are most important. 

Please send anything you want me to look at to me **by 9 June** if possible. No worries if it's later, but I'll have less time to think about it before the meeting. 
