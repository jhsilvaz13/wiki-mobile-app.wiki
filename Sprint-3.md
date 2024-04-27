# Sprint 3 – Detailed Description
Here you can find a detailed description of what you have to deliver this sprint.

### Deliverable Description

1. **Implement all the features from Sprint 2**. If you have to change or improve any feature because of the feedback that you received in the viva voce, you should do it.

2. **[Max 15 points]** **Design solutions with eventual connectivity strategies** and argue your choices. Describe which eventual connectivity scenarios you are going to manage. Moreover, describe your eventual connectivity scenarios and show how the app behaves in them. (This is evaluated in the **Wiki**)

3. **[Max 10 points]** **Implement X business questions (BQ)**. These questions are different from the BQs from Sprint 2.
    - X = is equal to the number of members in the group. Each of you should implement one BQ.
    - These X questions must be different from the Sprint 2 deliverable.

4. **[Max 20 points]** **Implement at least 1 multi-threading/concurrency strategy per mobile app**. If the functionalities of Sprint 2 do not require this type of strategy, you should implement a new functionality in your apps. (This is evaluated during the Viva Voce)

5. **[Max 20 points]** **Implement at least 1 strategy for managing local storage per mobile app**. If the functionalities of Sprint 2 do not require this type of strategy, you should implement a new functionality. (This is evaluated during the Viva Voce)

Explain the local storage used within the app and the decision behind the implementation

6. **[Max 20 points]** **Every functionality in the apps has its corresponding eventual connectivity strategy implemented**. If the functionalities of Sprint 2 do not require this type of strategy, you should implement a new functionality. (This is evaluated during the Viva Voce)

7. **[Max 20 points]** **Implement at least 1 caching strategy per mobile app**. If the functionalities of Sprint 2 do not require this type of strategy, you should implement a new functionality. (This is evaluated during the Viva Voce)

8. **[Max 20 points]** You are able to **explain local storage, eventual connectivity, caching, multi-threading strategies** implemented by any of the other team members working on the same platform. (This is evaluated during the Viva Voce)

9. **List all the functionalities and design details** that you implemented for this sprint, in the WIKI. If you do not do this, you are not enabled to present the oral exam and you are going to score 0 in the deliverable and Oral Exam. This includes:
    - List all the features that you will deliver in this sprint (including those that you already had in Sprint 2).
    - Specify what are your BQs for this sprint.
    - Specify what is your eventual connectivity strategy(ies).
    - Specify what is your local storage strategy(ies).
    - Specify what is your multi-threading strategy(ies).
    - Specify what is your caching strategy(ies).

10. **Make sure that your app works on real devices, not emulators**. Any student in the team must be able to present the app on a real device during the Viva Voce.

# Solution
## 1. Eventual connectivity strategy(ies).

### Flutter

### Login - Register

To ensure a seamless user experience, our application employs shared preferences to manage user data effectively. By storing user credentials locally, we enable users to access the application without the need for repeated logins, enhancing convenience and usability. This approach prioritizes user satisfaction and convenience, fostering a positive interaction with our application. To achieve this was neccesary to make some according to the login/register scenario:
- **Register Online**: When the user registers online, he has two options to register, with email and password or with Google. If the user chooses to register with email and password, the application will store the user's credentials locally using shared preferences. This credentials are used after to make an offline login. If the user chooses to register with Google, the application will store the user's credentials locally using shared preferences. This credentials are used after to make an offline login. So for any of the two options the user can make an offline login after the registration. But is important to mention that the user when register with Google should to set a password to make an offline login.

- **Register Offline**: If users want to register offline on both cases, the applications doesn´t allow it. The user must have an internet connection to register in the application. This is because the user needs to be authenticated by the server to be able to use the application. So the user can´t register offline in the application.
<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/687ae250-c64f-40eb-bf27-726fb1da79b2" width="250">



