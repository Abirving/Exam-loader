### Web Technologies (HTML, JS, PHP) - National Exit Exam Prep Materials
**Theme:** System Development (Web Programming & Software Engineering)

**Context:** The provided materials cover the full stack of basic web development: Architecture (Internet/WWW), Structure (HTML), Client-Side Logic (JavaScript), and Server-Side Logic (PHP). The MoE Exit Exam often tests the specific differences between client-side and server-side execution, variable scope, and array manipulation.

---

### **Strategic Summaries**

#### **Module 1: Internet & WWW Architecture**
*   **Core Competency:** Understanding the Client-Server model and Request/Response cycle.
*   **Summary:**
    *   **The Internet:** A "network of networks" (physical infrastructure). No single owner.
    *   **WWW (World Wide Web):** A service running *on top* of the internet using HTTP.
    *   **Client-Server Model:**
        *   **Client:** Browser (Chrome, Firefox). Sends **HTTP Requests**. Parses HTML/CSS/JS.
        *   **Server:** Stores files (Apache, IIS). Processes PHP/DB logic. Sends **HTTP Responses** (HTML).
    *   **Static vs. Dynamic:**
        *   *Static:* Content is fixed HTML. Same for every user. fast, but hard to update manually.
        *   *Dynamic:* Content generated on the fly (PHP/ASP) via Database. Slower but interactive.
    *   **Addressing:** Uses IP addresses (location) and DNS (maps names like `dbu.edu.et` to IPs).
*   **Exit Exam Tip:** Memorize that **PHP executes on the Server** and **JavaScript (mostly) executes on the Client**. If a user "View Source" in a browser, they see HTML/JS, never the raw PHP code.

#### **Module 2: HTML (HyperText Markup Language)**
*   **Core Competency:** Structuring data using semantic tags, tables, and forms.
*   **Summary:**
    *   **Structure:** `<html>` -> `<head>` (metadata, title) -> `<body>` (visible content).
    *   **Block vs. Inline:**
        *   *Block:* Starts new line, full width (e.g., `<h1>`, `<p>`, `<div>`, `<ul>`, `<table>`).
        *   *Inline:* No new line, content width (e.g., `<b>`, `<a>`, `<img>`, `<span>`).
    *   **Tables:** Know `<tr>` (row), `<td>` (data), `<th>` (header). **Crucial:** `colspan` merges columns, `rowspan` merges rows.
    *   **Forms:** The bridge to the server.
        *   `action`: Where data goes (e.g., `register.php`).
        *   `method`: **GET** (data in URL, insecure, fast) vs. **POST** (data in body, secure, for passwords).
*   **Exit Exam Tip:** Pay attention to **Input Types** (`radio` vs `checkbox`). Radio buttons share the same `name` attribute to ensure mutual exclusivity (only one selectable).

#### **Module 3: JavaScript (Client-Side Scripting)**
*   **Core Competency:** DOM manipulation and logic without page reloads.
*   **Summary:**
    *   **Execution:** Interpreted by the browser (V8 engine).
    *   **Output:** `document.write()` (testing), `innerHTML` (modifying DOM elements), `alert()` (popup).
    *   **Variables:** Loosely typed (`var`). Scope is either **Global** (outside functions) or **Local** (inside functions).
    *   **Strict Equality:** `==` checks value (5 == "5" is True). `===` checks value AND type (5 === "5" is False).
    *   **DOM Access:** `document.getElementById('id').value`.
    *   **Events:** `onclick`, `onmouseover`, `onchange`.
*   **Exit Exam Tip:** Be ready to trace loops (`for`) and understand that variables declared inside a function cannot be accessed outside it (Scope).

#### **Module 4: PHP (Server-Side Scripting)**
*   **Core Competency:** Server-side logic, Array manipulation, and Variable interpolation.
*   **Summary:**
    *   **Syntax:** All variables start with `$`. Ends with `;`. Tags `<?php ... ?>`.
    *   **Quotes:**
        *   **Single (`'`)**: Treated as literal text. `'$a'` outputs `$a`.
        *   **Double (`"`)**: Parses variables. `"$a"` outputs the value of $a.
    *   **Arrays:**
        *   *Indexed:* `$arr[0]`.
        *   *Associative:* Key-Value pairs. `$arr = array("Key" => "Value");`. Access via `$arr['Key']`.
    *   **Loops:** `foreach ($array as $value)` is specifically designed for arrays.
    *   **Functions:** Can pass by value (default) or by reference (using `&`).
