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
    The header of a PHP file may consist of several different blocks. If present, each of the blocks below MUST be separated by a single blank line and MUST NOT contain a blank line. Each block MUST be in the order listed below, although blocks that are not relevant may be omitted:
   - Opening `<?php` tag. 
   - File-level docblock. 
   - One or more declare statements. 
   - The namespace declaration of the file. 
   - One or more class-based `use` import statements. 
   - One or more function-based `use` import statements. 
   - One or more constant-based `use` import statements. 
   - The remainder of the code in the file. 






      
