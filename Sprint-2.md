# Deliverable Description

1. [Max 0 points] Business questions (BQs). List all the business questions that you
will implement, in this sprint, with their respective type (and rationale if necessary).

2. [Max 5 points] Analytics pipeline (AP). Describe and deliver a diagram of your
design of your analytics stack/pipeline. (This is evaluated in the Wiki)

3. [Max 15 points] Architectural design (AD), You should provide a complete
architecture design that shows us the Architecture design, architecture, and
design patterns and tactics that you are going to use. To show these architecture
design choices use as many diagrams as needed. Remember that all the artifacts
should have a rationale that helps the reader understand the diagram. A diagram
without rationale will not be valid.

4. List of implemented features (IF). List all the features implemented
in this sprint.

5. [Max 10 points] Viva Voce – Part 1 (AP and BQ). You should be able to justify and
explain the implemented analytics pipeline and X business questions (BQ).

6. Viva Voce – Part 2 (AD implementation and Arguments).
Implement X architectural and design patterns in mobile applications. You should
be able to justify your design choices by explaining the usage of styles and design
patterns in the proposed solutions.

7. Viva Voce – Part 3 (GUI). Implement X views per platform. You
must code them and be able to justify and explain them.

8. [Max 35 points] Viva Voce – Part4 (IF). You must be able to present and justify all
the implemented features. (This is evaluated in the Viva-Voce) You should at least
implement per platform:
a. 1 functionality that uses at least one sensor in the phone.
b. 1 functionality that answers type 2 questions.
c. 1 functionality that is context aware.
d. 1 functionality that is considered smart features.
e. 1 functionality that allows users authentication.
f. 1 functionality that uses external services. (One functionality different form
authentication should be connected to the backend).

# Solution

## 1. Business Questions

In this sprint, we tried to use the following business question with their respective type and justifications

### **Type 2**:
* Are there any specific measurable pain points or areas for improvement in terms of ease of use and efficiency?
**Justification:** In order to answer this question, it is important for the customer to see some restaurants at the home or restaurants view, which means it should be focused on how many restaurants, and which restaurants (for example, the most popular, the cheapest) should be presented in these views

* What specific measurable aspects of the search process contribute to user satisfaction or dissatisfaction?
**Justification**: In order to answer this question, it will be approached once again through the display of some restaurants and so then, evaluating if the navigation of the restaurants shown contributes to the customer's satisfaction of dissatisfaction.

### **Type 3**
*What measurable characteristics do the most frequently favorited restaurants share?
**Justification: ** In order to answer this question, through the restaurant display some pattern of measurable characteristics can be made

### **Type 4**:
* Can we identify measurable correlations between user preferences and specific ordering patterns?
**Justification:** With the display of the app restaurants, some pattern could be identified in which user preference and specific order patterns are seen.

## 2. Analytics Pipeline
![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/98600889/8c5302b0-160e-4e6a-8f4a-3aafe9ccf890)

In our app's development, we're incorporating Firebase as our foundational data source, managing both structured and unstructured data seamlessly. Through Firebase, we're streamlining data ingestion and integration, ensuring our data pipeline is efficient. Our storage layer currently relies on relational databases, but we're open to integrating new solutions for greater flexibility. For data processing, we're utilizing custom scripts hosted by ourselves, considering scalability and real-time processing capabilities. Lastly, for presenting insights, we're looking at using Tableau or QuickSight, aiming to provide our users with actionable data through various channels.

## 3. Architectural Design

### Architectural Pattern: Model View Controler Flutter and Kotlin

![MVCapp](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/0a61c741-5646-456a-a953-f61d2ff8fbc6)

### Design Patterns
- **Jhon**:
**Singleton for firebase instance**

Singletons, such as the FirebaseSingleton that could be see in firebase_db.dart, are used when a class must have exactly one instance, with global access to it. This pattern is beneficial for coordinating actions across the system and controlling concurrent access to a shared resource. In this case, the FirebaseSingleton ensures that only one instance of the Firebase class is created and provides a global access point to it. This is useful when working with Firebase, as it allows the app to maintain a single connection to the Firebase database throughout its lifecycle, improving performance and resource usage.

In the context of Firebase, using a singleton for the FirebaseAuth instance can be advantageous. Firebase authentication is used to authenticate users in your application. It supports authentication using passwords, phone numbers, popular federated identity providers like Google, Facebook, and Twitter, and more. By using a singleton, you ensure that you're always working with the same instance of FirebaseAuth, which means you're always dealing with the same authenticated user and session throughout your app.