*   **Exit Exam Tip:** Focus on **String Concatenation** (PHP uses the dot `.` operator, not `+` like Java/JS) and **Associative Array** syntax (`=>`).

---

### **Mock Exit Exam (N=100)**

1.  **Which of the following best describes the relationship between the Internet and the World Wide Web (WWW)?**
    *   A. They are the same thing.
    *   B. The Internet is a service that runs on the WWW.
    *   C. The WWW is a service that runs on top of the Internet infrastructure.
    *   D. The Internet is owned by Google, while WWW is open source.

2.  **In the Client-Server model, which entity is responsible for parsing HTML and CSS to display a web page?**
    *   A. The Database Server
    *   B. The Web Server (e.g., Apache)
    *   C. The Client (Web Browser)
    *   D. The Middleware

3.  **A student views the source code of a PHP-generated web page in their browser. What will they see?**
    *   A. The raw PHP code logic.
    *   B. The database connection credentials.
    *   C. Only the HTML output generated by the server.
    *   D. The PHP variable names.

4.  **Which HTML tag is considered a "Block-level" element?**
    *   A. `<b>`
    *   B. `<img>`
    *   C. `<div>`
    *   D. `<a>`

5.  **In an HTML table, which attribute is used to merge two cells horizontally (across columns)?**
    *   A. `rowspan`
    *   B. `mergecol`
    *   C. `colspan`
    *   D. `cellspacing`

6.  **Analyze the following HTML form snippet. How will the data be sent to the server?**
    `<form action="login.php" method="GET">`
    *   A. Encrypted within the HTTP body.
    *   B. Appended to the URL visible in the address bar.
    *   C. As a secure JSON object.
    *   D. It will not be sent because the submit button is missing.

7.  **What is the correct JavaScript syntax to change the content of the HTML element `<p id="demo">Hi</p>`?**
    *   A. `document.getElement("demo").innerHTML = "Hello";`
    *   B. `document.getElementById("demo").innerHTML = "Hello";`
    *   C. `#demo.innerHTML = "Hello";`
    *   D. `document.getElementById("demo").value = "Hello";`

8.  **In JavaScript, what is the output of `5 + "5"`?**
    *   A. 10
    *   B. 55 (String)
    *   C. Error
    *   D. NaN

9.  **Which JavaScript operator checks for both value and data type equality?**
    *   A. `==`
    *   B. `=`
    *   C. `===`
    *   D. `!=`

10. **In PHP, which character is used to concatenate (join) two strings?**
    *   A. `+` (Plus)
    *   B. `.` (Dot)
    *   C. `&` (Ampersand)
    *   D. `,` (Comma)

11. **What is the output of the following PHP code?**
    ```php
    $x = 10;
    function myTest() {
        echo $x;
    }
    myTest();
    ```
    *   A. 10
    *   B. 0
    *   C. Error / Undefined Variable
    *   D. NULL

12. **Which of the following is an Associative Array in PHP?**
    *   A. `$arr = array("Red", "Green", "Blue");`
    *   B. `$arr = array("Name" => "Yonas", "Age" => 30);`
    *   C. `$arr = ["Red", "Green"];`
    *   D. `$arr = array(0, 1, 2);`

13. **In PHP, what is the difference between single quotes (`' '`) and double quotes (`" "`)?**
    *   A. Single quotes parse variables; double quotes do not.
    *   B. Double quotes parse variables and escape sequences; single quotes treat them as literals.
    *   C. There is no difference.
    *   D. Single quotes are for characters; double quotes are for strings.

14. **Given the HTML: `<input type="radio" name="gender" value="male"> Male <input type="radio" name="gender" value="female"> Female`. Why can a user select only one option?**
    *   A. Because they are radio buttons.
    *   B. Because they share the same `name` attribute value.
    *   C. Because they share the same `value` attribute.
    *   D. Because they are in the same form.

