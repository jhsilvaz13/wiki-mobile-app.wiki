# Sprint 4 – Detailed Description
Here you can find a detailed description of what you have to deliver this sprint.
### Deliverable Description
1. If you haven’t done it yet, implement all the features from Sprint 2 and 3. If you have to change or improve any feature because of the feedback that you received in the oral exam, you should do it.

2. **[Max 10 points]** Propose and justify the value proposition of your app basing on your implemented features, implemented business  questions, proposed revenue  model, and collected data. (This is evaluated in the Wiki)

3. **[Max 40 points]** Design, implement and justify micro-optimization strategies within the app. For this you have to first evaluate the performance using the profiling tool before  the  micro-optimization  implementation,  then  implement  the  optimization, finally use the profiling tool again to test the modified features. (This is evaluated in the Wiki)

> ***“Since  you  have  to  show  the  implementation  of  micro  optimization,  you  have  to  show  your code and the results on the profiling   tool before implementing the micro-optimization,  then  you  have  to  show  also  snippets  of  code  for  the  implementation  and 
also the results of the profiling tool.“***

4. **[Max 80 points]** Implement X new features in your app. These features have to be different  from  already  implemented  features  in Sprint 2 and Sprint 3. (This  is evaluated during the Viva-voce)

**Note:** If you are a group of X, you should implement X in total; each of you must implement one.

- **[Max 20 points]** At least ONE of these new features must implement a multithreading/concurrency strategy per mobile app. This functionality  has  to exist in both platforms (This is evaluated during the Viva-voce)   

- **[Max 20  points]** At  least ONE of  these  new  features must  implement  a strategy for managing local storage per mobile app. This functionality has to exist in both platforms.(This is evaluated during the Viva-voce)

- **[Max 20  points]** At  least ONE of these new features must implement a caching per mobile app. In the case of a group of 5, this new feature could be only in one platform. (This is evaluated during the Viva-voce)

- **[Max 20 points]** Every  functionality  in  the  apps has  their  corresponding eventual  connectivity strategy implemented.(This  is  evaluated  during  the Viva-voce)

> ***“Groups of 3, you could merge a and b in a single feature, in this way only three new different features are implemented“***

5. **[Max 15 points]** Implement X views in total (these views have to be different from the ones implemented in Sprint 2).
a. If you are a group of X, you should implement X views  in  total; each of you must implement one.

> ***“ In total means that views in platform a + b = X“***

6. **[Max 20 points]** Implement X business questions(BQ). These questions are different from the BQs from Sprint 2 and Sprint 3.(This is evaluated during the Viva-voce)
a. If you are a group of X, you should implement X BQs in total; each of you must implement one.

> ***“Ideally your questions have to come from Sprint 1 definition deliverable; if you change them  you  have  to  keep  in  mind  that  per  each  type  of  question you  should  have the number of question asked in Sprint questions at the most.“***

7. List all the functionalities and design details that you implemented for this sprint, in the WIKI. If you do not do this, you are not enabled to present the oral exam and you are going to score 0 in the deliverable and Oral Exam. This includes:
- List  all  the  features  that  you  will  deliver in this sprint (including those that  you  already  had  in  Sprint  2,  You  should  differentiate  which  functionalities correspond to Sprint2 , which to sprint 3 and which to sprint 4).
- Specify what are your BQs for this sprint (You should differentiate which BQs correspond to Sprint 2, which to sprint 3 and which to sprint 4).
- Specify what is your eventual connectivity strategy(ies).
- Specify what is your local storage strategy(ies).
- Specify what is your multi-threading strategy(ies).
- Specify what is your caching strategy(ies)

# Solution

## 1. Value Proposition

## 2. Micro-optimization strategies

## 3. List of Funcionalities

Next we will list all the functionalities that we will deliver in this sprint, including those that we already had in Sprint 2 and Sprint 3.

### Features from Sprint 2

### Features from Sprint 3

### New Features

## Business Questions

Next we will specify what are our Business Questions for this sprint.

### Business Questions for Sprint 2 (cada uno debe tener 1)

**What percentage of sessions without failure navigate the application successfully during the last 7 days?**

Rationale: One of the most important metrics for evaluating the application's performance and user experience is the success rate of user sessions. By tracking the percentage of sessions that navigate the application without any failures, we can gain valuable insights into the overall reliability and stability of the application. This data enables us to identify potential issues or bottlenecks that may be hindering user interactions and take proactive measures to address them.

In order to answer this question, we will implement a robust event tracking system that captures user interactions and session data, enabling us to calculate the success rate of user sessions. Through **Crashlytics**, we will monitor and analyze user sessions to identify any failures or issues that may occur during navigation. On this case we have the following graph. On this we see that the percentage of sessions without failure navigate the application successfully on April 26th was 18.18%, thats means that 18.18% of the users navigate the application without any failure on that day. Our objective is to increase this percentage the maximum possible during the next days.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/b83afe5e-01d3-400d-98f6-e301e09d7011)

### Business Questions for Sprint 3 (cada uno debe tener 1)

### Type 2:

**Which view between Map and Home is most preferred by users to search restaurants?**

Rationale: So as you see our application has two main views, the Home and the Map. The Home view displays a list of restaurants with their respective offers, while the Map view shows the location of each restaurant on a map. By analyzing user interactions with these two views, we can gain valuable insights into user preferences and behaviors, enabling us to optimize the user experience and prioritize feature development based on user interests. 

Basically, we want to know which view is most preferred by users to search for restaurants. Both views show the total restaurants available in the app, but the way they are displayed is different. Here we can now is user like to search resaturants according some parametres as categories, rating or if they prefer to see the location of the restaurants on the map and then decide which one to visit, for example the nearest one.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/cafdd74a-72e4-49bb-8568-d7a1dde0d4d3)

### Business Questions for Sprint 4 (cada uno debe tener 1)

## Eventual Connectivity Strategy

## Local Storage Strategy

## Multi-threading Strategy

## Caching Strategy


## 4. Ethics Video

Following is the link to the video that we have prepared for the Ethics part of the project.

[Video Ethics](https://youtu.be/DcqevsdBzNI)
