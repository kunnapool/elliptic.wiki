# Milestone 2 Report
### Kunal Kapoor - github.com/kunnapool
### Ivan Denyssevych - github.com/doorstepalligator
### Shay Van Pelt - github.com/ShayVanPelt
### https://github.com/kunnapool/elliptic

### Introduction

The open source code used in our project is a fast elliptic curve cryptography program written in plain JavaScript. Elliptic curve cryptography is an interesting way to do public-key cryptography using the algebraic structure of an elliptic curve. This program is able to calculate this fast and reliably using JavaScript. We found this project while searching for interesting repositories without CI already setup on Google. This repository was selected because cryptography is something all we are passionate about and we could set it up and have it running quickly. In milestone 1 CI  was added without any trouble, for this milestone it was chosen because it is a great repository for refactoring. 

### Code Smells

For identifying the code smells below, we used a software system called Sonarqube [1] which runs static code analysis reviews. This software highlights troublesome code and identifies smells.
  
### 1. Variable is Defined Twice in Different Scopes
  
This code smell was identified by analyzing the codebase using Sonarqube and is shown in Figure 1.0. This is an example of smelly code as a variable named the same name in different scopes may be misleading for a developer working on the code, making it less maintainable. This smell is tracked in Issue #32 and is covered by our test suite.