15. **Which HTML5 tag is used to embed a video player?**
    *   A. `<movie>`
    *   B. `<media>`
    *   C. `<video>`
    *   D. `<embed>`

16. **In the URL `http://www.dbu.edu.et/grade/report.html`, what does `www.dbu.edu.et` represent?**
    *   A. The Protocol
    *   B. The Domain Name / Server
    *   C. The Directory
    *   D. The File path

17. **What does the PHP function `var_dump()` do?**
    *   A. Deletes a variable.
    *   B. Displays the data type and value of a variable.
    *   C. Exports a variable to a file.
    *   D. Checks if a variable is empty.

18. **Which Javascript event occurs when a user clicks on an HTML element?**
    *   A. `onchange`
    *   B. `onmouseover`
    *   C. `onclick`
    *   D. `onmouseclick`

19. **What is the correct way to start a single-line comment in PHP?**
    *   A. `<!-- Comment -->`
    *   B. `// Comment`
    *   C. `/* Comment */`
    *   D. `** Comment`

20. **In HTML, what does the `<ul>` tag define?**
    *   A. Underlined Text
    *   B. Unordered List (Bulleted)
    *   C. Ordered List (Numbered)
    *   D. Universal Link

21. **Which PHP loop is best suited for iterating through an associative array?**
    *   A. `for`
    *   B. `while`
    *   C. `do...while`
    *   D. `foreach`

22. **Trace the output: Javascript**
    ```javascript
    var x = 10;
    var y = "10";
    if (x === y) { document.write("True"); }
    else { document.write("False"); }
    ```
    *   A. True
    *   B. False
    *   C. Error
    *   D. 10

23. **Which attribute is mandatory for the `<img>` tag to display an image?**
    *   A. `alt`
    *   B. `src`
    *   C. `href`
    *   D. `link`

24. **What does LAMP stand for in web server architecture?**
    *   A. Linux, Apache, MySQL, PHP
    *   B. Local, Area, Machine, Protocol
    *   C. Linux, Applet, Mainframe, Perl
    *   D. Link, Access, Model, PHP

25. **In PHP, how do you define a constant?**
    *   A. `$const NAME = "Value";`
    *   B. `define("NAME", "Value");`
    *   C. `constant NAME = "Value";`
    *   D. `var NAME = "Value";`

26. **Which HTML attribute specifies the destination address of a link (`<a>` tag)?**
    *   A. `src`
    *   B. `link`
    *   C. `href`
    *   D. `url`

27. **What is the output of this PHP code?**
    ```php
    $txt = "PHP";
    echo "I love $txt!";
    ```
    *   A. I love $txt!
    *   B. I love PHP!
    *   C. Error
    *   D. I love "PHP"!

28. **What is the output of this PHP code?**
    ```php
    $txt = "PHP";
    echo 'I love $txt!';
    ```
    *   A. I love $txt!
    *   B. I love PHP!
    *   C. Error
    *   D. I love 'PHP'!

29. **Which JavaScript function is used to convert a string to an integer?**
    *   A. `Integer.parse()`
    *   B. `parseInt()`
    *   C. `toInteger()`
    *   D. `parseInteger()`

30. **What is the default value of the `method` attribute in an HTML form if it is omitted?**
    *   A. POST
    *   B. GET
    *   C. SEND
    *   D. SUBMIT

31. **In CSS/HTML, which attribute is used to uniquely identify a single element on a page?**
    *   A. `class`
    *   B. `name`
    *   C. `id`
    *   D. `type`

32. **Which PHP superglobal variable collects data from a form with `method="post"`?**
    *   A. `$_GET`
    *   B. `$_POST`
    *   C. `$_REQUEST`
    *   D. `$_SERVER`

33. **Trace the output: PHP**
    ```php
    $x = 5;
    $x += 10;
    echo $x;
    ```
    *   A. 5
    *   B. 10
    *   C. 15
    *   D. 510

