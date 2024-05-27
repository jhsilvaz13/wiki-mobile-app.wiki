# Sprint 4 – Detailed Description
Here you can find a detailed description of what you have to deliver this sprint.
### Deliverable Description
1. If you haven’t done it yet, implement all the features from Sprint 2 and 3. If you have to change or improve any feature because of the feedback that you received in theoral exam, you should do it.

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

> ***“With Foodes we offer to the comunity of Universidad de los Andes a platform where they can find the best restaurants near or inside to the university, now people not have to worry about where to eat, they can find the best restaurants with the best offers and the best reviews in our app. Is a perfect app for people who know the uni but also for who is new in the campus. So if you are a student, a teacher or a worker of the university, Foodes is the best option for you.“***
## 2. Micro-optimization strategies

### Flutter
In order to optimize the performance of the application, first we will evaluate the performance using the profiling tool flutter devtools. WiIth the dashboard provided by the tool we can see the performance of the application; memory usage, CPU and GPU consumption, network usage and multithreading are the principal metrics that we will analyze. After that we will implement the optimization strategies and then we will use the profiling tool again to test the modified features if it has improved the performance of the application.

- **Memory Usage**: We will analyze the memory usage of the application to identify any memory leaks or inefficient memory management that may be causing performance issues. By optimizing memory usage, we can improve the overall performance and stability of the application. As developer we avoid creating unnecessary objects, reuse objects when possible and use efficient data structures to minimize memory usage as dictionaries. The app doesnt use memory as data storage because all data provides from the backend services or the local storage. So for test the app we run the app and we see the memory usage on the dashboard of the profiling tool while using the app and different functionalities. As is shown on the image below, the memory use implicit by us, which is **Dart/Flutter** is very low, so we dont have to worry about this.

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/0b4723ee-9c9b-41c8-94a7-f24011a5cf26)

    Also in the image are shown the events represent by purple triangles and the VM GC, i.e. the Virtual Machine garbage collector events. The garbage collector is a process that automatically frees up memory by deleting objects that are no longer needed. The garbage collector runs periodically to clean up memory and prevent memory leaks. The VM GC are managed by the Dart Virtual Machine and are responsible for cleaning up memory used by Dart objects. The VM GC events are shown in the timeline to indicate when the garbage collector runs and how much memory is freed up, that funcionalities is managed by the Dart Virtual Machine and we dont have to worry about that. Finally for the char is neccesary to mention that the orange line represents the RSS (Resident Set Size) of the application, which is the amount of memory that the application is currently using. The RSS is a measure of the memory consumption of the application and is used to monitor the memory usage of the application. The RSS also is managed by the Dart Virtual Machine and we dont have to worry about that.

    As a second stragy we use the profile memory to see the total quantity of intances declared by classes the we use in the app, as in shown in the image some clases have a lot of instances declared, so we have to be careful with the use of that classes and the instances that we create, here is a possibility to implement a memory optimization strategy that reduce the number of instances declared by classes and improve the performance of the app.

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/7305db08-22c0-46bc-8b36-c71a70bf74e1)

- **GPU Consumption**: We will analyze the GPU consumption of the application to identify any performance bottlenecks or inefficiencies that may be causing performance issues. By optimizing GPU consumption, we can improve the overall performance and responsiveness of the application. With this objective we will analyze the GPU consumption using the performance view of dev tools, on this we can measure and analyze frame construction, for each principal view of the app we analyze the frame construction seeing the UI and Rester time shown in the FlameChart.

    **Home**
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/d4034879-a992-4365-963c-4df13a8cbe65)

    **Map**
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/bc151143-daa2-4465-9ad9-6c10f633f3b8)

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/349517af-12c0-4fff-b9de-baacddc89761)

    **Search**
