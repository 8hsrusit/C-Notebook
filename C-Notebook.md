#------C Notebook--------

1 - ##Comment in C
```c
/*
THAT IS A COMMENT IN C
*/
```
2 - ## lib include in C

```c
#include <stdio.h>
```

3 - ##main function

```c
int main ()
{
    /*your code XD*/
}
```
----
C LANG has so many functions and this function must be in the beginning 

-NOTE : it *Represents* the **Opening** of the Code without it the program will not work!

-NOTE -2- : this function return as int (number) 

-NOTE -3- : that int *Represents* the code **Condition**

           A - 0 ==> succeeded
           B - 1 OR Above ==> failed 

-- Q : But what happens when C wants to read the contents of the string? say it want to **print** it?

-- A  ==> C needs to know where the string *ends* so we tell it where is the end 
        by insert a "\0" at the end so will be like 
          
                     puts ("When will you come?\0")


4 - printf("") function ==> just *print* text (str) ,number (int), etc...
    
    ```c
    example ==>           printf("hi everyone!")
    ```
    Q : what will happen if i use two printf?

    A : it will print the output in one line if you want it in a sperate line
        we use *line-breaker* "\n" for example
        
        ```c
        printf("hello everyone!")
        printf("Welcome!")
        ```
    this will print the out in one row to solve it:
               
               ```c
               printf("hello everyone!\n")
               printf("Welcome!")
               ```

     NOTE : printf support a special format **specifiers** which allow to output number and text formating
                      
                      ```c
                      printf("229")
                      ```

    this will not work! we need a specifiers
                     
                     ```c
                     printf("%d",229)
                     ```
-----

 ##Some of these 