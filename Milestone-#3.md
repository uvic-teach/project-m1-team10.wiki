## Incremental Construction

*** need to figure out which parts of the system will be completed by the end of this sprint
*** will need to do some ui

## Architecture Tactics - Availability
* Pinging/Echo - Profile Microservice
* Removal from service - Restarting entire service every night -> Appointments Microservice
* Sanity Checking - Explicit typing in TS Medical Professional Microservice

## Design Patterns

This section describes one design pattern that manifests in the design of each of the three microservices.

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

### Profile microservice - .......
.....

### Doctor microservice - ........
.....

## State Models

## Activity Mode

## Architecture Tactics

## Contributions

# Contributions
| Name | Contributions |
|----- | ------------- |
| Jack Klobchar| Design pattern for appointment microservice |
| Sydney Macdonald | |
| Saxon Forster| |
|Tyler Le |  |
| Oluwatoni David | |
| Noah araki |  |