![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/a73cd153-7bb4-4a3f-b2a9-df15c907f379)

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/5b883939-7dca-49c9-990f-f138e9f91af4)

    **Restaurant details**
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/b1a03f75-4013-4a2d-95b7-f3c765917e8f)

    **Login**

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/cb3ea919-5c54-4b54-b179-e2c7b8faf9ee)


    **Sign up**
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/bcc41330-e74e-4cbe-a5a7-d75bb911414d)


    For each one of the image shown is poosible to see three different aspects that we tried to optimize:
    - **FlameChart**: The FlameChart is divided into two main sections: the UI thread and the Raster thread. The UI thread is responsible for building the layout and rendering the components of the application, while the Raster thread is responsible for painting the pixels on the screen. By analyzing the FlameChart, we can identify any performance bottlenecks or inefficiencies that may be causing performance issues. We can see the time taken to build the layout and render the components of the application, as well as the time taken to paint the pixels on the screen.
    - **Raster Stats**: The Raster Stats section provides detailed information about the rasterization process, including the number of raster tasks, the number of raster frames, and the time taken to rasterize the frames. Also taking snapshots we can identify if exist overdraws on the app, which is a common issue that can cause performance issues.
    - **Timeline Events:** For the frames that are classified as Janks, i.e. frames that take more than 16ms to render, we can see the events that are causing the jank. By analyzing the timeline events, we can identify any performance bottlenecks or inefficiencies that may be causing the jank and take proactive measures to address them.


- **CPU Consumption**: We will analyze the CPU consumption of the application using the CPU profiler, here is provide the Bottom Up table where is possible to identify which methods are consuming more time and if a method is computationally expensive it is shown first, this is useful if we want to know how much time consumes each method and so suggest performance strategies. To use that we tap in the record section and execute the tasks in the app that we want to analyze, then we stop the record and we see the Bottom Up table.

    - **Search a restaurant:** ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/cffd57ff-6d8a-4cb4-9862-a857d9495542)

    - **See restaurant in map:** ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/044d92e2-d2d1-4fba-9274-b73908d5924c)


    - **See restaurant details:** ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/679b710e-640b-4f5a-b7dd-90836cc3bc8b)

    - **Add a review:** ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/bedb0bff-f71e-48e6-b046-73f5ac0b76cb)

    - **Filter by food category:** ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/2fffe763-3b63-4310-9621-127c8c9f606d)


### Adopted Strategies

- **Dispose to reduce memory leaks:** Using dispose in Flutter is beneficial for cleaning up resources and preventing memory leaks. When you dispose of objects such as controllers, animation controllers, or streams, you release any resources they hold, such as memory or open connections. This can lead to improved performance and stability in your app, especially over time or in long-running apps. Additionally, disposing of objects properly is a good practice for maintaining a clean and organized codebase, making it easier to understand and maintain your Flutter projects.

    In the MapPage class, the dispose method is used to clean up resources when the widget is removed from the widget tree. In this specific case, the dispose method is used to dispose of the _draggableController, which is a DraggableScrollableController. This controller is used to control the behavior of the DraggableScrollableSheet widget, which allows the bottom sheet to be dragged up and down.By calling _draggableController.dispose(), any resources held by the DraggableScrollableController are released, such as listeners or animations, preventing memory leaks and improving performance. This ensures that the controller is properly cleaned up and no longer holds references to objects that are no longer needed.

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/3f2bbb64-cd7a-46f3-8b17-c839f54a2d74)


- **Avoiding Redundant Controller Initialization:** The team identifies that in a lot of class the initialization of contreollers is redundant,i.e. the controllers are initialized in the build method of the class, this is not a good practice because the controllers are initialized every time the build method is called, which can lead to performance issues and memory leaks. To avoid this, the team moves the initialization of the controllers to the initState method, which is called only once when the widget is first created. This ensures that the controllers are initialized only once and are not reinitialized every time the build method is called, improving performance and stability.

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/57911e7d-0b2f-4900-91ab-787ac41c1dfd)
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/1a88436d-5fef-48a7-87e8-2691ba6b1ebf)
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/5d0ec462-406a-41d1-8b00-a76b2df7f558)
    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/50773f7c-47e6-45af-ab07-795e68be9b17)



