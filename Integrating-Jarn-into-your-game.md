## Loading your Yarn file

**Note:** _Only the .txt format is supported_

To start using Jarn in your project, you first must create two objects; the [YarnTree](https://mini2dx.github.io/jarn/javadoc/1.0.0/org/mini2Dx/yarn/YarnTree.html) and the [YarnState](https://mini2dx.github.io/jarn/javadoc/1.0.0/org/mini2Dx/yarn/YarnState.html). The YarnTree stores the parsed Yarn file while the YarnState stores the current game state.

```java
YarnTree yarnTree = new YarnTree();
YarnState yarnState = new YarnState();
```

Next, you'll need to load your Yarn file using a [Reader](https://docs.oracle.com/javase/7/docs/api/java/io/Reader.html) instance.

```java
//Load from file
yarnTree.load(new BufferedReader(new FileReader("yarn-file.txt")));

//Load from classpath
yarnTree.load(new InputStreamReader(YarnParserTest.class.getResourceAsStream("/classpath-file.txt")));
```

## Creating an execution listener

You'll need a object to listen to the execution of the Yarn tree. To do this, implement the [YarnExecutionListener]() interface.

```java
public class ExampleListener implements YarnExecutionListener {
	@Override
	public void onYarnCommand(String command) {
		//Called when a command is reached
	}

	@Override
	public void onYarnLine(String character, String text) {
		//Called when a line of dialogue is reached
	}

	@Override
	public void onYarnOptionGroup(YarnOptionGroup optionGroup) {
		//Called when the player must select an option
		//Note: There may be only one option.
	}

	@Override
	public void onYarnTreeEnd(YarnNode yarnNode) {
		//Called when execution has reached the end of a tree
	}
}
```

Then register your listener with the YarnTree.

```java
yarnTree.addListener(new ExampleListener());
```

## Starting and advancing the Yarn tree

First set the node you wish to start at.

```java
yarnState.setCurrentNode("Start");
```

Then, anytime you want to advance the dialogue, call the resume method.

```java
yarnTree.resume(yarnState);
```

Your listener will receive notifications as the YarnTree progresses.

## Getting Yarn variable values in Java
It is possible to get Yarn variables in your Java code.

Yarn variables are stored in the YarnState object as [YarnVariable](https://mini2dx.github.io/jarn/javadoc/1.0.0/org/mini2Dx/yarn/variable/YarnVariable.html) instances.

```java
//Note: May be null if the variable is null
YarnVariable variable = yarnState.get("$keys");
```

It is then possible to check the type of the variable and cast to the correct instance.

```java
switch(variable.getType()) {
case BOOLEAN:
	BooleanVariable booleanVariable = (BooleanVariable) variable;
	System.out.println(booleanVariable.getValue());
	break;
case NUMBER:
	NumberVariable numberVariable = (NumberVariable) variable;
	System.out.println(numberVariable.getValue());
	break;
case STRING:
	StringVariable stringVariable = (StringVariable) variable;
	System.out.println(stringVariable.getValue());
	break;
}
```

## Setting Yarn variable values in Java

It is also possible to set the Yarn variable value through Java.

```java
yarnState.put("$keys", 8);
yarnState.put("$door_unlocked", false);
yarnState.put("$message", "Hello!");
yarnState.putNull("$nullVariable");
```