- **Login Online**: Here we have three cases, user could login pressing on Google button, if before he/she registered with Google, the application will authenticate the user with Google. Also if the user registered with email and password, the application will authenticate the user with email and password. The last case is when the user registered with Google and then set a password, the application will authenticate the user with email and password. In all cases the application will store the user's credentials locally using shared preferences. This credentials are used after to make an offline login.

- **Login Offline**: If the user wants to login offline, the application will check if the user has already logged in before. If the user has already logged in before, the application will allow the user to login offline. If the user has not logged in before, the application will not allow the user to login offline.

### Home

When the home screen lacks information, it triggers an alert for the user, notifying them that it won't display any details regarding the offers available at each restaurant. This limitation stems from the variable duration of each offer—some last for 10 minutes, others for 30 minutes, and some even extend for days. If a user were to view these promotions and attempt to visit the restaurant, there's a risk that the offer might have expired without their knowledge due to the absence of connectivity.

To address this issue, we've chosen not to display offers when the user is offline. This decision ensures that users won't miss out on promotions simply because they're unable to access the internet. By withholding offer information in such scenarios, we aim to prevent any potential disappointment or frustration that could arise from expired deals.

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/5c526f5f-46c2-4cf5-b326-a05a8ec2a495" width="400">


### Restaurant

Through meticulous local storage management, our application guarantees the uninterrupted availability of all pertinent information, ensuring a seamless user experience at all times. Regardless of the current internet connectivity status, users can rely on the application to consistently display comprehensive details about restaurants, including their attributes, product offerings, customer reviews, and precise locations. By leveraging local storage effectively, we prioritize user convenience and satisfaction, providing uninterrupted access to essential information for an enhanced and reliable user experience.

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/a3e0ee8a-90f7-4028-9ab2-8ff72f3c000f" width="250">
<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/6beff766-52a1-467c-b181-3b9b7a74e9d5" width="250">


### Kotlin

A service class or network layer that interacts with web services and application data was created, called NetworkService that handles the network operations of your application.
Use ConnectivityManager to check the current status of your Internet connection.
Use the isConnected method to check if there is an Internet connection.
If a network request fails due to connectivity issues, implement logic to retry the request after a period of time or when the connection is reestablished.
CoroutineScope to perform asynchronous network operations in the background without blocking the main thread.
Use local databases or shared storage to save data and retrieve information when there is no connection.
Implement a BroadcastReceiver to listen for changes in network connectivity.
Updates the application status based on network availability.

```dart
private inner class NetworkReceiver(private val onNetworkChange: (Boolean) -> Unit) : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
            val network = connectivityManager.activeNetwork
            val capabilities = connectivityManager.getNetworkCapabilities(network)
            val isConnected = capabilities?.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) ?: false

            // Llamar a la función de retorno de llamada con el estado de la conexión
            onNetworkChange(isConnected)
        }
    }
```

## 2. Business Questions

For this sprint, we have implemented the following business questions, we invited to reviewers to see again BQs from [Sprint 2](Sprint-2) and [Sprint 1](Sprint-1) to see the evolution  of these. We decided to change and refine some of the BQs to better fit the current stage of the application and the new features implemented in this sprint and also feedback from Viva Voce.

### Type 1:

**What percentage of sessions without failure navigate the application successfully during the last 7 days?**

Rationale: One of the most important metrics for evaluating the application's performance and user experience is the success rate of user sessions. By tracking the percentage of sessions that navigate the application without any failures, we can gain valuable insights into the overall reliability and stability of the application. This data enables us to identify potential issues or bottlenecks that may be hindering user interactions and take proactive measures to address them.

In order to answer this question, we will implement a robust event tracking system that captures user interactions and session data, enabling us to calculate the success rate of user sessions. Through **Crashlytics**, we will monitor and analyze user sessions to identify any failures or issues that may occur during navigation. On this case we have the following graph. On this we see that the percentage of sessions without failure navigate the application successfully on April 26th was 18.18%, thats means that 18.18% of the users navigate the application without any failure on that day. Our objective is to increase this percentage the maximum possible during the next days.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/b83afe5e-01d3-400d-98f6-e301e09d7011)

