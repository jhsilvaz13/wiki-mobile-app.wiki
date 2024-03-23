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

## 2. Analytics Pipeline
![image](https://github.com/jhsilvaz13/wiki-mobile-app/assets/98600889/8c5302b0-160e-4e6a-8f4a-3aafe9ccf890)

In our app's development, we're incorporating Firebase as our foundational data source, managing both structured and unstructured data seamlessly. Through Firebase, we're streamlining data ingestion and integration, ensuring our data pipeline is efficient. Our storage layer currently relies on relational databases, but we're open to integrating new solutions for greater flexibility. For data processing, we're utilizing custom scripts hosted by ourselves, considering scalability and real-time processing capabilities. Lastly, for presenting insights, we're looking at using Tableau or QuickSight, aiming to provide our users with actionable data through various channels.

## 3. Architectural Design

### Architectural Pattern: Model View Controler

![MVCapp](https://github.com/jhsilvaz13/wiki-mobile-app/assets/72768954/0a61c741-5646-456a-a953-f61d2ff8fbc6)

### Design Patterns
- **Jhon**:
**Singleton for firebase instance**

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






## 4. Implemented Features

## 5. Implementations

### Subgroup flutter: 

* Tomas: I implemented the initial implementation of the registration and login views, the Authorization class that handles the layer between login and database authorization, and the structure of the home front-end (The final view was implemented by another classmate). I also connected Firebase with the application and the Google API with login. However, another colleague also implemented the Firebase implementation as well as the API due to an issue in the code. I implemented the Factory design pattern in the Auth class and made relevant changes in the main code.

### Subgroup Kotlin:

* Santiago: I made the initial implementation of the Kotlin App, which included the login and registration views, which then were connected to the Firebase through the logic in the classes SignInActivity and SignUpActivity. As both subgroups had the same architectural design, I was responsible for creating an adaptation of the same firebase as proposed in the flutter group, for which had the same configuration but a different API id in order to avoid architectural error. 

## 6. Tasks and responsibilities

* Tomas: Login (login_screen.dart) , Auth (auth_page.dart), Register (register_screen.dart), AuthenticationRepository (authentication_repository.dart)

* Santiago: Login (SignInActivity.kt, sign_in_activity.xml), Register (SignUpActiivity.kt, sign_up_activity.xml), Firebase Configuration in Kotlin