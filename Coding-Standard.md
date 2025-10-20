# **Coding Standards: (Python)**
## **Naming Conventions:**
### **Variable Name:**
We will represent our variable names using lowercase letters.
If there are multiple words, they will be joined with underscores — this is known as **_snake_case_**.  

**Example:**
id_of_student_1
total_cost

For Boolean-type variables that start with “has,” “have,” or “is,” we will use **_camelCase_** instead.  
**Example:** 
isSingle = False
hasExisted = True

### **Constants Name:**
Constants will be defined in a separate module, and we will import them into our classes when needed. They will be written in uppercase letters, and multiple words will be joined with underscores.  
**Example:**
PASSWORD
EMAIL_ID

### **Method Name:**
Method names will follow _**snake_case**_, since it is the most suitable convention for Python.  
**Example:**
```
def imtiaz_adar(hobby):
    print(f’Imtiaz loves to do {hobby}’)
```
### **Package and Module Name:**
Package and module names will also follow the _**lowercase_with_underscores**_ convention.

### **Class Name:**
We will follow the python’s preferred way to declare a class, and that is _**PascalCase**_.  
**Example:**
```
class UserAuthentication: 
    def __init__(self):  
        self.name = “Imtiaz”  
    def print_name(self):  
        print(self.name)

```
### **Exception Name:**
In Python, all exceptions are classes, so we will follow the class naming convention here as well.
However, if the exception represents an error, we should use the suffix _**“Error”**_.  
**Example:**
```
try:
    pass  
except EOFError:
    print(‘Error’)
```
### **Indentation:**
We would use 4 space/ 1 Tab per indentation level.  
**Example:**
```
if age >=18:
    print(‘Congratulations’)
    print(‘Bye’)
```

<img width="1568" height="auto" alt="display" src="https://github.com/user-attachments/assets/b179a2f6-49ce-44f1-a5e3-fe1b2d5e381b" />