Welcome to the JS review wiki!

JavaScript is a lightweight, interpreted programming language with object-oriented capabilities that allows you to build interactivity into otherwise static HTML pages.

Advantages:
         Less server interaction, Immediate feedback to the visitors, Increased interactivity, Richer interfaces

Disadvantages:
          can not be used for Networking applications 
          Client-side JavaScript does not allow the reading or writing of files.

Naming Convention: 
            should not use reserved.
            should not start with numeral(0-9)
             case sensitive 

primitive: immutable
Data Type:
         null, symbol, string, number, boolean, undefined
         (non Primitive) object


Object:
     var emp = {
       name: "Zara",
      age: 10
     };

Ex:
    function func(x){
       console.log(typeof x, arguments.length);
    }

Array:
     pop() end push() end reverse() sort()

**typeOf ** console.log(typeof x, arguments.length); return **null value** as **object**

**concat()** return a new string of two strings.

**Callback** is a plain JavaScript function passed to some method as an argument or option. 

keyword **this** always refers to the current context.

**var** is function scoped whereas **let** is block scoped.

**forEach()** method calls a function for each element in the array.

to **redirect** window.location="http://www.newlocation.com";

A **closure** is an inner function that has access to the outer (enclosing) function’s variables:
      function create() {
       var counter = 0;
       return {
          increment: function() {
             counter++;
          }, 
          print: function() {
             console.log(counter);
          }
        }
    }
     var c = create();
    c.increment();
    c.print();

Cookies:
      can read, create, modify, and delete the cookie 
      to delete - set expiration date
      document.cookie = "key1 = value1; key2 = value2; expires = date";

The **latest versions of JavaScript added exception handling capabilities**. JavaScript implements the try...catch...finally construct as well as the throw operator to handle exceptions.

Event:
    **onclick** <input type = "button" onclick = "sayHello()" value = "Say Hello" />

    **onsubmit** <form method = "POST" action = "t.cgi" onsubmit = "return validate()">
            .......
         <input type = "submit" value = "Submit" />
    </form> 

Data Structure:
      **array** var fruits = [ "apple", "orange", "mango" ];