**Note** The percentage is evident lower because we are in the testing phase of the application, so we are still fixing some bugs and improving the application.

### Type 2:

**Which view between Map and Home is most preferred by users to search restaurants?**

Rationale: So as you see our application has two main views, the Home and the Map. The Home view displays a list of restaurants with their respective offers, while the Map view shows the location of each restaurant on a map. By analyzing user interactions with these two views, we can gain valuable insights into user preferences and behaviors, enabling us to optimize the user experience and prioritize feature development based on user interests. 

Basically, we want to know which view is most preferred by users to search for restaurants. Both views show the total restaurants available in the app, but the way they are displayed is different. Here we can now is user like to search resaturants according some parametres as categories, rating or if they prefer to see the location of the restaurants on the map and then decide which one to visit, for example the nearest one.

![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/cafdd74a-72e4-49bb-8568-d7a1dde0d4d3)

### Type 3:

**Which feature of the filters categories is the most used within the APP?**

![Img4](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/93fae061-a458-4907-bb27-98d0df56c281)


Rationale:


This question enables us to track the usage patterns of various feature categories, offering valuable insights for informed decision-making regarding future feature updates or removals. By analyzing user engagement with each category, we gain a deeper understanding of user preferences and behaviors, allowing us to prioritize the development and deployment of new features that align with user interests and needs. Additionally, this data empowers us to identify underutilized features that may warrant further optimization or removal to streamline the user experience and enhance overall satisfaction. 

### Type 4:

**Which restaurant is being clicked more by the user?**

Rationale:

This question serves as a catalyst for enabling users to provide feedback directly to each restaurant within the app. By facilitating this feedback loop, restaurants gain invaluable insights into customer experiences and preferences. Armed with this data, restaurants can strategically adjust their business tactics and operational strategies to enhance customer satisfaction and drive growth by getting more clicks in the App.

![img5](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/4d76b68e-1045-409e-88cb-85cde897d190)

### *Type :

**What is the most searched-for restaurant by users**

Rationale:

Through this business question we could identify the most sought after businesses and offer advertising solutions for either non-businesses that want more visibility or strengthen the position of popular restaurants.

<img width="328" alt="query" src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/98600889/8abce4cc-9a18-4515-8ff2-8b2f2fb11b17">


## 3. Multi-threading and concurrence strategies.
### Flutter
In our app, we implemented multithreadind and concurrence strategies in offer.dart and restaurant.dart. The use of Isolate for network operations and async for asynchronous tasks has been crucial in enhancing performance and usability. By running the _getOffers function in an Isolate, intensive workload is decoupled from the main thread, allowing the user interface to remain smooth and responsive, which is essential for maintaining a positive user experience. Additionally, handling errors within the Isolate ensures that the app can adequately respond to failures without completely halting. On the other hand, in restaurant.dart, the use of async and await significantly simplifies writing asynchronous code, making the control flow of the program more predictable and easier to follow. This combination of techniques not only improves the efficiency and scalability of the app but also facilitates its maintenance and robustness in the face of complex and potentially disruptive operations.
### Kotlin

We implemented a splash screen and CoroutineScope in the app as a multithreading strategy that enhances user experience and app performance by allowing certain tasks to be performed asynchronously.

Splash Screen:
A splash screen is the initial screen that appears when the login is verifi3ed.
It provides a visual distraction while the app is loading and performing initial setup tasks.
Benefits:
It makes the app more responsive to the user.
While the splash screen is displayed, the app can perform necessary background tasks such as fetching data, initializing components, and setting up necessary resources.
The splash screen is usually a separate activity that is set as the launch activity in the AndroidManifest.xml.
After performing any necessary initial tasks, the app can transition from the splash screen to the main activity, hiding the load of the images, which the first time is very lenghty.

