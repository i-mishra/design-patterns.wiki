# About
In observer pattern an object, called the subject, maintains a list of its dependents, called observers, and notifies them automatically of any state changes, usually by calling one of their methods. It is mainly used to implement distributed event handling systems. You should consider using this pattern in your application when multiple objects are dependent on the state of one object.

### The Observer pattern addresses the following problems
- A one-to-many dependency between objects should be defined without making the objects tightly coupled.
- It should be ensured that when one object changes state an open-ended number of dependent objects are updated automatically.
- It should be possible that one object can notify an open-ended number of other objects.

### What solution does the Observer design pattern describe?
- Define Subject and Observer objects.
- When a subject changes state, all registered observers are notified and updated automatically (and probably asynchronously).
- The sole responsibility of a subject is to maintain a list of observers and to notify them of state changes by calling their update() operation.
- The responsibility of observers is to register (and unregister) themselves on a subject (to get notified of state changes) and to update their state (synchronize their state with subject's state) when they are notified.
- This makes subject and observers loosely coupled. Subject and observers have no explicit knowledge of each other. Observers can be added and removed independently at run-time.

### Issues with observer pattern
- The observer pattern can cause memory leaks, because in basic implementation it requires both explicit registration and unregistration, because the subject holds strong references to the observers, keeping them alive. This can be prevented by the subject holding weak references to the observers. 
- If observer are well known, which mostly wouldn't change over time, tight coupling would give slightly better performance as compared to loose coupling (observer's pattern)

# Implementation
- Observer should be interfaces/superclass. It should have a function (say notify()) that would be called by the subject to notify about any state change in subject.
- All observers who need the data need to implement the above define observer interface.
- Subject may or may not be interface (depending on requirement). It should have few basic functions - register(Observer o), unregister(Observer o), notifyObservers() (function names could be anything).
- The Subject maintains an observerCollection which is simply the list of currently registered(subscribed) observers.
- notifyObservers() (or whatever method name be) is called when the data is changed and the observers need to be supplied with new data.

### Example
```
    //Object (or event-sink) interface
    public interface Observer {
        void update(String event);
    }
```

```
    //Concrete object implementation
    public class AnObserver implements Observer{
        void update(String event){
        	System.out.println("Inside AnObserver ... event = " + event);
        }
    }

    //Concrete object implementation
    public class AnotherObserver implements Observer{
        void update(String event){
        	System.out.println("Inside AnotherObserver ... event = " + event);
        }
    }
```

```
        //Subject (or event-source)
	class EventSource {	  
	    private final List<Observer> observers = new ArrayList<>();
	  
	    private void notifyObservers(String event) {
	        observers.forEach(observer -> observer.update(event)); 
	        //alternative lambda expression: observers.forEach(Observer::update);
	    }
	  
	    public void addObserver(Observer obs) {
	        observers.add(obs);
	    }
	  
	  	public void removeObserver(Observer obs) {
	        observers.remove(observers.indexOf(obs));
	    }

	    public void dataChange(String event) {
	            notifyObservers(event);
	        }
	    }
	}
```

```
	public class ObserverDemo {
	    public static void main(String[] args) {
			AnObserver obs1 = new AnObserver();
			AnotherObserver obs2 = new AnotherObserver();	    
	        EventSource eventSource = new EventSource();
	        eventSource.addObserver(obs1);
	        eventSource.addObserver(obs2);
	        eventSource.dataChange("An Event");
    	}
	}
```

# Advantages
The subject and observers make a loosely coupled system. They do not need to know each other explicitly. We can independently add or remove observers at any time.
- Subject only knows that observer implement Observer interface. Nothing more.
- There is no need to modify Subject to add or remove observers.
- We can reuse subject and observer classes independently of each other.

# Q&A
- Can different types of observers register to one subject? => The nature and functionality of observers can be different but they all must implement the one common Observer interface which the subject support for registering and deregistering.

- Many people argue against observer pattern. Why? => Some of the logic goes as below:
	- The pattern is inherntly wrong, as Subject is well aware of all the Observers. In real life, things would rather be other way round (observers know who the subject is but subject is unaware of all the observers).
	- The loose coupling between observer and subject, at times makes it hard to understand the list of observers attached to a subject
	- https://stackoverflow.com/questions/11619680/why-should-the-observer-pattern-be-deprecated