34. **Which HTML tag allows the user to input multiple lines of text?**
    *   A. `<input type="text">`
    *   B. `<input type="textarea">`
    *   C. `<textarea>`
    *   D. `<text>`

35. **What does DNS stand for?**
    *   A. Domain Name System
    *   B. Dynamic Network Service
    *   C. Digital Network Server
    *   D. Data Name Source

36. **In JavaScript, what is the correct syntax to create a function?**
    *   A. `function = myFunction()`
    *   B. `function myFunction()`
    *   C. `create myFunction()`
    *   D. `def myFunction()`

37. **Which PHP function reverses a string?**
    *   A. `str_reverse()`
    *   B. `strrev()`
    *   C. `reverse()`
    *   D. `revstr()`

38. **What does the HTML `<tr>` tag stand for?**
    *   A. Table Record
    *   B. Table Row
    *   C. Table Right
    *   D. Table Ruler

39. **In PHP, how do you pass a variable by reference to a function?**
    *   A. `function foo($var)`
    *   B. `function foo(*$var)`
    *   C. `function foo(&$var)`
    *   D. `function foo(ref $var)`

40. **Which is NOT a valid JavaScript variable name?**
    *   A. `_myVar`
    *   B. `myVar`
    *   C. `123Var`
    *   D. `myVar123`

41. **What is the correct HTML entity for the "Less Than" symbol (<)?**
    *   A. `&lt;`
    *   B. `&gt;`
    *   C. `&less;`
    *   D. `&symbol;`

42. **Which file extension is used for PHP files?**
    *   A. `.html`
    *   B. `.xml`
    *   C. `.php`
    *   D. `.js`

43. **Trace the output: JavaScript**
    ```javascript
    var x = 10;
    var y = 5;
    var z = (x > y) ? 100 : 200;
    document.write(z);
    ```
    *   A. 10
    *   B. 5
    *   C. 100
    *   D. 200

44. **Which HTML attribute controls the distance between the cell content and the cell border?**
    *   A. `cellspacing`
    *   B. `cellpadding`
    *   C. `margin`
    *   D. `border-spacing`

45. **Which PHP function returns the length of a string?**
    *   A. `length()`
    *   B. `size()`
    *   C. `strlen()`
    *   D. `count()`

46. **What is a "Static Website"?**
    *   A. A website that uses a database.
    *   B. A website that changes automatically based on user input.
    *   C. A website where content is fixed and written entirely in HTML.
    *   D. A website that uses PHP.

47. **In an HTML List, which attribute changes the bullet style (e.g., to squares)?**
    *   A. `type`
    *   B. `style`
    *   C. `bullet`
    *   D. `class`

48. **How do you declare a variable in JavaScript?**
    *   A. `variable carName;`
    *   B. `v carName;`
    *   C. `var carName;`
    *   D. `$carName;`

49. **In PHP, index arrays start with index:**
    *   A. 1
    *   B. 0
    *   C. -1
    *   D. null

50. **Which HTML element is used to define the title of the document shown in the browser tab?**
    *   A. `<head>`
    *   B. `<meta>`
    *   C. `<header>`
    *   D. `<title>`

51. **Trace the PHP code:**
    ```php
    $x = 10;
    if ($x == 10) {
        echo "A";
    } elseif ($x > 5) {
        echo "B";
    } else {
        echo "C";
    }
    ```
    *   A. A
    *   B. B
    *   C. AB
    *   D. C

52. **Which logical operator represents "OR" in JavaScript?**
    *   A. `&&`
    *   B. `||`
    *   C. `!`
    *   D. `or`

53. **What is the purpose of the HTML `<br>` tag?**
    *   A. To make text bold.
    *   B. To draw a horizontal rule.
    *   C. To insert a line break.
    *   D. To create a border.

54. **Which PHP function sorts an array in ascending order?**
    *   A. `sort()`
    *   B. `rsort()`
    *   C. `order()`
    *   D. `arrange()`

55. **Which of the following is NOT a valid attribute for the `<form>` tag?**
    *   A. `action`
    *   B. `method`
    *   C. `href`
    *   D. `name`

