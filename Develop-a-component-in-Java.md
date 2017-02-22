This tutorial explains how a benchmark and a system adapter can be created using the interfaces and classes from the [core library](https://github.com/hobbit-project/core) of the HOBBIT platform.
The tutorial is structured by the components that the [platform overview](Overview) defines.
It is assumed that the benchmark is programmed in Java using Maven.

The tutorial is mainly focussing on the creation of a benchmark and its components. A reader interested in writing a system adapter should focus on the sections "[Project creation](https://github.com/hobbit-project/platform/wiki/Develop-a-component-in-Java#project-creation)", "[Components in general](https://github.com/hobbit-project/platform/wiki/Develop-a-component-in-Java#components-in-general)", "[System Adapter](https://github.com/hobbit-project/platform/wiki/Develop-a-component-in-Java#system-adapter)" and "[Execution](https://github.com/hobbit-project/platform/wiki/Develop-a-component-in-Java#execution)".

## Project creation
At first, a Java Maven project has to be created. In the pom file of this project, the following lines should be added.
```xml
	<repositories>
		<repository>
			<id>maven.aksw.internal</id>
			<name>University Leipzig, AKSW Maven2 Repository</name>
			<url>http://maven.aksw.org/repository/internal</url>
		</repository>
		<repository>
			<id>maven.aksw.snapshots</id>
			<name>University Leipzig, AKSW Maven2 Repository</name>
			<url>http://maven.aksw.org/repository/snapshots</url>
		</repository>
		...
	</repositories>

	<dependencies>
		<dependency>
			<groupId>org.hobbit</groupId>
			<artifactId>core</artifactId>
			<version>0.0.1-SNAPSHOT</version>
		</dependency>
		...
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-shade-plugin</artifactId>
				<version>2.4.3</version>
				<configuration>
					<!-- filter all the META-INF files of other artifacts -->
					<filters>
						<filter>
							<artifact>*:*</artifact>
							<excludes>
								<exclude>META-INF/*.SF</exclude>
								<exclude>META-INF/*.DSA</exclude>
								<exclude>META-INF/*.RSA</exclude>
							</excludes>
						</filter>
					</filters>
					<transformers>
						<transformer
							implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
							<manifestEntries>
								<X-Compile-Source-JDK>${maven.compile.source}</X-Compile-Source-JDK>
								<X-Compile-Target-JDK>${maven.compile.target}</X-Compile-Target-JDK>
							</manifestEntries>
						</transformer>
						<transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer" />
					</transformers>
				</configuration>
				<executions>
					<execution>
						<phase>package</phase>
						<goals>
							<goal>shade</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			...
		</plugins>
		...
	</build>
```

The lines add the AKSW repository containing the core library. Additionally, the shaded plugin is added which is used to create a jar file that contains the code of the project as well as all its dependencies.

## Components (in general)

### The Component interface

A single benchmark comprises several components (as described in the [platform overview](platform-overview)) and a system adapter can be seen as a single component as well. All these components should implement the `org.hobbit.core.components.Component` interface. It defines the following methods.
```java
	public void init() throws Exception;
	
	public void run() throws Exception;
	
	public void close() throws IOException;
```
The typical work flow of these components is straight forward and can be seen by inspecting the `ComponentStarter ` class that is used to execute the components.

```java
public class ComponentStarter {

	public static void main(String[] args) {
	    ...
		Component component = null;
		boolean success = true;
		try {
			component = createComponentInstance(args[0]);
			// initialize the component
			component.init();
			// run the component
			component.run();
		} catch (Throwable t) {
			LOGGER.error("Exception while executing component. Exiting with error code.", t);
			success = false;
		} finally {
			IOUtils.closeQuietly(component);
		}

		if (!success) {
			System.exit(ERROR_EXIT_CODE);
		}
    }
	
	...
}
```
After its creation, the component instance is initialized. Then, its `run` method is called before its `close` method is called inside the `finally` block.

Apart from this work flow, the example shows the following important features of a component
* The component can be instantiated by using only its class name. Thus, it has to offer a constructor that needs no parameters.
* If a component encounters a severe error (in the code above such an error is indicated by an uncatched `Throwable` or `Exception`) the process is exited with an error code. However, some components might have more than one thread. If another thread than the main thread needs to be able to close the complete process by calling `System.exit(ERROR_EXIT_CODE)` this thread should call the `close` method of the component before to make sure that connections that a component might have end up in an undefined state.

The implementation of a typical component might extend an already existing abstract component implementation. However, in most cases it looks like the following:

```java
public class ExampleComponent extends SomeAbstractExampleComponent {

	public ExampleComponent() {
		/* In most cases the constructor is empty. It is better to execute
		 * the needed commands for the class initialization inside the 
		 * init method since the super classes should be initialized before
		 * your class is initializing itself (and might use functionalities
		 * of a super class).
		 */
	}

    @Override
	public void init() throws Exception {
        // Always init the super class first!
        super.init();
		
		// Your initialization code comes here
		...
    }

    @Override
	public void run() throws Exception {
		// Your component execution code comes here
		...
    }

    @Override
	public void close() throws IOException {
		// Free the resources you requested here
		...
		
        // Always close the super class after yours!
        super.close();
    }
}
```

### Using the command queue

The abstract classes offer an easy usage of the [command queue](Command-Queue). In most cases, a direct usage of the command queue shouldn't be necessary. However, the abstract classes offer the following methods to send a message to the command queue:

```java
protected void sendToCmdQueue(byte command) throws IOException;

protected void sendToCmdQueue(byte command, byte data[]) throws IOException;

protected void sendToCmdQueue(byte command, byte data[], BasicProperties props) throws IOException;
```

It can be seen that the methods take the byte of the command that should be send as well as the optional data that can be added to the message. The last method accepts a `BasicProperties` instance with which the communication can be configured in more detail. However, in nearly all cases these properties are not needed.

Commands that are received by a component can be handled by overriding the `receiveCommand` method.
```java
@Override
public void receiveCommand(byte command, byte[] data) {
    // handle command

    // call method of super class!
    super.receiveCommand(command, data);
}
```
It is highly recommended to call the super class at the end of the method to make sure that the abstract classes are working as expected.

### Creating and stopping containers

As described in the [general hints on components](https://github.com/hobbit-project/platform/wiki/General-hints-on-components#creating-containers) the platform offers the creation of additional Docker containers. This functionality is used by the benchmark controller to create the other benchmark components. In the same way, it can be used by the system adapter to create multiple instances of the system or by any other component to create containers if they are required. The abstract classes for the components ease this by offering the following methods.

```java
protected String createContainer(String imageName, String[] envVariables);

protected void stopContainer(String containerName);
```
Note that the `createContainer` method returns the name of the created container that serves as the host name in the virtual network.

## Data Generator
The data generator is the component that creates the dataset the benchmark is using. It is described [here](data-generator-component).

```java
public class ExampleDataGenrator extends AbstractDataGenerator {

    @Override
    public void init() throws Exception {
        // Always init the super class first!
        super.init();
		
		// Your initialization code comes here...
    }
	
    @Override
	protected void generateData() throws Exception {
		// Create your data inside this method. You might want to use the
		// id of this data generator and the number of all data generators
		// running in parallel.
		int dataGeneratorId = getGeneratorId();
		int numberOfGenerators = getNumberOfGenerators();
	
		byte[] data;
		while(notEnoughDataGenerated) {
			// Create your data here
			data = ...
			
			// the data can be sent to the task generator(s) ...
			sendDataToTaskGenerator(data);
			// ... and/or to the system
			sendDataToSystemAdapter(data);
		}
	}

    @Override
	public void close() throws IOException {
		// Free the resources you requested here
		...
		
        // Always close the super class after yours!
        super.close();
    }

}
```

## Task Generator
The task generator is the component that creates tasks based on the incoming data. It is described [here](task-generator-component).

```java
public class ExampleTaskGenrator extends AbstractTaskGenerator {

    @Override
    public void init() throws Exception {
        // Always init the super class first!
        super.init();
		
		// Your initialization code comes here...
    }
	
    @Override
	protected void generateTask(byte[] data) throws Exception {
		// Create tasks based on the incoming data inside this method.
		// You might want to use the id of this task generator and the
		// number of all task generators running in parallel.
		int dataGeneratorId = getGeneratorId();
		int numberOfGenerators = getNumberOfGenerators();
		
		// Create an ID for the task
		String taskId = getNextTaskId();
		
		// Create the task and the expected answer
		byte[] taskData = ...;
		byte[] expectedAnswerData = ...;
	
		// Send the task to the system (and store the timestamp)
		long timestamp = System.currentTimeMillis();
		sendTaskToSystemAdapter(taskId, taskData);
		
		// Send the expected answer to the evaluation store
		sendTaskToEvalStorage(taskId, timestamp, expectedAnswerData);
	}

    @Override
	public void close() throws IOException {
		// Free the resources you requested here
		...
		
        // Always close the super class after yours!
        super.close();
    }

}
```
Note, that the `generateTask(byte[] data)` method is called with the data that has been received in one single message coming from a data generator.


## Evaluation Module
The evaluation module is the component that evaluates the results that have been received from the benchmarked system. It is described [here](evaluation-module-component).

```java
public class ExampleEvaluationModule extends AbstractEvaluationModule {

    @Override
    public void init() throws Exception {
        // Always init the super class first!
        super.init();
		
		// Your initialization code comes here...
    }
	
    @Override
	protected void evaluateResponse(byte[] expectedData, byte[] receivedData, long taskSentTimestamp, long responseReceivedTimestamp) throws Exception {
		// evaluate the given response and store the result, e.g., increment internal counters
		...
	}
	
    @Override
	protected Model summarizeEvaluation() throws Exception {
		// All tasks/responsens have been evaluated. Summarize the results,
		// write them into a Jena model and send it to the benchmark controller.
		Model model = createDefaultModel();
		Resource experimentResource = mode.getResource(experimentUri);
		model.add(experimentResource , RDF.type, HOBBIT.Experiment);
		...
		return model;
	}

    @Override
	public void close() throws IOException {
		// Free the resources you requested here
		...
		
        // Always close the super class after yours!
        super.close();
    }

}
```

## Benchmark Controller
The benchmark controller is used to create and orchestrate all other components needed to execute the benchmark. It is described [here](benchmark-component).

Note that for the creation of benchmark components it is recommended to use the methods that are offered for the different types of components instead of using the more general `createContainer` method. This is caused by internal states of the `AbstractBenchmarkController` class that for example tracks the number of data generators that it has created.

```java
public class ExampleBenchmarkController extends AbstractBenchmarkController {


    @Override
    public void init() throws Exception {
        super.init();

		// Your initialization code comes here...

		// You might want to load parameters from the benchmarks parameter model
		NodeIterator iterator = benchmarkParamModel.listObjectsOfProperty(benchmarkParamModel
                    .getProperty("http://example.org/myParameter"));
		
		// Create the other components

		// Create data generators
		String dataGeneratorImageName = "example-data-generator";
		int numberOfDataGenerators = ...;
		String[] envVariables = new String[]{"key1=value1", ...};
		createDataGenerators(dataGeneratorImageName, numberOfDataGenerators, envVariables);
		
		// Create task generators
		String taskGeneratorImageName = "example-task-generator";
		int numberOfTaskGenerators = ...;
		envVariables = new String[]{"key1=value1", ...};
		createTaskGenerators(taskGeneratorImageName, numberOfTaskGenerators, envVariables);
		
		// Create evaluation storage
        createEvaluationStorage();
		
		// Wait for all components to finish their initialization
		waitForComponents();
    }

    @Override
    protected void executeBenchmark() throws Exception {
        // give the start signals
        sendToCmdQueue(Commands.TASK_GENERATOR_START_SIGNAL);
        sendToCmdQueue(Commands.DATA_GENERATOR_START_SIGNAL);

        // wait for the data generators to finish their work
        waitForDataGenToFinish();

        // wait for the task generators to finish their work
        waitForTaskGenToFinish();

        // wait for the system to terminate
        waitForSystemToFinish();

		// Create the evaluation module
		String evalModuleImageName = "example-eval-module";
		String[] envVariables = new String[]{"key1=value1", ...};
		createEvaluationModule(evalModuleImageName, envVariables);

        // wait for the evaluation to finish
        waitForEvalComponentsToFinish();

        // the evaluation module should have sent an RDF model containing the
        // results. We should add the configuration of the benchmark to this
        // model.
        // this.resultModel.add(...);

		// Send the resultModul to the platform controller and terminate
		sendResultModel(resultModel);
	}

    @Override
	public void close() throws IOException {
		// Free the resources you requested here
		...
		
        // Always close the super class after yours!
        super.close();
    }

}
```

## Execution
For the creation of Docker images docker files have to be created. Let's assume that the example project has been compiled and the shaded plugin generated the file `target/example-1.0.0.jar`.
```
FROM java

ADD target/example-1.0.0.jar /example/example-1.0.0.jar

WORKDIR /example

CMD java -cp example.jar org.hobbit.core.run.ComponentStarter org.example.ExampleDataGenerator
```
This docker file tells Docker
* that the image extends a container in which a Java program can be run, 
* that the generated jar file should be copied to the `example` directory,
* that this directory is our working directory and
* that it should execute the `ComponentStarter` that will load our component (in this example it is the `ExampleDataGenerator`)

## System Adapter
The system adapter implements the API defined by the benchmark and enables the communication between the benchmark and the benchmarked system. The system adapter might be part of the same Docker container as the system or located in a different container. Since the system adapter can [create additional containers](https://github.com/hobbit-project/platform/wiki/General-hints-on-components#creating-containers) both variants are supported by the Hobbit platform.

```java
public class ExampleSystemAdapter extends AbstractSystemAdapter {

    @Override
    public void init() throws Exception {
        super.init();

        // Your initialization code comes here...

        // You can access the RDF model this.systemParamModel to retrieve meta data about this system adapter
    }

    @Override
    public void receiveGeneratedData(byte[] data) {
        // handle the incoming data as described in the benchmark description
	}

    @Override
    public void receiveGeneratedTask(String taskId, byte[] data) {
        // handle the incoming task and create a result
        byte[] result = ...;

		// Send the result to the evaluation storage
		sendResultToEvalStorage(taskId, result);
	}

    @Override
	public void close() throws IOException {
        // Free the resources you requested here
		...
		
        // Always close the super class after yours!
        super.close();
    }

}
```