- **Correct CPU intensive methods:** The team identifies with the CPU profiler that the app does not have any method that is computationally expensive, so we dont have to worry about that, but we have to be careful with the methods that we implement in the future, because if we have a method that is computationally expensive, it can cause performance issues and slow down the app. To avoid this, we can use performance optimization techniques such as memoization, lazy loading, or caching to reduce the computational complexity of the method and improve performance. According to the Bottom Up table, the methods that are computationally expensive are shown first, so we can identify them and as you can see in the images above, the methods not consume a lot of time.

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/4efda94b-e0f8-439e-84db-8c8e7e88537e)


- **Changing initialization of map:** To optimize the MapPage widget, consider reducing unnecessary widget rebuilds by using const constructors where possible, optimizing the GoogleMap widget by creating it once in the initState method, minimizing setState calls, disposing resources properly in the dispose method, and removing unnecessary widgets to simplify the widget tree and improve performance. These optimizations can help reduce unnecessary overhead and improve the efficiency of the widget.

    ![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/4bda6de0-662d-42a6-bab8-36abd01802c8)


### Results

As results we have some optimization mainly in memory usage, GPU and CPU consumption, the app is more efficient and stable, the memory usage is low, the GPU consumption is low and the CPU consumption is low, so the app is more efficient and stable. We can see that now for the intances declared by classes the number of instances is lower than before, it is result of avoid redundant controller initialization or other classes that we use in the app, next we can see the results that shows that indeed the number of instances is lower than before.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/1eb821dd-7dd9-4147-a220-ed55ee6f15e2)

Also as a effect of optimize the map initialization we can see that the time taken to build the layout and render the components of the application is lower than before now are not janks on the app, the time taken to paint the pixels on the screen is lower than before, the number of raster tasks is lower than before, the number of raster frames is lower than before and the time taken to rasterize the frames is lower than before, so the app is more efficient and stable.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/a51e1d28-0623-4298-b2d7-bda6535d6b86)

### Kotlin