```dart
        <activity
            android:name=".SplashActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```

CoroutineScope:
CoroutineScope is a feature of Kotlin that allows to create asynchronous tasks that can run independently from the main thread.
It provides a way to manage multiple tasks concurrently while ensuring the app remains responsive to user interactions.
CoroutineScope is typically used in activities or other components to run tasks asynchronously.
In RestaurantMenuActivity, for example, CoroutineScope is used to initialize the RecyclerView with a coroutine to load the menu data in the background.
This way, the UI remains responsive while data is being loaded.

```dart
 CoroutineScope(Dispatchers.Main).launch {
            initRecyclerView(menuList)
            binding.checkoutButton.setOnClickListener {
                if (itemsInTheCartList != null && itemsInTheCartList!!.size <= 0) {
                    Toast.makeText(
                        this@RestaurantMenuActivity,
                        "",
                        Toast.LENGTH_LONG
                    ).show()
                } else {
                    restaurantModel?.menus = itemsInTheCartList
                    val intent =
                        Intent(this@RestaurantMenuActivity, PlaceYourOrderActivity::class.java)
                    intent.putExtra("RestaurantModel", restaurantModel)
                    startActivityForResult(intent, 1000)
                }
            }
        }
```

In the Kotlin App, we also implemented Multithreading in the Login View, the sign in is responsible for hanging the process, as taking the e-mail and password as parameter, then another coroutine is launched on the main thread which are operated on a Toast message. 

Inside the coroutine, the Firebase login method is called, and initiates the Authentication Process, this is an asynchronous operation, and returns a Task object. Inside the thread, the code checks if the task was successful, and then it starts the Splash Activity, if it fails, then a new coroutine is launched on the main thread and an exception is thrown


## 4. Local Storage Strategies

### Flutter

In our software development approach, we have strategically implemented SQLite, leveraging its robust library, SQLflite, for efficient local data storage management. This choice was made with the intent of seamlessly integrating with varying connectivity states.

When the application detects a lack of internet connection, it seamlessly switches to utilizing local storage. Here, it diligently downloads and organizes all pertinent information, prioritizing restaurants based on their ranking rates. Presently, our database encompasses data from five restaurants. However, as our application scales to accommodate a larger selection of restaurants, we have provisions in place to intelligently optimize data retrieval. Specifically, we will dynamically prioritize the download of data for the most frequently searched restaurants by our users.

Delving into the intricacies of each feature pertaining to SQL, our implementation ensures robustness, scalability, and efficiency in data management, further enhancing the user experience and application performance.

#### Home


Incorporating this functionality into the Home View of our application, we've implemented a seamless process for handling connectivity interruptions. Upon detecting the absence of an internet connection, the application initiates an attempt to connect to the API to fetch updated data. However, in cases where this connection attempt fails, the application seamlessly resorts to utilizing locally cached data from the user's previous interactions.

Within the Home View, users are presented with essential information about restaurants, prominently displaying their names alongside other pertinent characteristics. This approach ensures continuity in user experience, allowing them to access relevant restaurant data even in offline scenarios. By intelligently managing data retrieval and display, we prioritize user convenience and satisfaction, fostering a reliable and seamless interaction with our application.

![Screenshot 2024-04-26 183223](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/01090b02-2525-41c6-b9ea-ae5dab4ee140)


 
#### Restaurant


In integrating this functionality within the Restaurant section of our application, we've implemented a robust mechanism to handle connectivity fluctuations. When the application detects a lack of internet connectivity, it initiates an immediate attempt to establish a connection with the API to fetch the latest restaurant data. However, should this connection attempt prove unsuccessful, the application seamlessly retrieves and displays locally cached data, ensuring uninterrupted access to critical restaurant information.

