# C Nested Switch

This repository contains simple and beginner-friendly C programs
to understand Nested Switch statements, their syntax,
working process, and practical examples.

---

## 🔹 What is Nested Switch in C?

Nested Switch means placing one switch statement
inside another switch statement.

👉 In simple words:
Switch inside another switch = Nested Switch.

It is used for multi-level decision making.

---

## 🔹 Why Do We Use Nested Switch?

We use nested switch when:

✔ One condition depends on another condition  
✔ We have menu and submenu structure  
✔ We need multi-level choices  
✔ We want structured decision control  

---

## 🔹 Syntax of Nested Switch

switch(expression1) {

   case value1:

   switch(expression2) {
      
   case valueA:
                // statements
                break;

   case valueB:
                // statements
                break;

   default:
                // statements
        }
        break;

  case value2:
        // statements
        break;

  default:
        // statements
}

---

## 🔹 How Nested Switch Works

1. Outer switch expression is evaluated.
2. If a case matches, its block executes.
3. Inside that block, inner switch expression is evaluated.
4. Matching inner case executes.
5. break statements stop execution at each level.

---

## 🔹 Example Program

#include<stdio.h>

int main() {

  int department = 1;
    int year = 2;

   switch(department) {

  case 1:
            printf("CSE Department\n");

  switch(year) {

  case 1:
                    printf("First Year\n");
                    break;

  case 2:
                    printf("Second Year\n");
                    break;

   default:
                    printf("Invalid Year\n");
            }
            break;

  case 2:
            printf("ECE Department\n");
            break;

  default:
            printf("Invalid Department\n");
    }

  return 0;
}

---

## 🔹 Important Notes

✔ Each switch must have its own break  
✔ case values must be constants  
✔ default block is optional but recommended  
✔ Avoid too much nesting to maintain readability  

---

## 🔹 Purpose of This Repository

✔ To understand nested switch clearly  
✔ To practice multi-level decision making  
✔ To build menu-driven programs  
✔ To compare nested switch with nested if  
✔ To strengthen C programming fundamentals  

---

# 👩‍💻 Author

Sri Dhanya  
