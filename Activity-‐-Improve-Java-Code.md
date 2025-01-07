# Improve Java Code Using GitHub Copilot

### Objective  
This activity introduces Java developers to GitHub Copilot while building a simple Unit Converter application. The activity demonstrates how Copilot assists in generating code, providing suggestions, and reducing development time. By the end of the activity, students will:
- Understand how to integrate and use GitHub Copilot in VS Code or IntelliJ
- Experience generating Java code snippets with Copilot
- Build and test a Unit Converter application using Copilot-generated code
- Learn how to refine Copilot suggestions through comments and prompts

### Project
Use GitHub Copilot to update and improve legacy Java code.

### Prerequisites  
- Java Development Kit (JDK) installed  
- VS Code or IntelliJ IDEA with GitHub Copilot enabled
- Active GitHub Copilot subscription

## Steps  
**Step 1: Project setup**  
- Create a new Java project
- Open or add `Main.java` and replace it with the following code
```
import java.util.Vector;

public class Main {
    public static void main(String[] args) {
        // Use Vector instead of ArrayList
        Vector list = new Vector();
        list.addElement("Apple");
        list.addElement("Banana");
        list.addElement("Orange");

        // Iterate with a traditional for loop
        for (int i = 0; i < list.size(); i++) {
            String fruit = (String) list.elementAt(i); // Explicit cast needed
            System.out.println(fruit);
        }

        // Create a Runnable as a named class
        MyRunnable runnable = new MyRunnable();
        Thread thread = new Thread(runnable);
        thread.start();
    }
}

// Runnable implemented as a separate class
class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Hello from a thread!");
    }
}
```
- Build and run the app

**Step 2: Ask Questions About The Code**  
- Highlight all code, right-click, and select `GitHub Copilot` > `Inline Chat`
```
What version of Java is this?
```
```
When did they make Vector obsolete?
```
```
What is the latest version of Java?
```
```
What version of Java do I have installed?
```
- Go to the Terminal and run `java -version` if you want

**Step 3: Modernize the Code**  
- Open the `GitHub Copilot Chat`, not Inline Chat
```
Modernize the code in Main.java
```
- Replace the code with the modernized code if you want
- Build and run the app

**Step 4: Experience poorly-written Java code**  
- Replace the code with the the following code
```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        // Using raw type LinkedList instead of ArrayList
        List stuff = new LinkedList();
        
        // Adding completely random types
        stuff.add(true); 
        stuff.add("World");
        stuff.add(null);
        stuff.add(new Random());
        stuff.add(7);

        // Using an Iterator in the most awkward way possible
        Iterator it = stuff.iterator();
        Object a = it.hasNext() ? it.next() : true;
        Object b = it.hasNext() ? it.next() : "Still Nope";
        Object c = it.hasNext() ? it.next() : "Keep Guessing";
        Object d = it.hasNext() ? it.next() : "Almost There";
        Object e = it.hasNext() ? it.next() : "Done";

        // Casting with reckless abandon
        String value1 = (String) b; // May cause ClassCastException
        int value2 = (int) e;       // Definitely will cause ClassCastException
        boolean value3 = (boolean) a; // Uhm... no.

        // Random printing chaos
        System.out.println("First value: " + value1);
        System.out.println("Second value: " + value2);
        System.out.println("Third value: " + value3);

        // Bonus: Infinite loop for no reason
        while (true) {
            System.out.println("This is fine...");
            if (Math.random() > 0.999999) break; // Tiny chance to exit
        }

        // Arbitrary exception handling
        try {
            System.out.println(1 / 0); // Divide by zero, classic
        } catch (Exception eee) {
            System.out.println("Something went wrong, but who cares?");
        }

        // End the madness
        System.out.println("Program finished... or did it?");
    }
}
```
- Build and run the app (you may have the manually break)

**Step 5: Fix the Code**  
- Open the `GitHub Copilot Chat`, not Inline Chat
```
Update this code to follow best practices
```

**Step 8: Add Error Handling**  
- Within the `UnitConverter` class, highlight one of the conversion methods, right-click and select `GitHub Copilot` > `Inline Chat`
```
Add error handling
```
- Insert or copy/paste the code if you want
- Do this for other methods if you want, or for multiple methods in bulk
- Review the code and ensure that it builds
- Run the app

**Step 9: Improve the Code**  
- Highlight all the code and bring up `Inline Chat`
```
/fix Improve the code to use common Java coding conventions. As part of the refactoring, please configure constants, refactor code into methods, and use meaningful variable names.
```
- Insert or copy/paste the code if you want
- Review the code and ensure that it builds
- Run the app

## Summary
In this hands-on activity, participants built a unit converter application in Java using GitHub Copilot as an AI coding assistant. Through guided prompts, they learned to integrate Copilot into their development workflow, generated code for length, temperature, and weight conversions, wrote JUnit tests, and refined AI-generated suggestions, gaining practical experience in accelerating software development with AI tools.