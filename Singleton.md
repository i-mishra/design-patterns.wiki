# About
The singleton pattern is a design pattern that restricts the instantiation of a class to single object only. An implementation of the singleton pattern must:
    - ensure that only one instance of the singleton class ever exists; and
    - provide global access to that instance.
Typically, this is done by:
    - declaring all constructors of the class to be private; and
    - providing a static method that returns a reference to the instance.

# Flawed Approach 1
```
class Singleton 
{ 
    private static Singleton obj; 

    // private constructor to force use of 
    // getInstance() to create Singleton object 
    private Singleton() {} 
  
    public static Singleton getInstance() 
    { 
        if (obj==null) 
            obj = new Singleton(); 
        return obj; 
    } 
} 
```
**Problem:** It is not thread safe. 
# Flawed Approach 2
```
class Singleton 
{ 
    private static Singleton obj; 
    private Singleton() {} 
  
    // Only one thread can execute this at a time 
    public static synchronized Singleton getInstance() { 
        if (obj==null) 
            obj = new Singleton(); 
        return obj; 
    } 
} 
```
**Problem**: Here, synchronization would come into play for every call to getInstance() method which is expensive and may decrease the performance of your program. However if performance of getInstance() is not critical for your application this method provides a clean and simple solution.

# Eager initialization approach:
```
class Singleton 
{ 
    private static Singleton obj = new Singleton();   
    private Singleton() {} 
    public static Singleton getInstance(){ 
        return obj; 
    } 
} 
```
Eager initialization; Best approach if lazy-initialization is not mandatory; Use this method only when your singleton class is light and is used throughout the execution of your program.

# Lazy initialization approach
```
class Singleton 
{ 
    //volatile - value of a variable must never be cached, and must be read from main memory
    private volatile static Singleton obj; 
    private Singleton() {} 
  
    public static Singleton getInstance() 
    { 
        if (obj == null) 
        { 
            // To make thread safe 
            synchronized (Singleton.class) 
            { 
                // check again as multiple threads 
                // can reach above step 
                if (obj==null) 
                    obj = new Singleton(); 
            } 
        } 
        return obj; 
    } 
} 
```
Lazy loading; Synchronisation comes into picture, only for the first call.