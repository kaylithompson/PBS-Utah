# PBS Utah Individual Project
Author: Kayli Thompson

## Business Problem 
After the loss of federal funding for public media in 2025, PBS Utah has been operating with a $2 million hole in the budget per year. PBS Utah is cognizant that a large portion of remaining funding comes from major donors and wants to optimize major donor identification to try to fill in some of this gap created by the recission of federal funding.

## Project Objective

This project aims to provide a method of identifying new major donors for the coming calendar year to help address some of this gap. For purposes of this project, new major donors are defined as individuals who give $1.2k+ in a given year but gave less than $1.2k in the previous year.

## Solution to Business Problem

My group experimented with a variety of supervised models to try to predict probability of a constituent becoming a new major donor in the next year, as well as k-means clustering (unsupervised) to understand characteristics of different segments of the constituents.

We ended up using 2 XGBoost models - 1 that predicted the probability of someone becoming a new major donor, and 1 that calculated their expected donation amount if they were to hit the major donor threshold. 

The final output of the model is a csv file that includes the top constituents identified as potential major donors for the next year. It is sorted by their expected giving amount (probability of becoming a major donor multiplied by their expected giving amount if they were to become a major donor). It also includes their engagement profile and a recommended reach out strategy based on their cluster.

The file includes all constituents with at least a 1/200 probability of becoming a major donor in the next year.

## Contribution to Project

I independently ran an EDA on the synthetic data.

I then ran and compared the following models' performance, eventually settling on XGBoost for both models:

| Stage | Task | Models compared | Type |
| --- | --- | --- | --- |
| 1 | Will they give $1,200 or more next year? (yes/no) | Penalized logistic regression (glmnet, fixed penalty) | Supervised |
|  |  | Elastic net logistic regression (glmnet, tuned) | Supervised |
|  |  | XGBoost (gradient-boosted trees, tuned) | Supervised |
| 2 | Which gift-size band, among likely donors? | Multinomial regression (nnet) | Supervised |
|  |  | Multiclass XGBoost (tuned) | Supervised |

I also drafted the final presentation and coordinated with my team member on combining both of our findings and files into one cohesive approach.

## Business Value

Given this project was conducted with synthetic data, we cannot estimate a dollar amount increase in donations for PBS Utah. Rather, this project has presented a method and a model that PBS Utah can use with their actual donor data to ensure they are prioritizing soliciting the most likely constituents to become a new major donor in the next year.

## Difficulties Encountered

A major difficulty with this project was that we were only provided access to synthetic data. While we were still able to run analysis on this data, we had to be very careful in framing how we presented our findings to the business sponsors. We were not able to safely apply our findings on the data to the actual PBS Utah donors. Instead, we needed to focus more on communicating our method and recommended next steps to PBS Utah rather than identifying true insights/trends in their data or estimating that they could obtain ***x*** amount of new major donors based on our model.

## Lessons Learned

The major takeaways I have from the project are soft skills more than hard skills. I have a greater appreciation for how important it is to understand the true issue from the business sponsor's perspective and what an ideal solution to them would look like. I learned to be more meticulous during requirements gathering and to thoroughly examine the data and have a list of "must answer" questions. 

I learned to have more patience for the somewhat iterative process that may go into an analytics project. After several rounds of model/presentation revisions and feedback from our faculty advisors, we were finally able to get our deliverables to a point that could be a viable benefit to the business sponsor. 

Finally, I gained greater confidence in presenting to an audience as a part of this project. I typically despise public speaking, but after many rounds of practicing and ensuring I knew all the major points we needed to cover, I was able to more confidently present our findings to the sponsor without any notes.

Overall, this project was difficult but achievable and a valuable experience.

