# Creating a new Nimrod/OK module

This guide will attempt to guide you through the creation of a new Nimrod/OK module.

First things first, what is a "module" in terms of Nimrod/OK?

*  _A module is a collection of optimisation algorithms that can be used by Nimrod/OK in a workflow._


Creating a new Nimrod/OK module is pretty simple:
1. Create a new algorithm implementation, let's call it __Algorithm1Implementation__.
1. Take the code for __Algorithm1Implementation__, __ModuleDefinition.java__ and __Algorithm1Definition.java__ and compile them into a JAR called __module.jar__.
2. Change the extension from __.jar__ to __.nimjar__
3. Create a folder called __nimrodok-modules__ on the classpath.
4. In it, create a new folder called __mynimrodokmodule__
5. In __mynimrodokmodule__, create a file called __module.properties__
6. Fill it with:
```
module.mainClass = com.example.mynimrodokmodule.ModuleDefinition
module.classPath = module.nimjar
```
7. Run Nimrod/OK

### ModuleDefinition.java
```
package com.example.mynimrodokmodule;

import au.edu.uq.rcc.nimrod.optim.IAlgorithmDefinition;
import au.edu.uq.rcc.nimrod.optim.modules.Author;
import au.edu.uq.rcc.nimrod.optim.modules.INimrodOKModule;

public class ModuleDefinition implements INimrodOKModule {

	@Override
	public String getName() {
		return "My Nimrod/OK Module";
	}

	@Override
	public Author[] getAuthors() {
		return new Author[]{
			new Author("Firstname Lastname", "myemail@example.com", "My Organisation")
		};
	}

	@Override
	public IAlgorithmDefinition[] getAlgorithms() {
		return new IAlgorithmDefinition[]{new Algorithm1Definition()};
	}

}
```

### Algorithm1Definition.java

```
package com.example.mynimrodokmodule;

import au.edu.uq.rcc.nimrod.optim.Configuration;
import au.edu.uq.rcc.nimrod.optim.IAlgorithmDefinition;
import au.edu.uq.rcc.nimrod.optim.INimrodReceiver;
import au.edu.uq.rcc.nimrod.optim.NimrodOKException;
import au.edu.uq.rcc.nimrod.optim.OptimPoint;
import au.edu.uq.rcc.nimrod.optim.PopulationBaseAlgorithm;
import au.edu.uq.rcc.nimrod.optim.Properties;
import au.edu.uq.rcc.nimrod.optim.TrajectoryBaseAlgorithm;

public class Algorithm1Definition implements IAlgorithmDefinition {

	private static final int DEFAULT_PROPERTY_1 = 500;
	private static final int DEFAULT_PROPERTY_2 = 500;

	private static final Properties PROPERTIES;

	static {
		PROPERTIES = new Properties();
		PROPERTIES.setProperty("algo1.property1", Integer.toString(DEFAULT_PROPERTY_1));
		PROPERTIES.setProperty("algo1.property2", Integer.toString(DEFAULT_PROPERTY_2));
	}

	@Override
	public String getUniqueName() {
		return "MYALGORITHM_1";
	}

	@Override
	public String getPrettyName() {
		return "My Algorithm 1";
	}

	@Override
	public PopulationBaseAlgorithm createPopulationInstance(OptimPoint[] initialPopulation, Configuration config, INimrodReceiver receiver) throws NimrodOKException {
		throw new UnsupportedOperationException();
	}

	@Override
	public TrajectoryBaseAlgorithm createTrajectoryInstance(OptimPoint startingPoint, Configuration config, INimrodReceiver receiver) throws NimrodOKException {
		try {
			return new Algorithm1Implementation(startingPoint, config, receiver);
		} catch(Throwable e) {
			throw new NimrodOKException(e.getMessage());
		}
	}

	@Override
	public int getSupportedObjectiveCount() {
		return Integer.MAX_VALUE;
	}

	@Override
	public Properties getDefaultProperties() {
		return PROPERTIES;
	}

	@Override
	public boolean isTrajectoryBased() {
		return false;
	}

	@Override
	public boolean isPopulationBased() {
		return true;
	}
}

```

## Discovery and Instantiation Process

This describes the module discovery and instantiation process that Nimrod/OK uses. It is recommended to know this, as it will assist in
debugging any module instantiation errors that may occur.

* Upon first instantiation of the optimisation actor, it will scan the classpath for any folders named  __nimrodok-modules__.
* For each folder named __nimrodok-modules__, list all child directories and search them for a file named __module.properties__
	* This file is a standard java __.properties__ file and is treated as such.
	* This file is required to have two keys:
		* _module.mainClass_ - The fully-qualified class name of the main module class.
		This class must implement the _INimrodOKModule_ inteface.
		* _module.classpath_ - A semicolon-separated (;) list of paths (relative to the module directory) that make up the classpath required for the module to function.
* If a __module.properties__ files is not found, ignore. If it is found, create a new __URLClassLoader__ is instantiated with the paths in the _module.classpath_ key.
	* **WARNING**: If including JAR files in your module, it is __strongly__ recommended to change
	their extension to something else (such as _.nimjar_) in order to stop Kepler loading them automatically. Otherwise, package conflicts may occur when different modules (or perhaps even Kepler itself) require different version of the same package.
		* This process is easily automatable in build scripts.
* Using the new class loader, Nimrod/OK will attempt to instantiate the class specified in _module.mainclass_.
* If this is successful, the algorithms will be queried and registered with the optimisation actor.