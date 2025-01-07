# Create a Unit Converter in Java with GitHub Copilot

### Objective  
This activity introduces Java developers to GitHub Copilot while building a simple Unit Converter application. The activity demonstrates how Copilot assists in generating code, providing suggestions, and reducing development time. By the end of the activity, students will:
- Understand how to integrate and use GitHub Copilot in VS Code or IntelliJ
- Experience generating Java code snippets with Copilot
- Build and test a Unit Converter application using Copilot-generated code
- Learn how to refine Copilot suggestions through comments and prompts

### Project
Use GitHub Copilot to scaffold and write a simple Unit Converter console app in Java that converts length (meters ↔ feet), temperature (Celsius ↔ Fahrenheit), and weight (kilograms ↔ pounds). JUnit unit tests will also be added to verify behavior.

### Prerequisites  
- Java Development Kit (JDK) installed  
- VS Code or IntelliJ IDEA with GitHub Copilot enabled
- Active GitHub Copilot subscription

## Steps  
**Step 1: Project setup**  
- Create a new Java project
```
Scaffold a new Java console app named JavaDemo
```

**Step 2: Create a UnitConverter class**  
- Open Main.java and add a comment at the top to prompt GitHub Copilot
```
// Create an empty private UnitConverter class
```
- Press `Tab` and `Enter` to accept the generated code

**Step 3: Implement Length Conversion**  
- Within the UnitConverter class, add a comment to prompt GitHub Copilot
```
// Implement length conversion
```
- Press `Tab` and `Enter` to accept the generated code, method by method; or, press `Alt + ]` or `Alt + [` to see the next or previous suggestion. You can also press `Ctrl + Enter` to open a new tab showing multiple suggestions. To accept a suggestion, below the suggestion, click Accept suggestion NUMBER. To reject all suggestions, close the tab.

**Step 4: Implement Temperature Conversion**  
- Within the UnitConverter class, add a comment to prompt GitHub Copilot
```
// Implement temperature conversion
```

**Step 5: Implement Weight Conversion**  
- Within the UnitConverter class, add a comment to prompt GitHub Copilot
```
// Implement weight conversion
```
- Review the code and ensure that it builds

**Step 6: Implement a Client UI**  
- Within the Main class, add a comment to prompt GitHub Copilot
```
// Call conversion methods
```
- Review the code and ensure that it builds
- Run the app

**Step 6: Implement a Client UI**  
- Add a comment to guide GitHub Copilot:

```
// Create a main method to allow users to select conversion type and input values.
```