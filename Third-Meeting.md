Hi Zeqiang,

it was good to catch up on Tuesday, and thanks again for sharing the EDA results; you're making good progress! 

As usual, here's a quick note of our meeting and some suggested actions for you next time in mid-July. There's quite a lot below, so see how you get on - you may not have time to try all of it. You should aim to have at least some regression results for us to look at. 

As we discussed, if you have further questions / hit problems between now and our next meeting, feel free to email me. 

All the best, 

Max


----


Actions for next time: 

A/ Research question and design: 
as we discussed, it seems unlikely that you'll be able to identify firms that are movers in the OC data. 
So I would suggest shifting focus to look at 'tech cluster dynamics', especially entry / exit / churn patterns. 
As we discussed, if very few of the firms in your data have exited, then you'll want to focus on entry patterns.  
Based on some of the literature I suggested last time, have a think about research questions. 
I suggested some of these in my email from our May meeting. 

  
B/ Measuring dynamics - to recap our discussion: 

* Entry rate for tech cluster i, year t = firms incorporated_t / all firms_it 
* Exit rate = firms dissolved_t / all firms_it 
* Churn rate = (firms incorporated - firms dissolved)_t / all firms_it 

You could also try fitting these in first differences, e.g. change in entry / exit / churn between t and t-1. 


C/ Exploratory data analysis - well done on your progress with this. You should finish up the maps you're already working on, and try building some new ones using the dynamics variables above. You can then park this and move on to regression analysis. For the tech industry LQ, I would do it roughly like this: 

* In your firm-level data, make a variable =1 for all firms, then make a dummy that =1 when a firm has *any one* of the tech industry SICs, 0 otherwise. That is, you treat ‘tech’ as a single industry bloc. Save/keep this as dataframe A 
* Aggregate it to UK / GB level. You should then have a national count of all firms and a count of tech firms. Then make the national share of tech firms. Save/keep this as dataframe B
* Go back to A. Aggregate your data to your chosen area level.  
* Join B to A. Make the LQ for each area.  


D/ Regression analysis - I would suggest trying two things to start. Again, for cluster i, year t: 

Dynamics_variable_it = F(#firms_it-n, industry mix_it-n, X_it-n, location_i, year_t) (1) 
Firm_performance_it = F(#firms_it-n, dynamics_it-n industry mix_it-n, X_it-n, location_i, year_t) (2) 

Notes on this: 

* Ideally, I would run regressions for clusters based on administrative units (as you already did with regions/local authorities) and data-driven clusters, built with e.g. DB-Scan. 
* I would estimate these equations in OLS with clustered standard errors, then think about an estimator that's more spatially sensitive, e.g. GWR or something else you think suitable. 
* I'd lag the right hand side of your regressions. Try n = 1. 
* You could measure industry mix in terms of term industry share of firms, tech industry LQ or Herfindahl Index 
* How you set location depends on how you are building clusters. If you are using local authorities as your spatial units, you could fit regional location dummies and/or straight-line distance to London. If you are building them in a more data-driven way using e.g. DB-scan, you could just try distance to London. 
* X is a control vector of area characteristics. Your lit review will help you think about what should go in here. If you are defining clusters using administrative units like local authorities, you should be able to download control data from e.g. nomisweb.co.uk. If you are defining clusters using DB-Scan, I would not fit a controls vector because it will be hard to implement.  


E/ Please book a slot for our next meeting on 13/14 July, 2-4pm UK time, using https://maxnathan.youcanbook.me. 

Please send anything you want me to look at to me *by 7 July* if possible. No worries if it's later, but I'll have less time to think about it before the meeting. 


--- 

# Before meetings

- weekly report (Fri) -> for improving my self-control
- this report will contain: what I have done this week? what I plan to do in the next week?

# Work to present

lit review x 5
map x 3

# Deadline settings

