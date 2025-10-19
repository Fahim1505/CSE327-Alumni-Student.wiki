# Coding Standards in PHP
## Author:
#### _Ahnaf Nafim Shiraj_
###
***
This section of the standard comprises what should be considered the standard coding elements that are required to ensure a high level of technical interoperability between shared PHP code. Coding standards and guidelines ensure consistent, readable, and maintainable code, promoting efficient development and error detection. They standardize naming, indentation, and documentation practices, reducing complexity and facilitating code reuse. Adhering to these practices enhances overall software quality and development efficiency. 
***
1. **General**
     + **1.1: Files**

         + **PHP Tags**
           * PHP code MUST use the long `<?php ?>` tags or the short-echo `<?= ?>` tags; it MUST NOT use the other tag variations.
           * The closing `?>` tag MUST be omitted from files containing only PHP. 

         + **Character Encoding**

           - PHP code MUST use only UTF-8 without BOM.
         + **File Format**

           - All PHP files MUST use the Unix LF (linefeed) line ending only.
           - All PHP files MUST end with a non-blank line, terminated with a single LF. 
     + 1.2: **Lines**

       - There MUST NOT be a hard limit on line length.
       - The soft limit on line length MUST be 120 characters. 
       - Lines SHOULD NOT be longer than 80 characters; lines longer than that SHOULD be split into multiple subsequent lines of no more than 80 characters each. 
       - There MUST NOT be trailing whitespace at the end of lines.
       - There MUST NOT be more than one statement per line. 

     + 1.3: **Indenting**

       - Code MUST use an indent of 4 spaces for each indent level and MUST NOT use tabs for indenting. 
     + 1.4: **Keywords and Types**

       - All PHP reserved keywords and types MUST be in lower case. 
       - Any new types and keywords added to future PHP versions MUST be in lower case.
       - Short form of type keywords MUST be used, that is, `bool` instead of `boolean`,`int` instead of `integer` etc.

***
2. **Declare Statements, Namespace, and Import Statements**
 
   - Class names MUST be declared in `StudlyCaps`. 
   - Code written for PHP 5.3 and after MUST use formal namespaces.  

     **For example:**
       ```php
       <?php
       // PHP 5.3 and later:
       namespace Vendor\Model;

       class Foo
       {
       }
       ```
    - The header of a PHP file may consist of several different blocks. If present, each of the blocks below MUST be separated by a single blank line and MUST NOT contain a blank line. Each block MUST be in the order listed below, although blocks that are not relevant may be omitted:

      - Opening `<?php` tag. 
      - File-level docblock. 
      - One or more declare statements. 
      - The namespace declaration of the file. 
      - One or more class-based `use` import statements. 
      - One or more function-based `use` import statements. 
      - One or more constant-based `use` import statements. 
      - The remainder of the code in the file. 

    + When a file contains a mix of HTML and PHP, any of the above sections may still be used. If so, they MUST be present at the top of the file, even if the remainder of the code consists of a closing PHP tag and then a mixture of HTML and PHP. 
    + When the opening `<?php` tag is on the first line of the file, it MUST be on its own line with no other statements unless it is a file containing markup outside of PHP opening and closing tags
    + Import statements MUST never begin with a leading backslash as they must always be fully qualified. 

      **The following example illustrates a complete list of all blocks, where Foobar is an example class:**
        ```php
       <?php

        /**
       *This file contains an example of coding styles.
      */

      declare(strict_types=1);

      namespace Vendor\Package;

      use Vendor\Package\{ClassA as A, ClassB, ClassC as C};
      use Vendor\Package\SomeNamespace\ClassD as D;
      use Vendor\Package\AnotherNamespace\ClassE as E;

      use function Vendor\Package\{functionA, functionB, functionC};
      use function Another\Vendor\functionD;

      use const Vendor\Package\{CONSTANT_A, CONSTANT_B, CONSTANT_C};
      use const Another\Vendor\CONSTANT_D;

      /**
      * FooBar is an example class.
      */
      class FooBar
      {
        // ... additional PHP code ...
      }
        ```

   - When wishing to declare strict types in files containing markup outside PHP opening and closing tags, the declaration MUST be on the first line of the file and include an opening PHP tag, the strict types declaration and closing tag. 

     **For example:**

       ```php
       <?php declare(strict_types=1) ?>
       <html>
       <body>
       <?php
        // ... additional PHP code ...
        ?>
     </body>
     </html
     ```