56. **In JavaScript, `alert("Hello")` is a method of which object?**
    *   A. `document`
    *   B. `window`
    *   C. `console`
    *   D. `history`

57. **What is the correct PHP syntax to include an external file?**
    *   A. `include "file.php";`
    *   B. `import "file.php";`
    *   C. `using "file.php";`
    *   D. `<!-- include file.php -->`

58. **Which HTML tag is used to create a scrolling text or image?**
    *   A. `<scroll>`
    *   B. `<move>`
    *   C. `<marquee>`
    *   D. `<slide>`

59. **JavaScript is primarily a:**
    *   A. Server-side language
    *   B. Compiled language
    *   C. Client-side interpreted language
    *   D. Database language

60. **What does the `rowspan` attribute do in an HTML table?**
    *   A. Merges cells horizontally.
    *   B. Merges cells vertically.
    *   C. Increases row height.
    *   D. Adds a new row.

61. **Which PHP function sorts an associative array in ascending order, according to the Value?**
    *   A. `sort()`
    *   B. `ksort()`
    *   C. `asort()`
    *   D. `rsort()`

62. **In HTML, which link type sends the user to another website?**
    *   A. Internal Link
    *   B. Local Link
    *   C. External Link
    *   D. Fragment Link

63. **What is the output of `<?php echo 10 % 3; ?>`?**
    *   A. 3
    *   B. 1
    *   C. 3.33
    *   D. 0

64. **Which JavaScript event triggers when a user changes the content of an input field?**
    *   A. `onclick`
    *   B. `onmouseover`
    *   C. `onchange`
    *   D. `onload`

65. **Which protocol is used to transfer web pages from server to client?**
    *   A. FTP
    *   B. SMTP
    *   C. HTTP
    *   D. SSH

66. **In PHP, what is the result of `$x = 5; echo ++$x;`?**
    *   A. 5
    *   B. 6
    *   C. 4
    *   D. Error

67. **Which HTML list type is ordered (numbered) by default?**
    *   A. `<ul>`
    *   B. `<dl>`
    *   C. `<ol>`
    *   D. `<list>`

68. **What does `ksort()` do in PHP?**
    *   A. Sorts indexed array.
    *   B. Sorts associative array by Key.
    *   C. Sorts associative array by Value.
    *   D. Reverses array.

69. **How do you access the value "Red" in `$colors = array("Red", "Green");`?**
    *   A. `$colors[1]`
    *   B. `$colors["Red"]`
    *   C. `$colors[0]`
    *   D. `$colors.get(0)`

70. **Which HTML element is used to group inline elements?**
    *   A. `<div>`
    *   B. `<span>`
    *   C. `<p>`
    *   D. `<h1>`

71. **In JavaScript, which symbol is used for comments?**
    *   A. `<!-- -->`
    *   B. `//`
    *   C. `#`
    *   D. `**`

72. **The `target="_blank"` attribute in an `<a>` tag:**
    *   A. Opens the link in the same window.
    *   B. Opens the link in a new tab/window.
    *   C. Downloads the file.
    *   D. Does nothing.

73. **Which PHP function replaces a specific text within a string?**
    *   A. `str_replace()`
    *   B. `replace()`
    *   C. `str_find()`
    *   D. `change()`

74. **What does the HTML `alt` attribute define?**
    *   A. Alternate text for an image if it cannot display.
    *   B. The alignment of the text.
    *   C. The altitude of the element.
    *   D. The alert message.

75. **Which is true about PHP variables?**
    *   A. They must be declared with a type (int, string).
    *   B. They are case-insensitive.
    *   C. They start with a `%` sign.
    *   D. They are loosely typed and start with `$`.

76. **Which JavaScript method is used to write directly to the browser window?**
    *   A. `console.log()`
    *   B. `window.alert()`
    *   C. `document.write()`
    *   D. `innerHTML`

77. **What is the correct syntax for a PHP "foreach" loop?**
    *   A. `foreach ($array as $value)`
    *   B. `foreach ($value in $array)`
    *   C. `for each ($array as $value)`
    *   D. `foreach ($i=0; $i<count($array); $i++)`