![Screenshot 2022-03-18 182810](https://user-images.githubusercontent.com/86858743/159101431-79fbde0a-e0ae-48d1-b37b-4288290f2741.png)

Figure 1.0

### 2. Unnecessary and Misleading Comments
  
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.1. This is an example of a code smell as commenting in code usually suggests that the code is not readable and should be refactored. In this case, the comments are in fact completely misleading. Our hypothesis is that they are relics of older code that has been either deleted or relocated in the codebase. There are a few other trivial unnecessary comments too. These should also be removed.This smell is tracked in Issue #23 and is covered by our test suite.

![Screenshot 2022-03-18 183141](https://user-images.githubusercontent.com/86858743/159101496-38e263b5-49cb-4cda-b9fd-d7623d2df3d2.png)

Figure 1.1

### 3. Assignment of Variable in Conditional Statement
  
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.3. This is smelly code because assignments within conditional statements are hard to read and increase the probability of bugs in future additions; a future developer may mistake this assignment “=” with the binary operator “==” which will still compile but break the code. Identifying this issue may be tedious as this change is very hard to notice without close examination. These assignments are considered bad practice and should be avoided. This smell is tracked in Issue #22 and is covered by our test suite.

![Screenshot 2022-03-18 183327](https://user-images.githubusercontent.com/86858743/159101582-1bf0580a-c466-471a-82d7-de112d64704a.png)

Figure 1.2
  
### 4. Poor Location of Variable Declaration
  
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.4. This is smelly code as the variable is declared within a for loop and is referenced outside of the loop. This is bad practice because variables should never be used outside of their scope. This is a recipe for future bugs and should be fixed immediately. This smell is tracked in Issue #20 and is covered by the test suite.

![Screenshot 2022-03-18 183445](https://user-images.githubusercontent.com/86858743/159101628-4d7b7537-6658-4051-9e3f-35a890dfe9cf.png)

Figure 1.3

### 5.Function Exceeds Cognitive Complexity Limit
  
This code smell was identified by running the codebase through Sonarqube and is shown in Figure 1.4. This is smelly code as functions with high cognitive complexity are difficult to understand. This increases the risk of an engineer misinterpreting the code and causing code-breaking bugs. Sonarqube’s limit for cognitive complexity is 15 0 this function exceeds this limit with a cognitive complexity of 16. This smell is considered critical and should be refactored immediately. This smell is tracked in Issue #21 and is covered by our test suite.

![Screenshot 2022-03-18 183516](https://user-images.githubusercontent.com/86858743/159101657-3f34f424-aa31-4e7b-b951-f8d3232018dd.png)


Figure 1.4

## Testing Code
  
This code base contains a test suite that runs each subsection of the codebase that contains smelly code. In the previous milestone, we have set up GitHub actions that run this test suite upon every merge to make sure any changes have not broken the code. The changes that were made as part of the assignment didn’t cover any new “functional” changes. All changes were targeted towards refactoring code smells, and improving code quality .The Coverage of this test suite covers all of the refactors that we made




## Refactoring
  
The numbers below coincide with the numbering of the smells displayed in the previous section of this document
  
### Refactoring 1
  
The plan for this refactoring is as follows: open the file which contains the function “defineCurve” in VSCode. Next, rename “curve” to the new variable name “new_curve”. This short but effective solution resolves the code smell of defining the same variable in different scopes. Figure 2.0 shows this refactoring after completion. The merit of this refactoring is non-essential as it doesn’t provide any functional change to the code, but improves the styling nevertheless. Figure 2.1 shows the Github Action we set up to test the code, and it is passing.


![Screenshot 2022-03-18 183917](https://user-images.githubusercontent.com/86858743/159101832-bae0efb2-4c86-4538-b482-5ad53bfba2f2.png)

Figure 2.0
  
![Screenshot 2022-03-18 183926](https://user-images.githubusercontent.com/86858743/159101835-14c91946-42c6-4d5a-930e-cd5016af35c0.png)

Figure 2.1


### Refactoring 2 


For this refactoring Short.js was opened in VScode. There were multiple lines of outdated comments left that were replaced or deleted. This is a simple and  easy way to update this file.
Figure 2.2 shows the updated code after refactoring. The merit for this refractor is non-essential as it does not  add or improve  any functionality but it does make the comments less confusing.

![Screenshot 2022-03-18 183935](https://user-images.githubusercontent.com/86858743/159101840-7b4392ad-9796-45e6-bacf-a12d70b562d1.png)

Figure 2.2




### Refactoring 3

This smell had a simple fix, yet had the potential to manifest into a huge bug. To fix this smell, the ternary operator was replaced with if-else statements, where the assignment was not part of the conditional check.

![Screen Shot 2022-03-18 at 9 16 13 PM](https://user-images.githubusercontent.com/35558487/159106374-d4d35d87-8b61-4ad1-b0b0-83b7f5639446.png)

Fig. 2.3
  
### Refactoring 4

This refactoring was easy, yet important. The issue here was that the variable had been defined in the scope of the for loop, but was referenced and used outside the for loop as well. Many languages don’t support this operation since this is a very bad practice and can be very confusing (Fig 2.4)

![Screen Shot 2022-03-18 at 9 16 22 PM](https://user-images.githubusercontent.com/35558487/159106378-ccc17f2e-3f3d-4688-82ac-ffa04e38f070.png)

Fig. 2.4
     
### Refactoring 5

To fix this smell, the code was analyzed in VSCode to figure out common factors/repeated operations in the code that could be combined. This refactoring was trickier than the other ones since the task here was to reduce cognitive complexity, which needed some basic understanding of the code. After some investigating, some common, repeated steps were identified. These code blocks were doing the same steps with different sets of variables, so to reduce the cognitive complexity, this functionality was broken out into its own function. The checkLength function replaces two if checks with one (as shown in Fig. 2.3), thereby reducing the cognitive complexity by 2, bringing the value down to 14 (below the limit).

![Screen Shot 2022-03-18 at 9 16 22 PM](https://user-images.githubusercontent.com/35558487/159106382-ebfa11ba-796a-4723-91e9-e33cf40edc61.png)

Fig. 2.5

## Team Work Log

![Screen Shot 2022-03-18 at 9 19 28 PM](https://user-images.githubusercontent.com/35558487/159106458-9e071470-6c46-4d84-8a1c-8a58921c5ed9.png)


## REFERENCES
[1] Sonarqube: https://www.sonarqube.org/