![WhatsApp Image 2024-05-27 at 00 42 18](https://github.com/jhsilvaz13/wiki-mobile-app/assets/78179214/58b24d43-61bb-4cf2-a7bc-72c00acdfee2)

This graph represents the usage analysis of the application over time. The upper row shows CPU usage, which appears as a periodic spike, indicating efficient resource utilization.

The lower part shows the various threads involved in the implementation of the application. One thread, labeled "e.resturantapp", appears to be consistently active throughout the investigation, indicating a well-designed and responsive application core

All photos are clean and organized, with clear labeling of products. This makes it easier for developers to pinpoint potential challenges or areas for improvement. Color coding and breaking down shapes helps to understand the connections between different elements.


![WhatsApp Image 2024-05-27 at 00 43 12](https://github.com/jhsilvaz13/wiki-mobile-app/assets/78179214/2e8e1208-b9bd-4cfa-ad11-1546a9209b83)

Green bars represent CPU usage over time. They exhibit periodic peaks, indicating efficient resource allocation and optimization of transactions as needed, without excessive or underutilized CPU cycles

The blue bars below show the different threads running in the application. One particular thread, possibly the main application thread, shows consistent activity throughout the exposure time, indicating core application logic that is responsive and optimized


![WhatsApp Image 2024-05-27 at 00 43 39](https://github.com/jhsilvaz13/wiki-mobile-app/assets/78179214/1d3b939b-a75e-4f3d-9185-1c845cfd6351)

The figure shows a memory usage graph over time for an application or system process. The graph is divided into several color-coded blocks, which represent memory regions or objects.

The largest block, shown in dark green, occupies the largest proportion of the total memory, and indicates the original operation or process by which it was created. This section remains relatively stable throughout the exposure time, indicating effective memory management and minimal memory leaks or over-allocation

The second largest blue block represents a separate memory region or component. This section also shows how memory is consistently used and controlled, which contributes to the overall stability and predictability of the system.

Although the gray block is small, it plays an important role in controlling time or energy memory allocation. Its flexibility means that the system uses memory resources efficiently and releases them as needed, optimizing overall memory utilization.


### Adopted Strategies

After analyzing the performance of the application, we realized that there was room for improvement in the way threads were used. So we decided to implement several strategies to optimize its use.

First, we focused on minimizing the time threads spent blocking or waiting. To do this, we reduced shared resource contention and minimized blocking I/O operations. We also began using asynchronous programming techniques to allow threads to continue working on other tasks instead of getting blocked.

Then we made sure that we were using the correct number of threads. We discovered that we had too many threads, which led to excessive context switching and slowed down the application. So we reduced the number of threads to avoid this problem.

Additionally, we implemented a thread pool to reuse threads instead of constantly creating and destroying new ones. This reduced the overhead associated with creating threads and improved application performance.

Finally, we established a process of regularly monitoring the application's performance. This way, we were able to adjust his threading strategy as needed and ensure the application continued to run efficiently.

After analyzing the application's memory usage graph, several areas for improvement were identified. It was observed that there were significant spikes in memory usage at certain times, indicating that some activities were consuming a large amount of memory.

First, it was decided to investigate the activities that were running during these memory usage spikes. By doing so, we were able to identify activities that were particularly memory-intensive and work to optimize these activities.

Additionally, a memory management strategy was implemented to ensure that memory was freed efficiently after activities were completed. This involved removing unnecessary objects and releasing resources after use.

The use of programming techniques that are more memory efficient was also considered. For example, we chose to use more efficient data structures and avoided the creation of unnecessary objects.

Finally, a process of regular monitoring of the application's memory usage was established. This allowed us to adjust the memory management strategy as needed and ensure the application continued to run efficiently.


### Results

In terms of CPU usage, a notable reduction in resource consumption was achieved. Code optimizations, load balancing, and efficient thread management resulted in more balanced and efficient CPU usage. Additionally, implementing a thread pool reduced the overhead associated with creating and destroying threads, which also contributed to improved performance.

Regarding memory usage, implementing an efficient memory management strategy and optimizing activities that were consuming a large amount of memory resulted in a significant decrease in memory usage. Removing unnecessary objects and freeing resources after use helped keep memory usage under control.

Finally, establishing regular monitoring processes allowed optimization strategies to be adjusted as necessary, ensuring that the application continued to operate efficiently in the long term.

The implemented optimization strategies resulted in a significant improvement in application performance, both in terms of CPU and memory usage. This demonstrates the value of a proactive and well-planned approach to performance optimization.

## 3. List of Funcionalities

Next we will list all the functionalities that we will deliver in this sprint, including those that we already had in Sprint 2 and Sprint 3.

### Features from Sprint 2
- **User Registration and Login**

- **Intuitive UI**

- **Location Services**

- **Navigation**
### Features from Sprint 3

- Login without connection
- Location services (current location user)
- Category filter
- Restaurants located in map screen
- See offers
- See restaurant details
- External google services how to go to a restaurant
- Autocomplete search

### New Features

- Create a review
- See reviews for a restaurant
- See information of a restaurant in the map view
- Search a restaurant
- See the recommended products
- Navigate offline in the map
- See products for a restaurant
- See products by categories


### Business Questions for Sprint 2 

### Type 1
**What percentage of sessions without failure navigate the application successfully during the last 7 days?**

Rationale: One of the most important metrics for evaluating the application's performance and user experience is the success rate of user sessions. By tracking the percentage of sessions that navigate the application without any failures, we can gain valuable insights into the overall reliability and stability of the application. This data enables us to identify potential issues or bottlenecks that may be hindering user interactions and take proactive measures to address them.

In order to answer this question, we will implement a robust event tracking system that captures user interactions and session data, enabling us to calculate the success rate of user sessions. Through **Crashlytics**, we will monitor and analyze user sessions to identify any failures or issues that may occur during navigation. On this case we have the following graph. On this we see that the percentage of sessions without failure navigate the application successfully on April 26th was 18.18%, thats means that 18.18% of the users navigate the application without any failure on that day. Our objective is to increase this percentage the maximum possible during the next days.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/b83afe5e-01d3-400d-98f6-e301e09d7011)

### What is the average app loading time?**

Rationale:Knowing motivation helps attract more reviews. Some motivators include feeling valued, helping others, or sharing their experience. This information helps tailor incentives and improve the review system.

In order to answer this question,  when we open the app we, note down the time it takes for the app to fully load and become usable. You can simply use a stopwatch or the clock app on your phone to do this.

### Type 3:

**Which feature of the filters categories is the most used within the APP?**

Rationale:

This question enables us to track the usage patterns of various feature categories, offering valuable insights for informed decision-making regarding future feature updates or removals. By analyzing user engagement with each category, we gain a deeper understanding of user preferences and behaviors, allowing us to prioritize the development and deployment of new features that align with user interests and needs. Additionally, this data empowers us to identify underutilized features that may warrant further optimization or removal to streamline the user experience and enhance overall satisfaction.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/0385c5a7-ded6-4b02-aa9b-8ef55cf04b0b)


### Business Questions for Sprint 3 

### Type 4
**Which restaurant is being clicked more by the user?**

Rationale:

This question serves as a catalyst for enabling users to provide feedback directly to each restaurant within the app. By facilitating this feedback loop, restaurants gain invaluable insights into customer experiences and preferences. Armed with this data, restaurants can strategically adjust their business tactics and operational strategies to enhance customer satisfaction and drive growth by getting more clicks in the App.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/1de6844b-f5d0-40bb-9836-297931a6c8e1)

