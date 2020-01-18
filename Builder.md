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
- First of all you need to create a static nested class and then copy all the arguments from the outer class to the Builder class. We should follow the naming convention and if the class name is Computer then builder class should be named as ComputerBuilder.
- Builder class should have a public constructor with all the REQUIRED attributes as parameters.
- Builder class should have methods to set the optional parameters and it should return the same Builder object after setting the optional attribute.
- The final step is to provide a build() method in the builder class that will return the Object needed by client program. For this we need to have a private constructor in the Class with Builder class as argument.

```
public class Computer {
	
	//required parameters
	private String HDD;
	private String RAM;
	
	//optional parameters
	private boolean isGraphicsCardEnabled;
	private boolean isBluetoothEnabled;
	
	public String getHDD() {
		return HDD;
	}

	public String getRAM() {
		return RAM;
	}

	public boolean isGraphicsCardEnabled() {
		return isGraphicsCardEnabled;
	}

	public boolean isBluetoothEnabled() {
		return isBluetoothEnabled;
	}
	
	private Computer(ComputerBuilder builder) {
		this.HDD=builder.HDD;
		this.RAM=builder.RAM;
		this.isGraphicsCardEnabled=builder.isGraphicsCardEnabled;
		this.isBluetoothEnabled=builder.isBluetoothEnabled;
	}
	
	//Builder Class
	public static class ComputerBuilder{

		// required parameters
		private String HDD;
		private String RAM;

		// optional parameters
		private boolean isGraphicsCardEnabled;
		private boolean isBluetoothEnabled;
		
		public ComputerBuilder(String hdd, String ram){
			this.HDD=hdd;
			this.RAM=ram;
		}

		public ComputerBuilder setGraphicsCardEnabled(boolean isGraphicsCardEnabled) {
			this.isGraphicsCardEnabled = isGraphicsCardEnabled;
			return this;
		}

		public ComputerBuilder setBluetoothEnabled(boolean isBluetoothEnabled) {
			this.isBluetoothEnabled = isBluetoothEnabled;
			return this;
		}
		
		public Computer build(){
			return new Computer(this);
		}
	}
}
```
# Q&A
- why chained setter is not preferred over builder pattern? => Many of the time, object creation can also be achieved by having a constructor which initializes the required variables and then by having setter methods for all the optional variables. However, the build pattern has following advantages over setter method:
	- constructor+setter approach does not work when the required object is immutable in nature (as all the variables would already have got a default value when the constructor is invoked). So, chaining of methods would defeat the immutability requirement. The build pattern solves by delegating the setter methods to builder object.
	- in builder pattern your build method can have all the kind of checks to ensure the consistency/validity of variable values (which is missing in chained approach - an extra validity method can be called after doing everything but that's not a clean approach as user may forget doing so).
	- client code with builder is less verbose, as you do not need to write objectName for calling the setter methods. This is especially helpful if you have large number of variable.

- fluent builder pattern? is it for building something like json-structure?