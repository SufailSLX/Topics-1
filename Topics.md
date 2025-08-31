                                                            TOPICS


What is Java-Script? 

JavaScript is a programming language that is commonly used to create interactive effects within web browsers. JavaScript is mostly used for client-side scripting (running in the user's browser), but with tools like Node.js, it can also be used for server-side programming. It's an essential tool for web developers to create rich, interactive user experiences.

Data Types 
Two type Data Types 

Primitive and Non-Primitive

Primitive Data Type :- 

Number, String, Boolean, Undefined, Null, Symbol, BigInt.

Non-Primitive Data Type :- 


Object, Array, Function.

Type Conversion

JavaScript also allows you to convert between different data types (e.g., from a string to a number).

Two Types :- 

Implicit Type Conversion (Type Coercion): JavaScript automatically converts data types when necessary.

Explicit Type Conversion: You manually convert a value from one type to another.

What is Function?

In JavaScript, functions are blocks of code designed to perform a particular task. They allow you to group reusable code, which makes your code more modular, organized, and easier to maintain. Functions can take inputs (called parameters) and return outputs (using the return keyword).

1.Named Function
function greet(name) {
 return "Hello, " + name + "!"
} 
console.log(greet("SLX"))

2.Anonymous Function

Anonymous functions are often used as callback functions. A callback is a function passed as an argument to another function, to be executed later.

const greet = function(name){
return "Hello, " + name + "!"
 }
console.log(greet("SLX"))

3.Arrow Function

Shorter syntax!

const greet = (name) => {
return "Hello, " + name + "!" 
}
 console.log(greet("SLX"));

Function Scope

Local Scope: Variables declared inside a function are only accessible within that function.
Global Scope: Variables declared outside of any function are accessible anywhere in the program.

Ternary Operator

in JavaScript is a shorthand way of writing an if...else statement. It’s called "ternary" because it takes three operands.

Syntax
condition ? value_if_true : value_if_false

let age = 18
let result = age >= 18 ?  "Adult" : "Minor"
console.log(result)

Template Literals

provide a cleaner and more powerful way to work with strings. They allow for multi-line strings, string interpolation, and expression embedding.


Syntax

Template Literals

let a = 10
let b = 20
let sum = `The sum of ${a} and ${b} is ${a + b}.`
console.log(sum)

Traditional String

let a = 10
let b = 20
let sum = "The sum of " + a + " and " + b + " is " + (a + b) + "."
console.log(sum); 

What is an Object

In JavaScript an object is a data Structure that allows you to store collection Key Value Pairs. 

Key = Property Name
Value = Data Type

let obj = {
    name : “SLX”
    Stack : “MERN”
}

Parameter & Argument

1.Parameter

A parameter is a variable that is defined in the function declaration. Like a placeholder for the value. It allows passing information to the function.

Function a(name){
  console.log(` Hello ${name}`}
}

Here! name is a parameter.

2.argument

An argument is the actual value or data that is passed to the function when it is called. Arguments replace the parameters when the function is executed.



Syntax

function add(x, y){
return x + y; // x and y are parameters
}
let result = add(5, 10); // 5 and 10 are arguments
console.log(result); // Output: 15

Recap of Methods:
Object literal notation – { key: value }
new Object() – new Object()
Constructor function – function with this
Object.create() – create objects based on a prototype
ES6 Classes – modern way of creating objects with constructors and methods

Accessing and Modifying object properties

Dot Notation.

Normal obj case’s

Bracket Notation

The property name contains spaces or special characters.
The property name is stored in a variable.

eg: - in object/ ob.js

THIS (KEY WORD)

Inside a method: this refers to the object that the method is a part of.
In the global context: this refers to the global object (window in browsers).
In arrow functions: this is inherited from the surrounding scope.
In constructor functions: this refers to the new instance being created.












ARRAY
Key Array Methods:
push(): Add to the end of an array
unshift(): Add to the beginning of an array
pop(): Remove from the end of an array
shift(): Remove from the beginning of an array
concat(): Merge arrays.The concat() method does not change the original arrays, it returns a new array with the combined elements.
join(): Convert array to string
slice(): Copy part of an array. method in JavaScript is used to create a shallow copy of a portion of an array or string, without modifying the original array or string.
splice(): Modify the array by adding/removing elements.
array.splice(start, deleteCount, item1, item2, ...);
forEach(): Loop through array elements
map(): Create a new array by transforming each element
filter(): Create a new array by filtering elements
sort(): Sort elements in an array.
Spread & Rest 
Spread :- For expend or copy values from array / object.
The spread syntax is used to unpack or spread the elements of an array or the properties of an object.
When you use ... to spread elements from an array, it’s not calling a method but spreading the contents directly.
Rest :- For collecting multiple values into one variable or grouping extra properties.
It's useful for defining functions that take an arbitrary number of arguments or when you want to group properties into a new object.
When used in a function or destructuring, ... collects values into an array or object.


                                                            STRING

1. length
Returns the number of characters in the string.
const str = "Hello";
console.log(str.length); // Output: 5

2. toUpperCase()
Converts all characters in the string to uppercase.
const str = "hello";
console.log(str.toUpperCase()); // Output: "HELLO"

3. toLowerCase()
Converts all characters in the string to lowercase.
const str = "HELLO";
console.log(str.toLowerCase()); // Output: "hello"

4. charAt(index)
Returns the character at the specified index (zero-based).
const str = "Hello";
console.log(str.charAt(1)); // Output: "e"

5. indexOf(substring)
Returns the index of the first occurrence of the specified substring. Returns -1 if the substring is not found.
const str = "Hello, world!";
console.log(str.indexOf("world")); // Output: 7
console.log(str.indexOf("foo"));   // Output: -1

6. lastIndexOf(substring)
Returns the index of the last occurrence of the specified substring.
javascript
Copy
const str = "Hello, world! Hello again!";
console.log(str.lastIndexOf("Hello")); // Output: 14

7. slice(start, end)
Extracts a part of the string and returns a new string. It takes two parameters: the start index and the end index (optional).
const str = "Hello, world!";
console.log(str.slice(7, 12)); // Output: "world"
console.log(str.slice(0, 5));  // Output: "Hello"

8. substring(start, end)
Similar to slice(), but it doesn’t accept negative indices. It extracts characters from a string between two specified indices.
const str = "Hello, world!";
console.log(str.substring(7, 12)); // Output: "world"

9. replace(oldValue, newValue)
Replaces the first occurrence of a substring with another string.
const str = "Hello, world!";
console.log(str.replace("world", "everyone")); // Output: "Hello, everyone!"

10. replaceAll(oldValue, newValue)
Replaces all occurrences of a substring with another string (available in newer versions of JS).
const str = "Hello, world! Hello again!";
console.log(str.replaceAll("Hello", "Hi")); // Output: "Hi, world! Hi again!"

11. split(separator)
Splits the string into an array of substrings based on the separator.
const str = "apple,banana,orange";
console.log(str.split(",")); // Output: ["apple", "banana", "orange"]

12. trim()
Removes whitespace from both ends of the string.
const str = "  Hello  ";
console.log(str.trim()); // Output: "Hello"

13. startsWith(substring)
Checks if the string starts with the specified substring. Returns true or false.
const str = "Hello, world!";
console.log(str.startsWith("Hello")); // Output: true
console.log(str.startsWith("world")); // Output: false

14. endsWith(substring)
Checks if the string ends with the specified substring. Returns true or false.
javascript
Copy
const str = "Hello, world!";
console.log(str.endsWith("world!")); // Output: true
console.log(str.endsWith("Hello"));  // Output: false

15. includes(substring)
Checks if the string contains the specified substring. Returns true or false.
javascript
Copy
const str = "Hello, world!";
console.log(str.includes("world")); // Output: true
console.log(str.includes("foo"));   // Output: false

16. repeat(count)
Returns a new string with the specified number of repetitions of the original string.
javascript
Copy
const str = "abc";
console.log(str.repeat(3)); // Output: "abcabcabc"

17. padStart(targetLength, padString)
Pads the current string from the start until it reaches the specified length.
javascript
Copy
const str = "5";
console.log(str.padStart(3, "0")); // Output: "005"

18. padEnd(targetLength, padString)
Pads the current string from the end until it reaches the specified length.
javascript
Copy
const str = "5";
console.log(str.padEnd(3, "0")); // Output: "500"

19. toLocaleLowerCase()
Converts the string to lowercase based on the locale.
javascript
Copy
const str = "HELLO";
console.log(str.toLocaleLowerCase("en-US")); // Output: "hello"

20. toLocaleUpperCase()
Converts the string to uppercase based on the locale.
javascript
Copy
const str = "hello";
console.log(str.toLocaleUpperCase("tr-TR")); // Output: "HELLO"

21. charCodeAt(index)
Returns the Unicode value of the character at the specified index.
javascript
Copy
const str = "Hello";
console.log(str.charCodeAt(0)); // Output: 72 (Unicode value of 'H')

22. fromCharCode(code)
Creates a string from the specified Unicode values.
javascript
Copy
console.log(String.fromCharCode(72, 101, 108, 108, 111)); // Output: "Hello"


                                                         


   NUMBER


Common Math Methods:
Math.abs(x):
Returns the absolute value of a number (i.e., removes the sign).
console.log(Math.abs(-5));  // 5
console.log(Math.abs(5));   // 5


Math.pow(base, exponent):
Returns the base raised to the power of the exponent (i.e., base^exponent).
console.log(Math.pow(2, 3));  // 8
console.log(Math.pow(5, 0));  // 1


Math.sqrt(x):
Returns the square root of a number.
console.log(Math.sqrt(16));  // 4
console.log(Math.sqrt(25));  // 5


Math.min(...values):
Returns the smallest of the given numbers.
console.log(Math.min(10, 5, 30));  // 5


Math.max(...values):
Returns the largest of the given numbers.
console.log(Math.max(10, 5, 30));  // 30


Math.round(x):
Rounds a number to the nearest integer.
console.log(Math.round(4.5));  // 5
console.log(Math.round(4.4));  // 4


Math.ceil(x):
Rounds a number up to the nearest integer, even if it's already an integer.
console.log(Math.ceil(4.2));  // 5


Math.floor(x):
Rounds a number down to the nearest integer.
console.log(Math.floor(4.8));  // 4


Math.random():
Returns a random floating-point number between 0 (inclusive) and 1 (exclusive).
console.log(Math.random());  // Example output: 0.345678
If you need random numbers within a specific range, you can manipulate the result of Math.random().






      DOM (Document Object Model)

What is DOM?
     The DOM (Document Object Model) is a programming interface for web documents. It represents the structure of a webpage as a tree of objects, where each object corresponds to part of the page, like elements, attributes, or text. Through the DOM, you can manipulate the content, structure, and style of a webpage dynamically using JavaScript.
For example, with the DOM, you can:
Add or remove HTML elements
Change the text content of an element
Modify attributes (like src of an image or href of a link)
Alter CSS styles

Accessing Dom:
getElementById()
getElementsByName()
getElementsByTagName()
getElementsbyClassName()
CSS Selectors()


setTimeout

The setTimeout method is used to execute a function or a piece of code after a specified delay (in milliseconds). It returns a unique identifier (a "timeout ID") which can be used later to cancel the timeout.
function: The function to execute after the delay.
delay: The number of milliseconds to wait before executing the function.

setTimeout(function() {
  console.log("Hello after 3 seconds!");
}, 3000);  // 3000 milliseconds = 3 seconds
clearTimeout
The clearTimeout method is used to cancel a timeout that was previously set using setTimeout. You pass in the timeout ID returned by setTimeout to clear the timeout before it executes.
timeoutID: The unique identifier of the timeout, returned by setTimeout.

let timeoutID = setTimeout(function() {
  console.log("This won't be logged");
}, 5000);
clearTimeout(timeoutID);  // Cancels the timeout before it runs

setTimeout schedules code to run after a delay.
clearTimeout cancels that scheduled code if it hasn't run yet.

setInterval
setInterval: This method repeatedly calls a function or executes a code block at specified intervals (in milliseconds). It continues to call the function until it is stopped using
Syntax
setInterval(function, delay);
let count = 0;
const intervalId = setInterval(() => {
  count++;
  console.log(count);
  if (count >= 5) {
    clearInterval(intervalId); // Stops the interval after 5 counts
  }
}, 1000); // Executes every 1 second (1000 milliseconds)
clearInterval
clearInterval(intervalId) stops the periodic execution of the function that was started by setInterval.
The term "clear" here means "cancel" or "stop" the scheduled interval.
let count = 0;
const intervalId = setInterval(() => {
  count++;
  console.log(count);
  if (count === 5) {
    clearInterval(intervalId); // "Clears" the interval, stopping the loop
  }
}, 1000); // Executes every second





		            		  NODE JS
Node.js is an open-source, cross-platform runtime environment that allows you to run JavaScript code outside of a browser, typically on a server. It uses the V8 JavaScript engine (the same one used by Google Chrome) to execute code and is built on an event-driven, non-blocking I/O (Input/Output) model, making it highly efficient for handling a large number of concurrent connections.
Node.js is commonly used for building scalable web applications, APIs, and real-time applications (like chat apps) because of its ability to handle asynchronous operations and manage multiple connections simultaneously without getting bogged down.
key features of Node.js
Non-blocking I/O: It doesn’t wait for one operation to complete before starting the next, allowing it to handle many operations at once efficiently.

Single-threaded: It runs on a single thread but uses event-driven programming to handle multiple tasks concurrently.

NPM (Node Package Manager): A package manager that provides access to a large ecosystem of libraries and tools that you can use in your Node.js projects.
REPL 
REPL stands for Read-Eval-Print Loop, and it's an interactive programming environment where you can type in code, get immediate feedback, and see the result.
Here's how it works in four steps:
Read: The REPL reads the code you input.
Eval: It evaluates or runs the code.
Print: It prints the result of the evaluation to the screen.
Loop: It loops back, waiting for the next command.

NODEMON
Nodemon is the unity of NodeJS. Automatically restart when we make any changes. It's particularly useful in development! Restart every time when you make any changes.

Key Features
Automatic Restart
Works with various files like .json, .html, .css and other
Customization of specific files

Package.JSON
is a key file used in Node.js projects to manage the project’s metadata, dependencies, scripts, and other configurations. It’s an essential file that defines the structure of your Node.js project, making it easier to manage dependencies, configurations, and scripts. It also helps with sharing and collaborating on your project.

NPM VS YARN

Both NPM and Yarn are excellent package managers for JavaScript, each with its strengths.
NPM is more widely used and is the default for Node.js, making it the more popular choice for most developers.
Yarn excels in performance, security, and features like workspaces, making it a great choice for large-scale projects, monorepos, or teams looking for additional performance improvements.
HTTP  (HyperText Transfer Protocol)
is the foundation of communication on the web, and HTTP methods define the action that is being performed on a resource. These methods are part of the HTTP request and indicate what kind of operation the client wants to perform on the server. Each HTTP method corresponds to a different type of action.
HTTP Methods (GET, PUT, POST, PATCH, DELETE, HEAD, OPTIONS, TRACE, CONNECT)

STATUS CODES
HTTP status codes are three-digit numbers that indicate the outcome of an HTTP request. These codes are part of the HTTP response sent by the server to the client (browser or other HTTP client).
1xx - Informational
2xx - Success
3xx - Redirection
4xx - Client Error
5xx - Server Error

CALLBACK - FUNCTION
A Function that is passed as an argument to another function.

USED FOR :- 
Reading a File
Network Req
Interact With Database

PROMISE 
 An Object Manages asynchronous operations. Wrap a promise object around {Async code}
Pending -> Resolved / Reject
New Promise((resolve, reject) => { Async code}

		              	Middleware
 middleware in web development is a function or set of functions that are executed during the request-response cycle in an application. Middleware has access to the request, response, and the next function, allowing it to perform tasks like:
Modifying the request or response
Handling errors
Authenticating users
Logging requests
Parsing request data
TYPES OF MIDDLEWARE’S
1.  Application-level Middleware
Applied to specific routes or the entire application.
Commonly used for tasks like logging, request parsing, or setting headers.
2. Router-level Middleware
Applied to specific routers or route groups.
Useful when you want to apply middleware to a subset of routes rather than the entire application.
3. Built-in Middleware
Express comes with some built-in middleware functions like express.json(), express.urlencoded(), express.static(), etc.
These are often used for parsing data and serving static files.
4. Third-party Middleware
These are middleware functions provided by external libraries, such as morgan for logging, cors for Cross-Origin Resource Sharing, and helmet for security headers.
5. Error-handling Middleware
These middleware functions are specifically designed to handle errors that occur during the request-response cycle.
They are typically defined after all the route handlers.
6. Custom Middleware
Custom middleware is created by developers to handle specific tasks like authentication, authorization, or modifying request data.
7. Sync and Async Middleware
Middleware can either be synchronous or asynchronous.
Asynchronous middleware can be used for tasks like database queries, authentication, etc., and typically makes use of async/await or callbacks.

Application-level: For the whole app or specific routes.
Router-level: For specific routes or groups of routes.
Built-in: Provided by Express, like body parsers and static file handlers.
Third-party: From external libraries for logging, security, etc.
Error-handling: Specifically for handling errors.
Custom: User-defined middleware for specific use cases.
Sync/Async: Can be synchronous or asynchronous depending on the need.
                                                      
                                                                        API
A REST API (Representational State Transfer API) is a set of rules and conventions for building and interacting with web services. It allows different software applications to communicate with each other over HTTP, using standard HTTP methods such as GET, POST, PUT, DELETE, etc.


			


					Express.JS
Express is a web framework for Node.js that makes it easier to build web applications and APIs.

					MongoDB
What is MongoDB?
MongoDB is a powerful NoSQL database with many features.Classified as no SQL Database. Schema less.

MongoShell

Referred to as mongo. Provide cmd line interface when executing MongoDB commands and Javascript code.

Data Base
 
database is a container for collections. It is where your data is stored in a structured way. A database can have multiple collections, and each collection stores documents, which are the individual records of your data. MongoDB uses a NoSQL architecture

How To Create :- use dbname 
How To Delete :- db.dropDatabase()

Collections

A collection is a group of MongoDB documents. A collection is analogous to a table in a relational database.
Collections do not require a fixed schema, so documents within a collection can have different structures.
Collections are stored within a database.

How To Create :- db.createCollection(“Name”)
db.name.createCollection(“Name”, {capped:true, size:100000, max:100}, {autoIndexId: false})

Find
db.name.find({query},{projection})

Ex: -
db.std.find({name:”Name”})
db.std.find({}, {name:true, CGPA:true, name:true, _id:false})

How to Drop
db.name.drop() = collection
db.dropDatabase() = DB


Update
$set
db.name.updateOne({filter}, {update})
db.name.updateOne({name:"Name"}, {$set:{CGPA:8.5}})

$unset
db.name.updateOne({ _id: ObjectId('66d0289b17875a87df2710c8')}, {$unset:
{new:""}})

UpdateMany
db.std.updateMany({}, {$set:{From:"IND"}})
{same as unset}

$exists
db.std.updateMany({new:{$exists:false}}, {$set:{new:true}})
Add new field where new field not exists

Delete
db.name.deleteOne({_id:---})
db.name.deleteMany({filter:false}) (delete who have filter:false)
db.name.deleteMany({reg:{$exists:false}}) (it will delete full data who have reg)

Comparison Operators



Logical Operators:
$and: Returns documents where all conditions are true.
$or: Returns documents where any condition is true.
$not: Negates a condition, returning documents where the condition is not true.
$nor: Returns documents where none of the conditions are true.
$xor: Returns documents where exactly one of the conditions is true.

				                      INDEXES

What are Indexes in MongoDB?
An index in MongoDB is a data structure that improves the speed of data retrieval operations on a database. Indexes are used to enhance query performance, allowing MongoDB to find data without having to scan every document in a collection. In essence, indexes are like a table of contents in a book, which allows MongoDB to quickly locate data without scanning the entire collection.
						Aggregation
Aggregation in MongoDB is a process of performing operations on data to transform it into a desired format.
In MongoDB, the aggregation framework provides a powerful set of tools to perform these operations. You can perform filtering, grouping, sorting, projecting, and reshaping of data using a pipeline of stages.

Aggregation Pipeline
The core concept of MongoDB's aggregation is the aggregation pipeline. The pipeline is a sequence of stages that process documents and pass the results to the next stage. Each stage performs a specific operation, and the data flows through them one by one.
The stages in the pipeline are defined using the $ operator (e.g., $match, $group, $project, etc.).

$match: Filters the documents that pass through the pipeline based on a condition (similar to WHERE in SQL).
db.collection.aggregate([
  { $match: { status: 'active' } }
]);


$group: Groups documents based on a specified expression and can perform aggregation operations like sum, avg, min, max, etc.
js
Copy
db.collection.aggregate([
  { $group: { _id: "$category", total: { $sum: 1 } } }
]);


$project: Reshapes documents by including or excluding fields and creating new computed fields.
js
Copy
db.collection.aggregate([
  { $project: { name: 1, totalAmount: { $multiply: ["$price", "$quantity"] } } }
]);


$sort: Sorts the documents in ascending or descending order.
js
Copy
db.collection.aggregate([
  { $sort: { totalAmount: -1 } }
]);


$limit: Limits the number of documents passed to the next stage.
js
Copy
db.collection.aggregate([
  { $limit: 5 }
]);


$skip: Skips a specified number of documents and passes the rest.
js
Copy
db.collection.aggregate([
  { $skip: 10 }
]);


$unwind: Deconstructs an array field from the input documents to output a document for each element of the array.
js
Copy
db.collection.aggregate([
  { $unwind: "$tags" }
]);


$lookup: Performs a join operation between two collections.
js
Copy
db.orders.aggregate([
  { 
    $lookup: {
      from: 'products',
      localField: 'productId',
      foreignField: '_id',
      as: 'productDetails'
    }
  }
]);


$addFields: Adds new fields to documents or modifies existing ones.
js
Copy
db.collection.aggregate([
  { $addFields: { totalPrice: { $multiply: ["$price", "$quantity"] } } }
]);



					SCHEMA




Validation

const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,  // This field must be provided
    minlength: [3, 'Name must be at least 3 characters long'],  // Name must be at least 3 characters
    maxlength: [50, 'Name cannot be more than 50 characters long']  // Name cannot exceed 50 characters
  },
  email: {
    type: String,
    required: true,
    unique: true,  // Email must be unique
    match: [/\S+@\S+\.\S+/, 'Please enter a valid email address']  // Email must match this pattern
  },

const User = mongoose.model('User', userSchema);

module.exports = User;

Creating Schema

const mongoose = require('mongoose');

// Define a new Schema
const userSchema = new mongoose.Schema({
  name: {
    type: String,   // The data type for the name field
    required: true, // This field is required
    minlength: 3,   // Minimum length of the name
    maxlength: 50,  // Maximum length of the name
  },
  email: {
    type: String,
    required: true,
    unique: true,    // This field must be unique
    match: [/\S+@\S+\.\S+/, 'Please enter a valid email address'], // Regex for email format validation
  },
  age: {
    type: Number,
    required: true,
    min: 18,         // Minimum age must be 18
    max: 100,        // Maximum age is 100
  },
  createdAt: {
    type: Date,
    default: Date.now,  // Defaults to the current date and time
  }
});