### Type 2

**Which view between Map and Home is most preferred by users to search restaurants?**

Rationale: So as you see our application has two main views, the Home and the Map. The Home view displays a list of restaurants with their respective offers, while the Map view shows the location of each restaurant on a map. By analyzing user interactions with these two views, we can gain valuable insights into user preferences and behaviors, enabling us to optimize the user experience and prioritize feature development based on user interests. 

Basically, we want to know which view is most preferred by users to search for restaurants. Both views show the total restaurants available in the app, but the way they are displayed is different. Here we can now is user like to search resaturants according some parametres as categories, rating or if they prefer to see the location of the restaurants on the map and then decide which one to visit, for example the nearest one.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/cafdd74a-72e4-49bb-8568-d7a1dde0d4d3)

**Are there any pain points or areas for improvement in terms of ease of use and efficiency?**

Rationale: Similar to the previous question, this directly addresses user pain points and guides efforts to improve ease of use and efficiency, leading to better user experience and engagement.

To answer this questions we must. Gather feedback from users through surveys, reviews, or direct communication channels. Ask them about their experience using the app and if they encountered any difficulties or frustrations.

### Business Questions for Sprint 4 

### Type 1: 
**How frequently do users of our app experience a lack of connectivity while using the app?**

This question focuses on app monitoring, specifically detecting situations where users experience connectivity issues. The information obtained can help the development team understand the frequency and circumstances of these situations to improve the app's stability and performance.

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/98600889/9cd2985f-fdf1-423d-88b2-2b3b0e5f95ec" alt="BQ" width="300"/>


### Type 3:

**How many times is a user using the add review feature, and is it really being used?**

Rationale

By analyzing how frequently users utilize the "Add Review" feature, we can gauge its adoption rate among our user base. High usage indicates that users find this feature valuable, while low usage may suggest potential issues such as lack of awareness, usability problems, or limited perceived value.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/841d7ea6-8b72-4d55-8f0a-b0aa91d70d5e)

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/99a9076e-5186-4abf-a05e-b4a4b60879e5)

**How long does a user take to search a restaurant?**

Rationale:This information helps assess search efficiency and identify potential problems. If searches take too long, it could indicate issues with search functionality or user understanding. Identifying these issues helps improve search experience and save user time.

