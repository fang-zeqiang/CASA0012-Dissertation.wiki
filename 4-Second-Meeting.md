# Overall priorities

1. refine the research question(s), going back into the literature to do this. 

2. keep working with the data, and build a workflow that gets the data in shape to start exploring your research questions. 

I've made some more detailed comments below. 

1. 细化研究问题，回到文献中来做这件事。

2. 继续处理数据，并构建一个使数据成形的工作流程，以开始探索您的研究问题。

我在下面做了一些更详细的评论。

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
一些可能有用的初始参考如下。 您需要通过自己的搜索找到更多信息：

* [specifically about tech industries, overview paper] Kerr, William R., and Frederic Robert-Nicoud. 2020. "Tech Clusters." Journal of Economic Perspectives, 34 (3): 50-76. https://www.aeaweb.org/articles?id=10.1257/jep.34.3.50 

* [clusters in general, overview paper] Frenken, K., Cefis, E., & Stam, E. (2015). Industrial Dynamics and Clusters: A Survey. Regional Studies, 49(1), 10-27. doi:10.1080/00343404.2014.904505

* [more about urban economies in general; more technical paper] Combes, P.-P., Duranton, G., Gobillon, L., Puga, D. and Roux, S. (2012), The Productivity Advantages of Large Cities: Distinguishing Agglomeration From Firm Selection. Econometrica, 80: 2543-2594. https://doi.org/10.3982/ECTA8442  

# Locations

given your research interests it makes sense to look at the whole of the UK / all of your data. Depending on the size distribution, you could then focus on e.g. the largest 10 clusters to make the analysis faster. We can discuss further once you've done some exploratory work. 

鉴于您的研究兴趣，查看整个英国/您的所有数据是有意义的。根据尺寸分布，您可以专注于例如最大的10个集群，使分析更快。一旦你完成了一些探索性工作，我们可以进一步讨论。

# Literature review

per our last meeting, you should start building references (using zotero, endnote or similar) and do a first draft of the literature review. This can be just a set of bullet points if you are short of time; you'll need to come back to it before August in any case. 

根据我们上次会议，您应该开始构建参考文献（使用 zotero、尾注或类似工具）并完成文献综述的初稿。 如果时间不够，这可以只是一组要点； 无论如何，你都需要在八月之前回来。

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

A/ 请使用 https://maxnathan.youcanbook.me 为我们在 **6 月 15 日/16 日**，英国时间下午 2 点至 4 点的第三次会议预订一个时段。

B/ Lit review - 如上所述，做你的lit review部分的初稿。

C/ 研究问题 - 使用 lit 评论，生成一些修改后的研究问题。

D/ 探索性数据分析 - 如上所述，编写一个读入和转换数据的工作流程，以便您可以实施一些初步的描述性分析。然后尝试尽可能多地实现以下内容：

* 按区位商数划分的科技产业集群图 [即LQS 的空间分布，例如您正在使用的一组科技行业 SIC 的地方当局或 MSOA]

* 由 DB-Scan 或类似工具绘制的科技产业集群图 [再次使用科技行业 **SIC**]

正如我们所讨论的，您在 **OC1-3** 中拥有不同质量的位置信息，因此我会尝试为每个样本实施地图，并查看它们如何比较相同的聚类方法。这将意味着生成 6 个地图，一个用于跨越三个样本的每个聚类方法。

一旦我们看到活动的分布情况，我们就可以转向我们认为最重要的集群中的公司动态。

如果可能，请在 **6 月 9 日**之前将您想让我看的任何内容发送给我。晚一点也不用担心，但我会在开会前有更少的时间来考虑它。