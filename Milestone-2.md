# Milestone 2 Report
### Kunal Kapoor - github.com/kunnapool
### Ivan Denyssevych - github.com/doorstepalligator``
### Shay Van Pelt - github.com/ShayVanPelt
### https://github.com/kunnapool/elliptic

### Introduction

The open source code used in our project is a fast elliptic curve cryptography program written in plain JavaScript. Elliptic curve cryptography is an interesting way to do public-key cryptography using the algebraic structure of an elliptic curve. This program is able to calculate this fast and reliably using JavaScript. We found this project while searching for interesting repositories without CI already setup on Google. This repository was selected because cryptography is something all we are passionate about and we could set it up and have it running quickly. In milestone 1 CI  was added without any trouble, for this milestone it was chosen because it is a great repository for refactoring. 

### Code Smells  
  
For identifying the code smells below, we used a software system called Sonarqube [1] which runs static code analysis reviews. This software highlights troublesome code and identifies smells.
  
### 1. Variable is Defined Twice in Different Scopes
  
This code smell was identified by analyzing the codebase using Sonarqube and is shown in Figure 1.0. This is an example of smelly code as a variable named the same name in different scopes may be misleading for a developer working on the code, making it less maintainable. This smell is tracked in Issue #32 and is covered by our test suite.




Figure 1.0

2. Unnecessary and Misleading Comments
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.1. This is an example of a code smell as commenting in code usually suggests that the code is not readable and should be refactored. In this case, the comments are in fact completely misleading. Our hypothesis is that they are relics of older code that has been either deleted or relocated in the codebase. There are a few other trivial unnecessary comments too. These should also be removed.This smell is tracked in Issue #23 and is covered by our test suite.

Figure 1.1


3. Assignment of Variable in Conditional Statement
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.3. This is smelly code because assignments within conditional statements are hard to read and increase the probability of bugs in future additions; a future developer may mistake this assignment “=” with the binary operator “==” which will still compile but break the code. Identifying this issue may be tedious as this change is very hard to notice without close examination. These assignments are considered bad practice and should be avoided. This smell is tracked in Issue #22 and is covered by our test suite.


Figure 1.2
4. Poor Location of Variable Declaration
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.4. This is smelly code as the variable is declared within a for loop and is referenced outside of the loop. This is bad practice because variables should never be used outside of their scope. This is a recipe for future bugs and should be fixed immediately. This smell is tracked in Issue #20 and is covered by the test suite.


Figure 1.3
5.Function Exceeds Cognitive Complexity Limit
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.4. This is smelly code as functions with high cognitive complexity are difficult to understand. This increases the risk of an engineer misinterpreting the code and causing code-breaking bugs. Sonarqube’s limit for cognitive complexity is 15 0 this function exceeds this limit with a cognitive complexity of 16. This smell is considered critical and should be refactored immediately. This smell is tracked in Issue #21 and is covered by our test suite.

Figure 1.4
Testing Code
This code base contains a test suite that runs each subsection of the codebase that contains smelly code. In the previous milestone, we have set up GitHub actions that run this test suite upon every merge to make sure any changes have not broken the code. The Coverage of this test suite covers all of the refactors that we made




Refactoring
The numbers below coincide with the numbering of the smells displayed in the previous section of this document
Refactoring 1
The plan for this refactoring is as follows: open the file which contains the function “defineCurve” in VSCode. Next, rename “curve” to the new variable name “new_curve”. This short but effective solution resolves the code smell of defining the same variable in different scopes. Figure 2.0 shows this refactoring after completion. The merit of this refactoring is non-essential as it doesn’t provide any functional change to the code, but improves the styling nevertheless. Figure 2.1 shows the Github Action we set up to test the code, and it is passing.


Figure 2.0

Figure 2.1




Refactoring 2 


For this refactoring Short.js was opened in VScode. There were multiple lines of outdated comments left that were replaced or deleted. This is a simple and  easy way to update this file.
Figure 2.3 shows the updated code after refactoring. The merit for this refractor is non-essential as it does not  add or improve  any functionality but it does make the comments less confusing.





























Refactoring 3
Refactoring 4
Refactoring 5








Team Work Log

Name:
Task:
Time (hours)
Shay Van Pelt
Refactoring
Report Section 1
Report Section 2
Review & Editing
Uploading to Wiki
1
1.5
1
2
0.5
Ivan Denyssevych
Refactoring
Report Section 2
Report Section 3
Report Section 4
Review & Editing
1.5
1.5
1
1
2
Kunal Kapoor
Refactoring
Report Section 2
Report Section 4
Review & Editing
2
1
1
2



REFERENCES
[1] Sonarqube: https://www.sonarqube.org/