Furthermore, using a singleton can help improve performance. Initializing a FirebaseAuth instance can be expensive in terms of resources and time. By ensuring that this operation is done only once, you can avoid unnecessary initialization overhead. This is especially important in mobile applications where resource usage should be kept to a minimum. Bellow a diagram of the singleton pattern in the firebase_db.dart file.

![SingletonDiagram](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/deb7ac73-fe8d-4bc9-b986-f65177d7f3c0)


- **Tomas**:

The implementation of the Factory pattern in this code is essential for controlling the creation of instances of the AuthenticationRepository class. Here's how it works:

The AuthenticationRepositoryFactory class has a static method instance that returns an instance of AuthenticationRepository. If an instance already exists (_instance), it returns that instance. If not, it creates a new one using the private constructor _internal() of AuthenticationRepository and then returns it.

On the other hand, the AuthenticationRepository class has a private constructor _internal(), which prevents the direct creation of a new instance of AuthenticationRepository using the new operator. Instead, an instance must be obtained through the instance method of AuthenticationRepositoryFactory.

The use of the Factory pattern implies that when an instance of AuthenticationRepository is needed in the code, a new instance is not created directly. Instead, AuthenticationRepositoryFactory.instance is used to obtain an instance. This ensures that you are always working with the same instance of AuthenticationRepository, which is useful if this class maintains some state that needs to be preserved throughout the application.

Tthe Factory pattern is employed here to ensure that the same instance of AuthenticationRepository is used throughout the application, which is a way of implementing the Singleton pattern. This can be especially useful for classes that maintain state that needs to be shared and consistent throughout the application.

Nonetheless, the Singleton ensures that a class has only one instance and provides a global access point to it. In this case, AuthenticationRepository acts as the Singleton, with its private constructor _internal() preventing the direct creation of instances.

The Factory comes into play to create instances of AuthenticationRepository. If an instance already exists, it returns it; otherwise, it creates a new one. This is achieved through the instance method of AuthenticationRepositoryFactory.

Ultimately, by calling AuthenticationRepositoryFactory.instance, we get an instance of AuthenticationRepository, ensuring that we are always working with the same instance, regardless of where the call is made in the code.

- **Santiago: Factory and Repository Design Patterns**

The first pattern used in order to achieve authentication through a firebase is the Repository Pattern, which provides an abstraction layer between the application's data access logic and underlying data source. It promotes separation of concerns and enhances code maintainability, testability and scalability. In this case specifically, this pattern helps to separate concerns by providing a clean interface for data access, and makes the app more modular, testable and maintainable.

The second pattern which could be used was the Factory Pattern, which says that just by defining an abstract class for creating an object but letting the subclasses decide which class to instantiate. Which in this case is helpful as for having multiple authentication methods and wanting to abstract their creation behind a common interface, of which the Google Firebase includes this type of design pattern.

- **Diego - Builder pattern**

Incorporating the Builder pattern into the Flutter application's UI design, particularly for customizable views like restaurant and food cards, significantly enhances development efficiency and code quality. This pattern allows for the flexible and step-by-step construction of complex UI elements, greatly improving readability and simplifying the process of object creation with varying configurations. Moreover, it ensures scalability and maintainability, facilitating future expansions or modifications without impacting the existing codebase. By abstracting the complexity of object instantiation and preventing inconsistent states, the Builder pattern enables developers to create more robust, adaptable, and user-friendly interfaces, streamlining the development process and improving the overall application architecture.

- **Tales** - Model-View-Controller (MVC) 

Model: The RestaurantModel class represents the data model for restaurant information. It encapsulates the data related to restaurants, such as their name, address, hours, and menus.

View: The XML layout files (e.g., activity_main.xml, recycler_restaurant_list_row.xml, etc.) define the visual representation of the UI components. These files describe how the UI elements are arranged and styled.

Controller: The MainActivity, RestaurantListAdapter, and SplashActivity classes act as controllers. They handle user input, manipulate data from the model, and update the view accordingly. For example, MainActivity retrieves restaurant data from the model, passes it to the adapter, and updates the RecyclerView to display the list of restaurants.

## 4. Implemented Features

- **User Registration and Login**

- **Intuitive UI**

- **Location Services**

- **Navigation**

## 5. Implementations

### Developer team flutter:

