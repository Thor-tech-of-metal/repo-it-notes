
## Skill
A Skill in Microsoft Copilot is a reusable set of instructions that teaches Copilot how to perform a specific task consistently.

1. A simple example

Imagine you regularly ask Copilot to produce a weekly project report.
Without a Skill:
- **You need to explain:** 
- **Which information to collect.** 
- **How to structure the report.**
- **And more**

With a Skill you simply say:
```
"Create my weekly project report."
```
Copilot follows your predefined instructions and produces the report in the required format.

## Skill  file
A Skill file is a md file that defines the instructions for a specific task. It contains the following key components:
you can simplly create a folder called skills in your project and add the skill files in it using
**the copilot core-slash command. /skills:fileName**.

If my skill file is called weekly-report.md, you can create it by typing /skills:juintTesting in the copilot chat window.

```aiignore
/skills:juintTesting define test for the method called calculateSum in the /file:Calculate.java file. 
The test should cover various scenarios:

including positive numbers, negative numbers, and edge cases.
 ```
https://www.youtube.com/shorts/UTZEoTSW5cs

## Create an Skill  
We cn create a skill file using the copilot core-slash command. /create-skill 
```aiignore
/create-skill create a skill file that defines ways to create testing methods ...
```
The new skills will be created in ./github/skills folder. 

https://www.youtube.com/shorts/23SSVNTvfIw