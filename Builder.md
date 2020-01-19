# About
The builder design pattern provides a flexible solution to various object creation problems when the number of variables are high, or when the variables are of complex nature (say nested structure representing a big JSON structure). Builder is useful when you need to do lots of things to build an object. The Builder design pattern solves problems like:
- How can the object creation process of a class that includes lot of variables be simplified?
- How to do above, especially when the created object is of immutable in nature (can not be done through basic-constructor + setter methods)
- How can a class (the same construction process) create different representations of a complex object?

Builder pattern was introduced to solve some of the problems with Factory and Abstract Factory design patterns when the Object contains a lot of attributes. There are three major issues with Factory and Abstract Factory design patterns when the Object contains a lot of attributes:
- Too Many arguments to pass from client program to the Factory class that can be error prone
- Some of the parameters might be optional but in Factory pattern, we are forced to send all the parameters and optional parameters need to send as NULL
- If the object is heavy and its creation is complex, then all that complexity will be part of Factory classes that is confusing

Creating and assembling the parts of a complex object directly within a class is inflexible. It commits the class to creating a particular representation of the complex object and makes it impossible to change the representation later independently from (without having to change) the class. The Builder design pattern describes how to solve such problems:
- Encapsulate creating and assembling the parts of a complex object in a separate Builder object.
- The target class delegates object creation to above Builder object instead of creating the objects directly.

# Sample Example
Builder pattern allows you to split the initialization of a complex immutable object into multiple, self-explaining instructions. Let’s see how we can implement builder design pattern in java:
- First of all you need to create a static nested class and then copy all the arguments from the outer class to the Builder class. We should follow the naming convention and if the class name is User then builder class should be named as UserBuilder.
- Builder class should have a public constructor with all the REQUIRED attributes as parameters.
- Builder class should have methods to set the optional parameters and it should return the same Builder object after setting the optional attribute.
- The final step is to provide a build() method in the builder class that will return the Object needed by client program. For this we need to have a private constructor in the Class with Builder class as argument.

```
public class User {
    //All final attributes
    private final String firstName; // required
    private final String lastName; // required
    private final int age; // optional
    private final String phone; // optional
    private final String address; // optional
 
    private User(UserBuilder builder) {
        this.firstName = builder.firstName;
        this.lastName = builder.lastName;
        this.age = builder.age;
        this.phone = builder.phone;
        this.address = builder.address;
    }
 
    //All getter, and NO setter to provide immutability
    public String getFirstName() {
        return firstName;
    }
    public String getLastName() {
        return lastName;
    }
    public int getAge() {
        return age;
    }
    public String getPhone() {
        return phone;
    }
    public String getAddress() {
        return address;
    }
 
    @Override
    public String toString() {
        return "User: "+this.firstName+", "+this.lastName+", "+this.age+", "+this.phone+", "+this.address;
    }
 
    public static class UserBuilder {
        private final String firstName;
        private final String lastName;
        private int age;
        private String phone;
        private String address;
 
        public UserBuilder(String firstName, String lastName) {
            this.firstName = firstName;
            this.lastName = lastName;
        }
        public UserBuilder age(int age) {
            this.age = age;
            return this;
        }
        public UserBuilder phone(String phone) {
            this.phone = phone;
            return this;
        }
        public UserBuilder address(String address) {
            this.address = address;
            return this;
        }

        //Return the finally constructed User object
        public User build() {
            User user =  new User(this);
            validateUserObject(user);
            return user;
        }
        private void validateUserObject(User user) {
            //Do some basic validations to check 
            //if user object does not break any assumption of system
        }
    }
}
```

And below is the way, we will use the UserBuilder in our code:
```
public static void main(String[] args) {
    User user1 = new User.UserBuilder("Lokesh", "Gupta")
    .age(30)
    .phone("1234567")
    .address("Fake address 1234")
    .build();
 
    User user2 = new User.UserBuilder("Jack", "Reacher")
    .age(40)
    .phone("5655")
    //no address
    .build();
 
    System.out.println(user1);
    System.out.println(user2);
}
```
# Q&A
- why chained setter is not preferred over builder pattern? => Many of the time, object creation can also be achieved by having a constructor which initializes the required variables and then by having setter methods for all the optional variables. However, the build pattern has following advantages over setter method:
	- constructor+setter approach does not work when the required object is immutable in nature (as all the variables would already have got a default value when the constructor is invoked). So, chaining of methods would defeat the immutability requirement. The build pattern solves by delegating the setter methods to builder object.
	- in builder pattern your build method can have all the kind of checks to ensure the consistency/validity of variable values (which is missing in chained approach - an extra validity method can be called after doing everything but that's not a clean approach as user may forget doing so).
	- client code with builder is less verbose, as you do not need to write objectName for calling the setter methods. This is especially helpful if you have large number of variable.

- are there other variations of builder pattern implementation? => yes, there are several
* In some cases, in client code you would like to mention directly the product name (without going through each specific build process). In this case, one extra layer of encapsulation is needed and thus the implementation changes. e.g. [wiki example](https://en.wikipedia.org/wiki/Builder_pattern#Examples)
* In cases, when object building process must be in some set of sequence (like building a complex JSON structure). E.g. fluent builder pattern described [here](https://dzone.com/articles/fluent-builder-pattern).
- fluent builder pattern? is it for building something like json-structure?