* **Tomas**: 
    - I implemented the initial implementation of the registration and login views, the Authorization class that handles the layer between login and database authorization.
    - The structure of the home front-end (The final view was implemented by another classmate). 
    - I also connected Firebase with the application and the Google API with login. However, another colleague also implemented the Firebase implementation as well as the API due to an issue in the code. 
    - I implemented the Factory design pattern in the Auth class and made relevant changes in the main code.

* **Jhon**
    - I create folder structure for the project in a way to improve the organization of the code and also implemented module for view, model and controller to achieve the MVC pattern described in the architectural design. Also was created folder as assets, utils and constants to improve the quality of the code.
    - I implemented the Singleton design pattern in the Firebase class, which is responsible for managing the Firebase instance. This pattern ensures that only one instance of the Firebase class is created and provides a global access point to it.
    - I also implemented the Map User Interface, which displays the user's location on a map. This feature uses the phone's GPS sensor to get the user's location and display it on the map.
    - I create a firebase project and connect it to the app, and I also implemented the Firebase Authentication feature, which allows users to log in and register using their email and password and Google account. This feature uses external services provided by Firebase to authenticate users, these features was before implemented by another colleague but occurs some issues in the code that I solved with the help of the team.
    - I managed the project also in personal GCP account to consume other APIs and services. In this sprint we are using the Google Maps API to display the user's location on the map.
    - I implmented the bottom navigation bar in the home screen, which allows users to navigate between different screens in the app.
    - I create GitHub organization and repositories to manage the project and the code, also for flutter team create a project where the team uses a board to manage the issues and tasks.
    - I implemeted the themes in the app to improve the quality of the code and make it easier to change the app's appearance. The themes, colors and text are defined in the utils folder and are used throughout the app to maintain a consistent look and feel.
    - I implemented controllers for the views, which are responsible for handling user input and updating the model. The controllers are used to separate the view from the model and make the code more modular and easier to maintain.

* **Diego**
    - I defined the data pipeline for the app. I had to analyze the application to defined each key component in every layer of the pipeline.
    - I defined the list of the top features of the app. 
    - I implemented the majority of the UI of the home page. Including: restaurant cards, search bar, navigation bar, the food categories, the promotion cards.
    - I implement the builder design pattern to facilitate the creation of the restaurant cards.
    - I took part in the decision of the architecture pattern of the app with my team.

### Developer team Kotlin:

* **Santiago**

I made the initial implementation of the Kotlin App, which included the login and registration views, which then were connected to the Firebase through the logic in the classes SignInActivity and SignUpActivity. As both subgroups had the same architectural design, I was responsible for creating an adaptation of the same firebase as proposed in the flutter group, for which had the same configuration but a different API id in order to avoid architectural error. 

* **Tales** 

I made the fisrt implementation of the nearby restaurants listing page that provides users with information about nearby restaurants. Expanding the information relevant to the user about the restaurants. Also implementing the Model-View-Controller (MVC) Design Pattern, promoting a clear separation of concerns by dividing the application into three interconnected components: the model (data), the view (UI), and the controller (logic). This separation enhances maintainability, scalability, and testability of the codebase.

## 6. Tasks and responsibilities

* Tomas: Login (login_screen.dart) , Auth (auth_page.dart), Register (register_screen.dart), AuthenticationRepository (authentication_repository.dart)

* Santiago: Login (SignInActivity.kt, sign_in_activity.xml), Register (SignUpActiivity.kt, sign_up_activity.xml), Firebase Configuration in Kotlin

* Jhon: Firebase Configuration in Flutter, Google Maps API, Firebase Authentication, MapsIntegration(AndroidManifest.xml), MapUI (map_screen.dart, search_destination_card, bottom_nav_bar.dart, restaurant_card.dart), Singleton (firebase_db.dart), Bottom Navigation Bar (home_screen.dart), Themes (utils folder), Controllers (signin_controller.dart, signup_controller.dart, home_controller.dart), Exception Handling (exceptions.dart for each repository)

* Diego: Home page(home_screen.dart), data pipeline, list of features

* Tales: Nearby Restaurants Page, first restaurants data base, list of relevant data. Activity_main.xml, recycler_restaurant_list_row.xml, MainActivity, RestaurantListAdapter, and SplashActivity. Theme, color and style changes, multiple Glide implementations.

## 7 Ethics video
[Link for ethics video](https://youtu.be/ohoBv1xQCL0)