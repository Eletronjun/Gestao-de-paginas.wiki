# Summary

[1. Overview](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#1-overview)

[2. General](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#2-general)

[2.1. Files](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#21-files)

[2.2. Line](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#22-line)

[2.3. Indenting](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#23-indenting)

[2.4. Keywords and True/False/Null](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#24-keywords-and-truefalsenull)

[3. Class Constants, Properties, and Methods](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#3-class-constants-properties-and-methods)

[3.1. Extends and Implements](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#31-extends-and-implements)

[3.2. Constants](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#32-constants)

[3.3 Properties](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#33-properties)

[3.4 Methods](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#34-methods)

[3.5. Method Arguments](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#35-method-arguments)

[3.6. Abstract, final, and static](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#36-abstract-final-and-static)

[4. Control Structures](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#4-control-structures)

[4.1. if, elseif, else](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#41--if-elseif-else)

[4.2. switch, case](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#42-switch-case)

[4.3. while, do while](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#43-while-do-while)

[4.4. for](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#44-for)

[4.5. foreach](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#45-foreach)

[4.6. try, catch](https://github.com/Eletronjun/Gestao-de-paginas/wiki/Code-Stylesheet#46-try-catch)

1. Overview
-----------

Every convention adopted here was based on the [PSR-2](http://www.php-fig.org/psr/psr-2/)
- Class names MUST be declared in `StudlyCaps`.
- Class constants MUST be declared in all upper case with underscore separators.
- Method names MUST be declared in `camelCase`
- Code MUST use 4 spaces for indenting, not tabs.
- Each line can not be more than 100 characters
- Opening braces for classes MUST go on the next line, and closing braces MUST go on the next line after the body.
- Opening braces for methods MUST go on the next line, and closing braces MUST go on the next line after the body.
- Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.
- Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.

2. General
-----------

### 2.1. Files

- PHP code MUST use the `<?php ?>` tags.
- PHP code MUST use only UTF-8.
- All PHP files MUST end with a single blank line.
- The closing ?> tag MUST be omitted from files containing only PHP.
- At the beginning of the file with php code, there must be a header citing:
1. @category : used at "page" level (e.g. file) - organizes packages into categories
2. @package {name} : associates a file or class with a package-name
3. @author {name} <{email}> : indicates who the author of a class is
4. @license {url} {title} : declares a link to a license agreement
5. @link {url} {text} : any url (including http, mailto, ftp, etc.) and optional description
~~~php
<?php
    @package dao
    @author Fulano <fulano@eletronjun.com.br>
    @license MIT License
    @link http://eletronjun.com.br/pagina.php

~~~

### 2.2. Line

- Each line can not be more than 100 characters
- There MUST NOT be trailing whitespace at the end of non-blank lines.
- Blank lines MAY be added to improve readability and to indicate related blocks of code.
- There MUST NOT be more than one statement per line.

### 2.3. Indenting

- Code MUST use an indent of 4 spaces, and MUST NOT use tabs for indenting.

`N.b.: Using only spaces, and not mixing spaces with tabs, helps to avoid problems with diffs, patches, history, and annotations. The use of spaces also makes it easy to insert fine-grained sub-indentation for inter-line alignment.`

### 2.4. Keywords and True/False/Null
- PHP keywords MUST be in lower case.
- The PHP constants true, false, and null MUST be in lower case.



3. Class Constants, Properties, and Methods
-------------------------------------------

The term "class" refers to all classes, interfaces, and traits.

### 3.1. Extends and Implements

The extends and implements keywords MUST be declared on the same line as the class name.

The opening brace for the class MUST go on its own line; the closing brace for the class MUST go on the next line after the body.

~~~php
class ClassName extends ParentClass implements \ArrayAccess, \Countable
{
    // constants, properties, methods
}
~~~

Lists of implements MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one interface per line.

~~~php
class ClassName extends ParentClass implements
    \ArrayAccess,
    \Countable,
    \Serializable
{
    // constants, properties, methods
}
~~~

### 3.2. Constants

Class constants MUST be declared in all upper case with underscore separators.
For example:

~~~php
<?php

class Foo
{
    const VERSION = '1.0';
    const DATE_APPROVED = '2012-06-01';
}
~~~

### 3.3. Properties
- Using `$under_score` to name from proprieties.

- The var keyword MUST NOT be used to declare a property.

- There MUST NOT be more than one property declared per statement.

- Property names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility.

~~~php
class ClassName
{
    public $foo = null;
}
~~~

### 3.4. Methods

- Method names MUST be declared in `camelCase()`.

- Method names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility.

- Method names MUST NOT be declared with a space after the method name. The opening brace MUST go on its own line, and the closing brace MUST go on the next line following the body. There MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis.

-The method should be documented using the following notations:
1. description of Method.
2. @param {type} {$name} {description} : defines a method or function parameter's type
3.  @return {type} {description} : defines the return-type of a function or method

~~~php
class ClassName
{
    /**
     * Method for calculating the arithmetic average of two or three notes
     * @param double $grade1 Grade 1 received by the student
     * @param double $grade2 Grade 2 received by the student
     * @param double $grade3 Grade 3 received by the student
     * @return double average calculated
     */
    public function calculateAverage($grade1, $grade2, $grade3 = 0)
    {
        // method body
    }
}
~~~

### 3.5. Method Arguments

- In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.

- Method arguments with default values MUST go at the end of the argument list.
~~~php
<?php

class ClassName
{
    public function foo($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
~~~
- Argument lists MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one argument per line.

- When the argument list is split across multiple lines, the closing parenthesis and opening brace MUST be placed together on their own line with one space between them.

~~~php
<?php

class ClassName
{
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = []
    ) {
        // method body
    }
}
~~~
### 3.6. Abstract, final, and static

- When present, the abstract and final declarations MUST precede the visibility declaration.

- When present, the static declaration MUST come after the visibility declaration.

~~~php
<?php

abstract class ClassName
{
    protected static $foo;

    abstract protected function zim();

    final public static function bar()
    {
        // method body
    }
}
~~~

4. Control Structures
--------------------

The general style rules for control structures are as follows:

- There MUST be one space after the control structure keyword
- There MUST NOT be a space after the opening parenthesis
- There MUST NOT be a space before the closing parenthesis
- There MUST be one space between the closing parenthesis and the opening brace
- The structure body MUST be indented once
- The closing brace MUST be on the next line after the body

The body of each structure MUST be enclosed by braces. This standardizes how the structures look, and reduces the likelihood of introducing errors as new lines get added to the body.

### 4.1.  if, elseif, else

An `if` structure looks like the following. Note the placement of parentheses, spaces, and braces; and that else and elseif are on the same line as the closing brace from the earlier body.

~~~php
<?php
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
~~~
The keyword elseif SHOULD be used instead of else if so that all control keywords look like single words.

### 4.2. switch, case

A switch structure looks like the following. Note the placement of parentheses, spaces, and braces. The case statement MUST be indented once from switch, and the break keyword (or other terminating keyword) MUST be indented at the same level as the case body. There MUST be a comment such as // no break when fall-through is intentional in a non-empty case body.
~~~php
<?php
switch ($expr) {
    case 0:
        echo 'First case, with a break';
        break;
    case 1:
        echo 'Second case, which falls through';
        // no break
    case 2:
    case 3:
    case 4:
        echo 'Third case, return instead of break';
        return;
    default:
        echo 'Default case';
        break;
}
~~~

### 4.3. while, do while

A while statement looks like the following. Note the placement of parentheses, spaces, and braces.

~~~php
<?php
while ($expr) {
    // structure body
}
~~~

Similarly, a do while statement looks like the following. Note the placement of parentheses, spaces, and braces.

~~~php
<?php
do {
    // structure body;
} while ($expr);
~~~

### 4.4. for

A for statement looks like the following. Note the placement of parentheses, spaces, and braces.

~~~php
<?php
for ($i = 0; $i < 10; $i++) {
    // for body
}
~~~

### 4.5. foreach

A foreach statement looks like the following. Note the placement of parentheses, spaces, and braces.

~~~php
<?php
foreach ($iterable as $key => $value) {
    // foreach body
}
~~~

### 4.6. try, catch

A try catch block looks like the following. Note the placement of parentheses, spaces, and braces.

~~~php
<?php
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
~~~