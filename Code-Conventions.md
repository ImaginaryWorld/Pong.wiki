**Here's will be some information about our code conventions.**

I've searched some for some formal methods of code's formatting, but I guess everyone just doing it as they get used to. And also we have Java Code Conventions (http://www.oracle.com/technetwork/java/codeconventions-150003.pdf), with some complicated rules... So I think I'll just put some of them here to create a basis, and the rest we will add later.



**1. Files.**

 * Files longer than 2000 lines are cumbersome and should be avoided.
 * File name should starts with uppercase letter. If we need to add more words in file's name we're writing them as one, but each one starts with uppercase anyway (example "File", "SomeFile", "SomeVeryBigFile", etc.).
 * This rules not acting on the assets files (such as pictures or sounds). They can be any suitable size and name.

**2. Imports**

 (under development for now)

**3. Comments**

 * Each comment starts with a new line (nothing should be before comment in this line)

    Not correct:


       `int i; /*                                              `  
       ` * Some comment.                                 `  
       ` * I just want to say how good are programm is! `  
       ` * Blah.                                        `  
       ` * Blah, blah.                                  `  
       ` * Blah, blah, blah, blah.                      `  
       ` */                                             `  

    Correct:

     `   int i;`  
       `/*      `                                         
       ` * Some comment.                                 `  
       ` * I just want to say how good are programm is! `  
       ` * Blah.                                        `  
       ` * Blah, blah.                                  `  
       ` * Blah, blah, blah, blah.                      `  
       ` */                                             `  

 * Each comment's sentence starts with capital letter (also better to use punctuation).


       `/*                                              `   
       ` * Some comment.                                 `   
       ` * I just want to say how good are programm is! `  
       ` * Blah.                                        `  
       ` * Blah, blah.                                  `  
       ` * Blah, blah, blah, blah.                      `  
       ` */                                             `  



 * Adding comments strictly _before_ described statement.


       ` // Some comment.`  
        `class DescribedStatement {`  
        `..`  
        `......`  
        `...`  
        `}`  

 * If you need _only one line_ - use //.

       ` // Some comment.`  
        `void describedMethod {`  
        `..`  
        `......`  
        `...`  
        `}` 

 * If you need _more than one line_ (if you comment is too long or just to express your thoughts better) - use block comments like in example above.

         /*    
          * Some comment.   
          * I need more lines!  
          * I said MORE lines!!    
          * And thats not the end.   
          * Ok, I said everything.  
          */  
          void describedMethod {  
          ..  
          ......  
          ...  
          }     

**4. Classes**

 (under development for now)

**5. Methods**

 (under development for now)

**6. Fields**

 (under development for now)

**7. Lines**

 (under development for now)

**8. Arithmetic**

 (under development for now)

**9. For, while statements**

 (under development for now)

**10. If-else, swith-case statements**

 (under development for now)

**11. Try/catch statements**

 (under development for now)


*******
Of course thats not everything, so new paragraphs will be created as we will need them here.