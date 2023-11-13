## Incremental Construction
This section describes the construction goals for the system and each microservice for this milestone.

### Current system demo
A demo of the current system can be seen [here](https://youtu.be/udfOAJrdAis). The current system implements a rough UI to show the features for account login, register, and logout. There is also a functionality to see a list of appointments for the signed in user.

### Milestone 3 System Goals 
* Have a preliminary UI with the ability to register for an account, login to an account, logout of an account, view the upcoming appointments for a current user
* Have all APIs connected

### Milestone 4 System Goals
* Clean up look of UI
* Add functionality to create and delete appointments
* Add functionality for patient and doctor to view health history of patient, and have functionality for doctor to add to the health history of a patient
* Implement referral system

### Profile Microservice Goals
* Login portal for users
* Provide some information about their upcoming appointments/events

### Appointments Microservice Goals
* Full deployment (currently deployed using Render)
* Appointment database with API to create, read, update, and delete appointments
* Ability to filter appointments by user or doctor
* API endpoint to get the upcoming available appointments for a certain doctor


### Medical Professional Microservice Goals
* Submit/update working hours & availability to Medical Profession Microservice
* Reading/Updating Patient Health History

## Architecture Tactics - Availability
This section describes one architecture tactic that manifests in each of the three microservices to address the quality attribute of availability.

### Availability Checklist
| Checklist | Decisions |
|-------|------------|
| **Allocation of responsibility** |  |
| *Which units need to be highly available?* | The log in functionality in the Profile microservice will need to be highly available to allow users to see the system at all. The appointments microservice will also need to be highly available to allow users to view and update appointments as this is one of the primary functionalities of the system. |
| *Who detects / repairs / prevents failures?* | Each microservice will detect and handle failures that occur in their respective components. Microservices will provide appropriate error handling messages to the other services interacting with them. |
| **Coordination model** | |
| *Who coordinates work under faulty conditions? Who coordinates repairs / reintroduction* |  |
| **Data model** | |
| *What data needs to be highly available?* | The user data required to log in as well as the appointment data so that users can see their upcoming appointments. |
| *What failures may arise from data unavailability/incorrectness?* | Failures that may arise from unavailable or incorrect data include users not being able to sign in to the system, incorrect appointment data shown to users, as well as users being unable to see the correct medical history for a patient.|
| *Can faulty data be ignored, cached, recovered, etc?* | Faulty data can be ignored by some services, however data that is required to be highly available must be recovered. |
| **Mapping among elements** | |
| *Which artifacts may produce faults? How can they be reconfigured? How quickly?* | All code artifacts could produce faults. More specifically the compiled code and the data model. They would be reconfigured by fixing the errors on a local machine and then redeploying to production. The rate at which the faults would be fixed would depend on how critical the fault is. |
| **Resource management** | |
| *What resources need to be highly available?* | Databases for both Profile and Appointments microservices need to be available to allow for their data to be available to users. |
| *Can we predict unavailability?* | The Appointments microservice uses the removal from service tactic to keep it's database available, meaning we can predict that this resource is likely to be available. For the rest of the system, it is not feasible to implement any predictive models so it is not possible to accurately predict availability. |
| **Binding time** | |
| *Is availability plan working for all variations to choose from? What about the binding mechanism's availability?* | |
| **Choices of technology** | |
|  | The technology chosen to implement the Medical Professional microservice was TypeScript, which enforces strong typing. This functions as a sanity check for the availability of correct data coming into this system. |

### Pinging/Echo - Profile Microservice
The Pinging/Echo tactic is demonstrated in the Profile Microservice through the service being up and running. The service will be up and running on AWS but we will have another service called Uptime Robot that will monitor the uptime and availability of the API. This service will periodically send requests to are API. If the API does not respond to the requests Uptime robot will assume the API is down and notify the manager of the Api that it is down.

This quality attribute will be tested by deploying the API to be up and running and then assigning Uptime Robot, the monitoring service, to track the uptime and availability of the API.

### Removal from service - Appointments Microservice
The removal of service tactic for the Appointments microservice periodically initiates the redeployment of the service, to help mitigate issues from accumulating. This automated process is achieved by using cron-jobs.org to send a GET request to a specific URL within our server API, which triggers the redeployment. This tactic can be easily maintained, as it sends notifications of the redeploy status, allowing for any errors to be addressed quickly.

To test this quality attribute, we will continue to monitor the redeployment logs and verify that the service is restarting and running correectly. The downtime of the service will also be measured, as well as any issues that arise.

### Sanity Checking - Medical Professional Microservice
The Sanity Checking availability tactic is manifested in the design of the Medical Professional Service through explicit typing in the language it is implemented in. This service is implemented in Typescript, which enforces types. This acts as a sanity check by forcing incoming and outgoing data to and from the service to be of a certain type, which allows us to be sure this data is valid and will not cause an error.

To test this quality attribute, we will perform two types of tests: we will call the API provided by this service with data of the correct type and with data of a wrong type. In the first case, there should be no errors thrown; in the second case, there should be an incorrect type error thrown.

## Design Patterns

This section describes one design pattern that manifests in the design of each of the three microservices.

### Profile microservice - Decorator pattern

The profile microservice was implemented using the Django web framework and Python. Django follows the Model-View-Controller pattern which helps in structuring the application logic. Decorator patterns enable dynamic enhancements to views and API endpoints, and observer patterns can be used notified other microservices. Techniques such as database shrading, distributing data across multiple database servers has made the microservice well-designed and good component of the overall system.

```python
@api_view(['POST'])
def login_view(request):
    username = request.data.get('username')
    password = request.data.get('password')

    user = authenticate(request, username=username, password=password)

    if user is not None:
        login(request, user)
        return Response({"message": "Login successful"})
    else:
        return Response({"message": "Login failed"})
```
This login_view function is responsible for handling user login through a POST request. It uses Django's authentication system to validate the provided username and password. If the authentication is successful, the user is logged in, and a success message is returned. If authentication fails, a failure message is returned. This view is intended to be used as an API endpoint for user authentication in a Django project.

```python
def get_user_profile(user):
from functools import wraps
from rest_framework.response import Response

def profile_decorator(func):
    @wraps(func)
    def wrapper(request, *args, **kwargs):
        if request.user.is_authenticated:
            # Retrieve and pass the user profile to the decorated function
            user_profile = get_user_profile(request.user)
            return func(request, user_profile, *args, **kwargs)
        else:
            return Response({"message": "User not authenticated"})

    return wrapper

```




### Appointment microservice - Decorator pattern

The appointment microservice was written using the Django web framework and Python. Django uses an architectural pattern of models and views. Models are essentially database tables and views are ways to filter the database entries by some specific criteria. There are many different ways to define API endpoints in Django, but one method involves the use of the decorator design pattern. Specifically, the decorator “api_view”. The decorator can also take a list of HTTP methods to be accepted by the endpoint. An example of using this decorator is shown below. 

```python
@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticated])
def appointments(request):
    if request.method == 'GET':
        response = Response()
        # get all of the current appointments
        # ...
        return response
    if request.method == 'POST':
        # create new appointment
        return Response({"message" : "appointment created"})
```
The decorator is used to transform a normal Python function into a Django API view, which is essentially an API endpoint. With only minimal extra work, a url can be set up which calls upon the Python function when an HTTP request is made. The function can be further decorated with additional decorators such as “@permission_classes”, which can be used to provide rules for when a request should be granted or denied. The actual Django implementation of @permission_classes is shown below to demonstrate the decorator pattern.

```python
def permission_classes(permission_classes):
    def decorator(func):
        func.permission_classes = permission_classes
        return func
    return decorator
```
As seen in the code, the decorator essentially wraps an existing function to extend its functionality. In this example, when the decorator function is called, it adds permission classes to the decorated function, and then calls the decorated function. 

The decorator pattern is implemented in Django so that normal Python functions can be marked as Django “API views” to handle HTTP requests, and so that common functionality can be added to these functions without code repetition. 

### Doctor microservice - Singleton Pattern
The Doctor microservice was built using Next.js. We leveraged an ORM service called Prisma to make calls to the database connected to the microservice. The singleton pattern is manifested in our design when we declare the Prisma client. We made this decision so one instance of the Prisma client would be global and used throughout the entire microservice. In the code snippet below, we restrict the instantiation of the Prisma client and ensure only one instance of the client exists. 

```typescript
import { PrismaClient } from '@prisma/client'

const prismaClientSingleton = () => {
  return new PrismaClient()
}

type PrismaClientSingleton = ReturnType<typeof prismaClientSingleton>

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClientSingleton | undefined
}

const prisma = globalForPrisma.prisma ?? prismaClientSingleton()

export default prisma

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```


## State Models
### Profile Microservice
![Profile State Machine Diagram](https://github.com/uvic-teach/project-m1-team10/blob/main/Milestone-3/State-Machine-Diagrams/Profile-State-Diagram.drawio.png)

The Profile Microservice state model starts in a state of being signed out. From here there are two options, sign in or sign out. In the event of the signing in, the user must input a valid username and password to move into the signed in state but if there request to sign in is invalid, they are sent back to the start, the not signed in state.  In the event of signing up, the user will have to input a valid Date of Birth and Personal Health number which will then be verified. If this request is not met the user will be sent back the not signed in state. If the request is met, an account will be created for the user and they will be prompted to input contact information to finalize the creation of there account. After the user has done that they will be redirected to the signed in state.

### Appointments Microservice
![Appointment State Machine Diagram](https://github.com/uvic-teach/project-m1-team10/blob/main/Milestone-3/State-Machine-Diagrams/Appointment-State-Machine.drawio.png)

The Appointment Microservice state model shows that the microservice begins in an idle state waiting for a request. From this state, the microservice can be requested to search the appointment database by the current posted schedule or by patient or doctor ID. The requested information is then fetched from the database and displayed. If an error occurs during the fetching state, the system will switch to the error state and then return to idling. From the display state, the microservice can either return to idle, or send a request to post various information to the database. This includes booking an appointment, updating appointment details, or canceling an appointment. The system enters the posting state, and the information is entered into the correct endpoint in the database. If an error occurs, the system will enter the error state and then return to idling. If posting the information is successful, the system will return to idling.


### Medical Professional Microservice
![Medical Professional State Machine Diagram](https://github.com/uvic-teach/project-m1-team10/blob/main/Milestone-3/State-Machine-Diagrams/Med-Prof-State-Machine.drawio.png)

This state model of the Medical Professional Microservice shows that the microservice begins in a signed out state, and after valid credentials are entered and verified, the microservice enters a signed-in state. If a patient profile or the availability is selected, the service will enter a fetching state while it gets the data from its respective end point. If the service cannot fetch the data and encounters an error, it will enter an error state before returning to the default signed-in state. If the data is successfully fetched, the service will then display the data. If the user chooses to update the data they are viewing, the system will enter a posting state while it posts the new data to its respective end point, otherwise they can return to the default signed-in state. If the service encounters an error and cannot post the data, it will enter an error state before returning to the default signed-in state. If it successfully posts the data, it will return to the default signed-in state. By logging out, the service will re-enter a signed-out state, and from there the service can be exited.

## Activity Model
![System Activity Diagram](https://github.com/uvic-teach/project-m1-team10/blob/main/Milestone-3/Activity-Diagram/SENG350-Activity-Diagram.drawio.png)

The system will be used by two different user groups: patients and medical professionals. Each type of user will be able to perform different actions within the system. This is illustrated by the two starting points in the diagram. 

Patients will be required to log in to the system at first, and then they will be able to view their dashboard. From there, they can choose to view their notification, medical history, or their appointments. After selecting notifications, patients can view any referrals they have been notified of. After selecting appointments, patients can create a new appointment with one of their doctors, update existing appointments, or cancel existing appointments. After completing their desired tasks, patients will log out and exit the system.

Medical professionals will also be required to log in to the system first, and they will then be able to view their profile. From there, they can choose to select a patient to view their medical history or refer them to another professional, select their working availability, or view their notifications. After selecting their availability, they can choose to update this availability if it has changed. After selecting notifications, medical professionals can view any referrals they have been notified of and accept or reject these referrals. After completing their desired tasks, professionals will log out and exit the system.

## Contributions

| Name | Contributions |
|----- | ------------- |
| Jack Klobchar| Design pattern for appointment microservice, rough UI for system|
| Sydney Macdonald | Availability tactic for medical professional microservice, state-machine diagram & description, helped with activity diagram and description |
| Saxon Forster| Appointment Availability Tactic and description, Appointment State Machine Diagram and description|
|Tyler Le | Design pattern for the profile microservice, textual description as well as the microservice deployment |
| Oluwatoni David | Design pattern for medical professional microservice, helped with activity diagram |
| Noah Araki | Availability Tactic for profile microservice and state machine diagram and textual description  |