***
3. **Classes, Properties and Methods**

     + The term "class" refers to all classes, interfaces, and traits. 
     + Any closing brace MUST NOT be followed by any comment or statement on the same line. 
     + When instantiating a new class, parentheses MUST always be present even when there are no arguments passed to the constructor.  

       **For example:**

         ```php
         new Foo();

         ```
     + 3.1: **Extends and Implements**
        
       + The `extends` and `implements` keywords MUST be declared on the same line as the class name. 

       + The opening brace for the class MUST go on its own line; the closing brace for the class MUST go on the next line after the body. 

       + Opening braces MUST be on their own line and MUST NOT be preceded or followed by a blank line. 

       + Closing braces MUST be on their own line and MUST NOT be preceded by a blank line. 

         **For example:**
           ```php
           <?php

           namespace Vendor\Package;

           use FooClass;
           use BarClass as Bar;
           use OtherVendor\OtherPackage\BazClass;

           class ClassName extends ParentClass implements \ArrayAccess, \Countable
           {
            // constants, properties, methods
           }
           ```
        + Lists of implements and, in the case of interfaces, extends MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one interface per line. 

          **For example:**
            ```php 
            <?php

            namespace Vendor\Package;

            use FooClass;
            use BarClass as Bar;
            use OtherVendor\OtherPackage\BazClass;

            class ClassName extends ParentClass implements
            \ArrayAccess,
            \Countable,
             \Serializable
             {
             // constants, properties, methods
             }
             ```
     + 3.2: **Using Traits**
       - The `use` keyword used inside the classes to implement traits MUST be declared on the next line after the opening brace. 

         **For example:**
           ```php
           <?php

           namespace Vendor\Package;

           use Vendor\Package\FirstTrait;

           class ClassName
           {
           use FirstTrait;
           }
           ```
        - Each individual trait that is imported into a class MUST be included one-per-line and each inclusion MUST have its own use import statement.

          **For example:**
            ```php
            <?php

            namespace Vendor\Package;

            use Vendor\Package\FirstTrait;
            use Vendor\Package\SecondTrait;
            use Vendor\Package\ThirdTrait;

            class ClassName
            {
            use FirstTrait;
            use SecondTrait;
            use ThirdTrait;
            }
            ```
     + 3.3: **Properties and Constants**
       
       - Visibility MUST be declared on all properties. 

       - Visibility MUST be declared on all constants if your project PHP minimum version supports constant visibilities (PHP 7.1 or later). 

       - The var keyword MUST NOT be used to declare a property. 

       - There MUST NOT be more than one property declared per statement. 

       - Property names MUST NOT be prefixed with a single underscore to indicate protected or private visibility. That is, an underscore prefix explicitly has no meaning. 

       - There MUST be a space between type declaration and property name. 

       - Whatever naming convention is used SHOULD be applied consistently within a reasonable scope. That scope may be vendor-level, package-level, class-level, or method-level. 

         **The following is an example of a property declaration:**
         ```php
         <?php

         namespace Vendor\Package;

         class ClassName
         {
          public $foo = null;
          public static int $bar = 0;
          }
          ```
     + 3.4: Methods and Functions
       - Method names MUST be declared in camelCase(). 

       - Visibility MUST be declared on all methods. 

       - Method names MUST NOT be prefixed with a single underscore to indicate protected or private visibility. That is, an underscore prefix explicitly has no meaning. 

       - Method and function names MUST NOT be declared with space after the method name.  

       - The opening brace MUST go on its own line, and the closing brace MUST go on the next line following the body.  

       - There MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis. 

         **The following example illustrates a method declaration:** 
         ```php
         <?php

         namespace Vendor\Package;

         class ClassName
         {
          public function fooBarBaz($arg1, &$arg2, $arg3 = [])
          {
           // method body
          }
         }
         ```

         
          

        
        
           
          
      

     



 






      