Within the Restaurant section, users are provided comprehensive access to a wealth of information. This includes detailed attributes of each restaurant, comprehensive listings of available products or offerings, user reviews, and precise location details. By prioritizing the seamless retrieval and presentation of essential data, our aim is to empower users with a rich and immersive dining experience, irrespective of their current internet connectivity status.

![Img7](https://github.com/jhsilvaz13/wiki-mobile-app/assets/69702936/bb277c64-fcde-491a-86a9-168ac5145524)

### Kotlin

In our software development approach, we have implemented a Google Firebase, utilizing its robust cloud database capabilities for efficient data storage and synchronization. This choice was made with the intent of seamlessly integrating with varying connectivity states, providing a reliable and scalable solution for real-time data management across different mobile devices.

When the application detects a lack of internet connection, it seamlessly transitions to utilizing locally cached data. During this period, the application secures and organizes all relevant information, prioritizing user data based on recent activity and preferences. Currently, our database supports user data from several login sessions. However, as our application scales to accommodate a larger user base, we have provisions in place to intelligently optimize data retrieval. Specifically, we will dynamically prioritize the download and caching of data for active users and their commonly accessed information.

Delving into the intricacies of each feature offered by Google Firebase, our implementation ensures robustness, scalability, and efficiency in data management, further enhancing the user experience and overall application performance. By leveraging Firebase's real-time database and cloud storage solutions, we can optimize data synchronization and access, resulting in a seamless and responsive application experience for our users.

#### **Login and Register**

In this case, we implemented a SharedPreferences object, which points to a file containing key-value pairs and provides methods to read and write them. We found this useful as it was important to store the users registered and then used for authentication, for which every time a user was logged into the Google Firebase, it was also registered to the SharedPreferences object through its name and its password, as its form suggested


```dart
firebaseAuth.createUserWithEmailAndPassword(email, pass).addOnCompleteListener {
                        if (it.isSuccessful) {
                            val intent = Intent(this, SignInActivity::class.java)
                            startActivity(intent)
                            PreferenceManager.saveCredentials(this,email,pass)
),
```

To verify the user was logged in the Firebase Login, a verification that the user was registered was necessary, and if it was necessary, the user could log in through local storage, as it is seen in the following code

```dart
           firebaseAuth.signInWithEmailAndPassword(email, password)
             .addOnCompleteListener { task ->
                if (task.isSuccessful) {
                    val intent = Intent(this@SignInActivity, SplashActivity::class.java)
                     startActivity(intent)
                    PreferenceManager.setLoggedIn(this@SignInActivity, true)
```

## 5. Caching Strategies
### Flutter
In flutter we have implemented a caching strategy using the **cached_network_image** package. This package allows us to cache images from the network to improve the performance of our application. This strategy is particularly useful when the user navigates between different screens and needs to load images multiple times. By caching these images, we can reduce the loading time and provide a smoother user experience. Below is an example of how we implemented this caching strategy in our application.

```dart
CachedNetworkImage(
  imageUrl: 'https://example.com/image.jpg',
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
),
```
As we see is too easy to implement this strategy, we only need to use the CachedNetworkImage widget and pass the URL of the image that we want to cache. This widget will automatically cache the image and display a placeholder while the image is loading. If an error occurs while loading the image, it will display an error icon instead. This strategy helps us to improve the performance of our application by reducing the loading time of images and providing a better user experience. Below an image of how the placeholder is displayed while the image of products is loading.

<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/301016cf-82ea-42f3-a9c4-6d0cd8cf2493" width="250">
<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/cb88e1c7-bdf4-445e-918f-b1c89196f858" width="250">
<img src="https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/15844c52-b704-4e5b-ae00-b137a1bab9bb" width="250">



But not only we save images, we determine that for user is only necessary to load the images corresponding to the products of the restaurant when the user clicks on the restaurant.Maybe an event of connectivity the user can´t see the images of restaurants, but when the user clicks on the restaurant, the images of the products are loaded. This is a strategy to save data and improve the performance of the application. So on that way we don´t need to save all the images that are not relevant for the user. For that images we create some widget that shows a placeholder image when the image is not loaded.

### Kotlin

In the app, cache is used as a mechanism to store data temporarily for quicker retrieval, improving performance and user experience.
Store data that is frequently accessed or expensive to fetch in a local cache.
This reduces the need to fetch data from a remote server repeatedly, saving time and resources.
This cached data can be reused when the app needs it again, avoiding redundant network requests.
Cache images locally to avoid repeatedly downloading them from the internet.
This speeds up image loading times and reduces data usage.
We use an image loading library of Glide, which automatically handles image caching.
These libraries manage the caching process, storing images locally and retrieving them quickly when needed.
Also works in thandem with the Eventual Connectivity to save the restaurants images when theres no connection, all doing it after the very first Log In.

```dart
            Glide.with(thumbImage.context)
                .load(menus?.url)
                .centerCrop()
                .into(thumbImage)
```
## 6. List all the functionalities and design details 


a.


- User registration and login
- Login without connection
- Location services (current location user)
- Category filter
- Restaurants located in map screen
- See offers
- See restaurant details
- External google services how to go to a restaurant
- Autocomplete search

b.


- What percentage of sessions without failure navigate the application successfully during the last 7 days?
- Which view between Map and Home is most preferred by users to search restaurants?
- Which feature of the filters categories is the most used within the APP?
- Which restaurant is being clicked more by the user?
- What is the most searched-for restaurant by users
- What is the distribution of user devices by operating system version?
- What measurable characteristics do the most frequently favorited restaurants share? *
- Can we identify measurable correlations between user preferences and specific ordering patterns?


c. 


The Flutter application employs offline capabilities by using shared preferences to store user credentials for offline login. Users can register with an email/password or Google online, but offline registration is not supported due to authentication requirements. Offline login is possible if credentials were previously stored. The home screen does not display offers when offline to prevent users from missing out on expired deals. Restaurant details are consistently available offline through effective local storage management.

In Kotlin, network management involves a NetworkService that uses ConnectivityManager to check internet connectivity and employs a BroadcastReceiver to listen for network changes, ensuring the application adapts to connectivity status and maintains data accessibility through local storage and retries for failed network requests.


d.


In our Flutter and Kotlin applications, we've implemented robust local storage strategies to enhance user experience during connectivity fluctuations. For Flutter, we use SQLite with the SQLflite library to manage local data efficiently, ensuring users can access essential restaurant information offline. The application dynamically prioritizes data storage based on user interactions and restaurant popularity.

In the Kotlin application, we utilize Google Firebase for effective data synchronization and storage. This allows the application to handle offline scenarios by using cached data, prioritizing user data based on recent activities and preferences. Both strategies are designed to ensure seamless data access and maintain application performance regardless of internet connectivity, facilitating a reliable and consistent user experience.


e.


In our Flutter application, we use multithreading and concurrency strategies with Isolate for network operations and async/await for asynchronous tasks to keep the UI responsive and enhance error handling. For Kotlin, we implement a splash screen for initial loading and CoroutineScope to manage asynchronous tasks efficiently, improving responsiveness and performance by handling heavy tasks in the background while the UI remains interactive. These strategies ensure our applications handle complex operations smoothly and maintain robust performance.


f.


In our Flutter application, we use the cached_network_image package to cache images, significantly improving performance by reducing image load times as users navigate between screens. This strategy involves displaying placeholders during image loading and error icons if loading fails. For Kotlin, we employ caching mechanisms for data and images using Glide to enhance retrieval speeds and user experience. This approach minimizes redundant network requests and ensures images are quickly accessible, especially beneficial under varying connectivity conditions.


## 7. Ethics Video

[Video Ethics](https://youtu.be/DcqevsdBzNI)

**Note:** Video is stored in OneDrive because is too big to upload in the Wiki, if it doesn´t works try with [Video](link) to download and see it.