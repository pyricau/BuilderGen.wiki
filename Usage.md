This page describes how to use the BuilderGen API.

## Intro
Now that your project is [configured](Configure) to use BuilderGen, let's have fun with it! 

The API is quite simple :

* Add ```@Buildable``` to any class you wish.
* A builder is automatically created for this class.

## More details
Suppose you have a Person class, that you annotate with ```@Buildable```:

	@Buildable
	public class Person {
	
	    private final int age;
	    private final String name;
	
	    Person(String name, int age) {
	        this.name = name;
	        this.age = age;
	    }
	    // [...]
	}

BuilderGen automatically generates a PersonBuilder, and you can now do the following: 

    PersonBuilder builder = PersonBuilder.create();
    Person john42 = builder.name("John Smith").age(42).build(); // john42 has name "John Smith" and age 42.
    Person john69 = builder.age(69).build(); // john69 has name "John Smith" and age 69.

You could also instantiate PersonBuilder using its public constructor : ```PersonBuilder builder = new PersonBuilder();``` (matter of taste).

The ```@Buildable``` class should have at least one accessible constructor (public, protected, or default => not private).

## @Build
If the class has multiple accessible constructors, you should annotate the one to use with @Build.

	@Buildable
	public class Person {
	
	    private final int age;
	    private final String name;
	    
  	    @Build
	    Person(String name, int age) {
	        this.name = name;
	        this.age = age;
	    }

	    Person(int age) {
	        this.name = "Anonymous";
	        this.age = age;
	    }
	    // [...]
	}
## ```Builder``` interface

The generated builders implement the ```Builder<T>``` interface, which defines a ```T build()``` method.

This allow you to manipulate multiple builders at the same time (for whatever crazy reason you might want to do this) :

	public class BuilderInterfaceExample {
		public <T> List<T> buildMultipleInstances(Builder<T> builder, int numberOfInstances) throws Exception {
			List<T> instances = new ArrayList<T>();
			for (int i = 0; i < numberOfInstances; i++) {
				instances.add(builder.build());
			}
			return instances;
		}
	}