To answer this questions we must use use the data from the app (App Analytics) you have a restaurant search app or platform, analyze user interaction data to understand how long users spend on the app, particularly during restaurant searches. Look for patterns in session duration, search queries, and other relevant metrics.

### Type 4:

**When people uses the map, in which location they are usually located?**

Rationale: The map view is one of the most important features of the application, as it allows users to visualize the location of restaurants and navigate to them. By analyzing the location data of users who use the map view, we can gain valuable insights into user behavior and preferences, enabling us to optimize the user experience and tailor our services to meet user needs. This data can help us identify popular locations, user trends, and potential areas for expansion or improvement. This information could be used by restaurants to target specific areas or demographics, or by the app to provide personalized recommendations based on user location.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/a2624e8a-98f5-4023-aac1-eebe00469ce4)

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/1f75485c-96b1-42f6-80b8-4d731f12d4d8)

## Eventual Connectivity Strategy
### Flutter
### Not searching for restaurants
When the internet connection is lost, the app will display a message informing the user that the app is not able to search for restaurants due to the lack of internet connection. The user will be prompted to check their internet connection and try again later. This strategy is used to inform the user of the issue and provide guidance on how to resolve it. The app will periodically check for internet connectivity and display the message until the connection is restored.

As is shown in the image below for both view to search, when user is in map and when is in advanced search view, the app will display the same message.

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/7b7124e3-667e-4b64-829c-9a1ea41f0f5c" width="250">

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/1e469fff-34a7-42db-ae8d-264a7a7d7e01" width="250">

### Kotlin 

Added a method checkNetworkStatusAsync to check network status asynchronously.
```dart
class NetworkService(private val context: Context) {

    fun checkNetworkStatusAsync(onResult: (Boolean) -> Unit) {
        val handler = Handler(Looper.getMainLooper())
        handler.post {
            onResult(isConnected())
        }
    }

}
```

Modified onCreate to use checkNetworkStatusAsync for asynchronous network status checking
checkNetworkStatusAsync is used to verify the network connection status without blocking the main thread.

```dart
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        networkService = NetworkService(this)

        val actionBar: ActionBar? = supportActionBar
        actionBar?.title = "Restaurant List"

        // Asynchronously check network status
        networkService.checkNetworkStatusAsync { isConnected ->
            if (isConnected) {
                val restaurantModel = getRestaurantData(true)
                initRecyclerView(restaurantModel)
            } else {
                val restaurantModel = getRestaurantData(false)
                initRecyclerView(restaurantModel)
                Toast.makeText(this, "No internet connection", Toast.LENGTH_SHORT).show()
            }
        }
```
NetworkService: We have added a checkNetworkStatusAsync method to check the network status asynchronously using a Handler.
The getRestaurantData method is updated to either fetch data from the network or load from cache based on the network availability.
These changes allow your application to efficiently manage network connectivity and maintain basic functionality even without an internet connection, thus improving the user experience.

## Local Storage Strategy

### Flutter

For this sprint, we've developed a new strategy for local storage. Our approach ensures that all product data is stored locally when there is no internet connectivity, while all reviews are stored in SQLite. This decision was made with the user experience in mind, particularly for situations where users lack internet access but still want to find something to eat. For example, if a user is on the basement floor of RGD or the first floor of ML and has a poor connection, they will still be able to see the available products for the restaurant they are interested in.

**Reviews**
![Screenshot 2024-05-27 001011](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/8d4120d3-27f0-4bbe-9b20-77b1d9c73a84)

**Products**
![Screenshot 2024-05-27 000954](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/b389a6f3-2811-4a95-ae52-f979dc686814)

### Kotlin