78. **Which HTML tag creates a drop-down list?**
    *   A. `<input type="dropdown">`
    *   B. `<list>`
    *   C. `<select>`
    *   D. `<option>`

79. **What does `$_SERVER['PHP_SELF']` return?**
    *   A. The IP address of the server.
    *   B. The filename of the currently executing script.
    *   C. The version of PHP.
    *   D. The current time.

80. **In HTML, colors can be defined using Hex codes. Which represents Black?**
    *   A. `#FFFFFF`
    *   B. `#000000`
    *   C. `#FF0000`
    *   D. `#111111`

81. **Which PHP function converts a string to uppercase?**
    *   A. `uppercase()`
    *   B. `strtoupper()`
    *   C. `toUpper()`
    *   D. `ucfirst()`

82. **Which logic gate does the JavaScript `!` operator represent?**
    *   A. AND
    *   B. OR
    *   C. NOT
    *   D. XOR

83. **In an HTML form, what is the default type of the `<button>` element?**
    *   A. `button`
    *   B. `reset`
    *   C. `submit`
    *   D. `click`

84. **Which PHP construct is used to include a file, but stops script execution if the file is missing?**
    *   A. `include`
    *   B. `require`
    *   C. `import`
    *   D. `load`

85. **What does the CSS/HTML attribute `cellspacing` define?**
    *   A. Space inside the cell.
    *   B. Space between cells.
    *   C. Width of the border.
    *   D. Height of the row.

86. **In JavaScript, what is `NaN`?**
    *   A. Not a Number
    *   B. Null and Null
    *   C. New a Number
    *   D. No a Node

87. **Which PHP function counts elements in an array?**
    *   A. `length()`
    *   B. `count()`
    *   C. `sizeof()`
    *   D. `array_count()`

88. **The `do...while` loop in PHP is guaranteed to execute at least:**
    *   A. 0 times
    *   B. 1 time
    *   C. 2 times
    *   D. Infinite times

89. **What is the HTML entity for the copyright symbol (©)?**
    *   A. `&copy;`
    *   B. `&copyright;`
    *   C. `&cr;`
    *   D. `&reg;`

90. **In JavaScript, which keyword is used to declare a block-scoped variable (modern JS)?**
    *   A. `var`
    *   B. `let`
    *   C. `int`
    *   D. `dim`

91. **What is the output of `echo 5 . 10;` in PHP?**
    *   A. 15
    *   B. 510
    *   C. 5.10
    *   D. Error

92. **Which HTML input type defines a slider control?**
    *   A. `slider`
    *   B. `range`
    *   C. `number`
    *   D. `control`

93. **Which operator is used to access properties of an object in PHP?**
    *   A. `.` (Dot)
    *   B. `->` (Arrow)
    *   C. `::` (Double Colon)
    *   D. `=>` (Double Arrow)

94. **What does `ucfirst()` do in PHP?**
    *   A. Converts the first character of a string to uppercase.
    *   B. Converts the whole string to uppercase.
    *   C. Converts the first word to uppercase.
    *   D. Underlines the first character.

95. **Which HTML element creates a definition list?**
    *   A. `<dl>`
    *   B. `<ul>`
    *   C. `<ol>`
    *   D. `<list>`

96. **In JavaScript, how do you call a function named `myFunction`?**
    *   A. `call myFunction()`
    *   B. `myFunction()`
    *   C. `call function myFunction()`
    *   D. `run.myFunction()`

97. **Which PHP array type uses named keys?**
    *   A. Indexed Array
    *   B. Multidimensional Array
    *   C. Associative Array
    *   D. Vector Array

98. **What is the correct HTML for making a checkbox?**
    *   A. `<input type="check">`
    *   B. `<check>`
    *   C. `<checkbox>`
    *   D. `<input type="checkbox">`

99. **Which variable name is invalid in PHP?**
    *   A. `$_myVar`
    *   B. `$myVar`
    *   C. `$my-Var`
    *   D. `$my_Var`

100. **The `switch` statement is an alternative to:**
    *   A. Multiple `if...elseif` statements.
    *   B. `while` loops.
    *   C. `for` loops.
    *   D. Function declarations.

---
