# Create a Document in Markdown with GitHub Copilot

### Objective  
This activity introduces students how to use GitHub Copilot to create and format a GitHub Copilot training agenda and outline using markdown. Copilot will do all of the work and make the process smooth by offering smart suggestions and real-time guidance.

### Prerequisites  
- Visual Studio Code with GitHub Copilot enabled
- GitHub Copilot extension(s) installed
- Ensure markdown is enabled in GitHub Copilot Settings
- Active GitHub Copilot subscription

## Steps  
**Step 1: Project setup**  
- Ask GitHub Copilot Chat to scaffold a new Markdown project
```
@workspace /new empty workspace named Markdown with a README.md
```
**Step 2: Begin Creating the README**  
- Open the default README.md and clear any existing content
- Open GitHub Copilot Chat and start a new chat
- Ask for markdown assistance to use as a cheat sheet
```
Show some common techniques of styling in markdown
```
**Step 3: Let GitHub Copilot Create Your Learning Objectives**  
- Add a comment at the top of the file
```
<!--
This document provides the learning objectives for a 3-hour "Introduction to GitHub Copilot" workshop.
-->
```
- Press `Tab` and `Enter` to accept the generated text, line by line; or, press `Alt + ]` or `Alt + [` to see the next or previous suggestion. You can also press `Ctrl + Enter` to open a new tab showing multiple suggestions. To accept a suggestion, below the suggestion, click Accept suggestion NUMBER. To reject all suggestions, close the tab.
- Press `Esc` once the agenda has been created
- Press `Ctrl + Shift + V` to view the markdown

**Step 4: Let GitHub Copilot Create Your Agenda**  
- Add a comment at the bottom of the file
```
<!--
Add a sample agenda without detail
-->
```
- Accept any interesting content

**Step 5: Make the Agenda More Interesting**  
- Press `Ctrl + I` and Ask Copilot
```
Make the Agenda sound more exciting
```
- Accept any interesting content and make any other edits

**Step 6: Let GitHub Copilot Create Your Outline**  
- Add a comment at the bottom of the file
```
<!--
Add a sample outline with detail
-->
```
- Accept any interesting content and make any other edits

**Step 7: Add celebrity endorsements**  
- Add a comment at the bottom of the file
```
<!--
Add a few endorsements for this training course by well-known AI thought leaders. Use actual names.
-->
```
- Accept any interesting content and make any other edits

<!--
Create a table of instructors with the following columns:
-Name <tab> <tab>
-->