This code helps cut down on the amount of data stored in the app by organizing restaurant and menu details neatly in a special storage area called a SQLite database. Instead of keeping all the restaurant information directly within the app, like a big list, it stores things like restaurant names, addresses, and menus in a smart database format. This means the app doesn't have to store huge amounts of data itself, which can slow things down. Also, by using a format called JSON, it keeps the data compact and easy to manage. So, the app runs faster and uses less memory because it doesn't have to carry around all that extra data. Plus, because the info is stored locally, users can still check out restaurants even if they don't have an internet connection, making the app more reliable and handy for users on the go. Overall, it's a way of making the app work better while still giving users all the restaurant info they need.

**data stored and format**

    ```kotlin
    data class Menu(
        val name: String,
        val price: Double,
        val url: String
    )
    ```

    ```kotlin
    data class Restaurant(
        val name: String,
        val address: String,
        val deliveryCharge: Int,
        val hours: Map<String, String>
    )
    ```
**SQLite**

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/53950946/a1925237-2952-4e6b-8a81-e960aa91d9a2)

## Multi-threading Strategy

### Flutter

This code employs a multithreading strategy using Dart's asynchronous programming features, specifically through the use of Future, async, and await. The getAllProducts function is marked as async, which enables it to perform asynchronous operations. When this function is called, it immediately returns a Future, allowing the program to continue executing other tasks without waiting for the function to complete. Inside the function, the await keyword is used to pause execution until the HTTP GET request completes. This request is made using the http.get method, which returns a Future that completes with the HTTP response. By awaiting this future, the function can process the response once it arrives, without blocking the main thread.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/98600889/be8c4be4-1746-49e1-8c05-823324564c23)

### Kotlin 

NetworkService: We have added a checkNetworkStatusAsync method to check the network status asynchronously using a Handler.
MainActivity: We have modified onCreate to use checkNetworkStatusAsync, allowing the network status to be checked without blocking the main thread. This is important to improve the user experience and keep the UI responsive.

```dart
class NetworkService(private val context: Context) {

    fun checkNetworkStatusAsync(onResult: (Boolean) -> Unit) {
        val handler = Handler(Looper.getMainLooper())
        handler.post {
            onResult(isConnected())
        }
    }

}
```
This method was added to perform network status checks on a separate thread, ensuring that the main UI thread remains responsive and not blocked by potentially slow network operations.

```dart

 override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        networkService = NetworkService(this)

        val actionBar: ActionBar? = supportActionBar
        actionBar?.title = "Restaurant List"

        // Asynchronously check network status
        networkService.checkNetworkStatusAsync { isConnected ->
            if (isConnected) {
                val restaurantModel = getRestaurantData(true)
                initRecyclerView(restaurantModel)
            } else {
                val restaurantModel = getRestaurantData(false)
                initRecyclerView(restaurantModel)
                Toast.makeText(this, "No internet connection", Toast.LENGTH_SHORT).show()
            }
        }
```
checkNetworkStatusAsync is used to verify the network connection status without blocking the main thread.

Improvement:
Keeps the main UI thread responsive, improving user experience.

In this Sprint, the multithreading was also added to the register, the same way it was added to the login screen in sprint 3. It consists mainly on creating a process while the user tries to register, including the password and re-entering the password. If the password or for any conditions the user fails to register, it simply creates another process and starts again with the process of register, as seen in this snippet of code. Which basically resumes the management of exceptions in this process

```dart

private fun registerUser(email: String, password: String) {
        CoroutineScope(Dispatchers.Main).launch {
            try {
                withContext(Dispatchers.IO) {
                    firebaseAuth.createUserWithEmailAndPassword(email, password)
                        .addOnCompleteListener { task ->
                            launch {
                                if (task.isSuccessful) {
                                    val intent = Intent(this@SignUpActivity, SignInActivity::class.java)
                                    startActivity(intent)
                                    PreferenceManager.saveCredentials(this@SignUpActivity, email, password)
                                } else {
                                    withContext(Dispatchers.Main) {
                                        Toast.makeText(this@SignUpActivity, task.exception?.toString(), Toast.LENGTH_SHORT).show()
                                    }
                                }
                            }
                        }
                }
            } catch (e: Exception) {
                withContext(Dispatchers.Main) {
                    Toast.makeText(this@SignUpActivity, e.message, Toast.LENGTH_SHORT).show()
                }
            }
        }
    }

```

## Caching Strategy

### Flutter

### Save map local

For this sprint we implement a caching strategy that allows the app to save the map locally, so that the map can be accessed offline. This is useful for users who may not have access to the internet or who want to save data usage. By caching the map locally, users can access the map and navigate to restaurants even when they are offline. This feature improves the user experience and provides added convenience for users who want to use the app in areas with limited or no internet connectivity.

For achieve this we implement a splash screen that is shown when the app is opened, this screen is used to load the map and save it locally, is important to mention that the should be used at least once with internet connection to save the map locally, after that the map can be accessed offline. Also the map is limited to a specific area which is the area near to Universidad de los Andes well we know that the users of the app are mainly students of the university.

**Map with connection**

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/23acec66-1e3a-4fc3-a7c4-839b6d0b1896" width="250">

**Map without connection**

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/7c42ceba-109e-43ae-a6ed-b54e498e66af" width="250">
<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/9f86d175-f5c5-4483-9922-167426e56780" width="250">
<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/5b19ebe9-8bb3-47bf-a393-eed19b7b3c3f" width="250">

### Kotlin

The saveDataToCache and readDataFromCache methods are used to save and read data to local storage, allowing the application to work offline.
These changes allow your application to efficiently manage network connectivity and maintain basic functionality even without an internet connection, thus improving the user experience.
Implemented caching strategies using `saveDataToCache` and `readDataFromCache` methods

```dart
  private fun saveDataToCache(data: String) {
        try {
            val file = File(cacheDir, "restaurant_cache.json")
            val writer = BufferedWriter(FileWriter(file))
            writer.use {
                it.write(data)
            }
        } catch (e: IOException) {
            e.printStackTrace()
        }
    }

    private fun readDataFromCache(): String? {
        return try {
            val file = File(cacheDir, "restaurant_cache.json")
            val reader = BufferedReader(FileReader(file))
            val stringBuilder = StringBuilder()
            reader.useLines { lines ->
                lines.forEach { stringBuilder.append(it) }
            }
            stringBuilder.toString()
        } catch (e: IOException) {
            e.printStackTrace()
            null
        }
    }
```
The getRestaurantData method is updated to either fetch data from the network or load from cache based on the network availability.
Methods saveDataToCache and readDataFromCache handle saving the data to the device's cache and reading from it, respectively.

we also implement this code :

    ```kotlin
    fun bind(restaurantModel: RestaurantModel?) {
        tvRestaurantName.text = restaurantModel?.name
        tvRestaurantAddress.text = "Address: "+restaurantModel?.address
        tvRestaurantHours.text = "Today's Hours: " + getTodaysHours(restaurantModel?.hours!!)

        Glide.with(thumbImage)
            .load(restaurantModel?.image)
            .diskCacheStrategy(DiskCacheStrategy.ALL) // Cachea todas las versiones de la imagen
            .into(thumbImage)
    }
    ```
so it saves all the versions of  the images 
Improvement:
Allows the application to load data even when offline, providing a seamless experience and faster loading times when the data is already available in the cache.

 also the change of the images contributes to cache optimization by instructing the system to cache all versions of the image. Caching is a technique used to store data temporarily so that it can be retrieved quickly when needed again. By caching all versions of the image, including different sizes or resolutions, the app ensures that it doesn't need to fetch the image repeatedly from the internet or disk storage every time it's needed. This reduces the app's reliance on network requests and disk read operations, improving performance and user experience by providing quicker access to images. Additionally, caching all versions of the image allows the app to adapt dynamically to different display requirements without incurring the overhead of reloading or resizing images repeatedly. 

## 4. Ethics Video

Following is the link to the video that we have prepared for the Ethics part of the project.

[Video Ethics](https://youtu.be/zBPDq6XpEL4)
