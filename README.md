# JS-FUNDAMENTAL-ASSIGNMENT

# section A

Q1: Difference between var, let, const?


Definition:

In JavaScript, var, let, and const are used to declare variables, but they behave differently in scope, hoisting, and reassignment.


■1. Scope

var → Function scoped

let and const → Block scoped

JavaScript

if (true) {
  var a = 10;
  let b = 20;
}
console.log(a); // works
console.log(b); // error


■2. Hoisting

•var → hoisted and initialized as undefined

•let & const → hoisted but in Temporal Dead Zone (TDZ)

JavaScript
console.log(x); // undefined
var x = 5;

console.log(y); // error
let y = 10;


■3. Temporal Dead Zone (TDZ)

Applies to let and const

Cannot use variable before declaration

■4. Re-declaration & Re-assignment

•var → allowed

•let → no redeclaration, but reassignment allowed

•const → neither allowed

JavaScript

let a = 5;
a = 10; // allowed

const b = 20;
b = 30; // error

■5. Which to use?

•Use const by default

•Use let when value changes

•Avoid var in modern JS


Q2: V8 Engine & Single-threaded JS?

Definition:

The V8 engine is a JavaScript engine developed by Google that runs JavaScript code.


■1. What is V8?

Used in:

•Google Chrome

•Node.js

■2. JIT Compilation

Converts JS into machine code at runtime

Makes JS faster

■3. Single-threaded Meaning

JS runs one task at a time

Uses one call stack

■4. How async works?

Even though JS is single-threaded:

•Uses Web APIs

•Uses Callback Queue

•Uses Event Loop

Example:

JavaScript
console.log("Start");

setTimeout(() => {
  console.log("Async");
}, 1000);

console.log("End");

Output:

Start
End
Async

■5. Important Concepts

Call Stack → executes code

Web APIs → handle async tasks

Callback Queue → stores callbacks

Event Loop → moves tasks to stack

●Extra Point:

Node.js uses libuv (multi-threaded) for background tasks.

Q3: JavaScript Data Types & Coercion?

Answer:

■1. Data Types (8 types)

Primitive (7)

•String

•Number

•Boolean

•Null

•Undefined

•Symbol

•BigInt

Non-Primitive

•Object

■2. Famous Bug

JavaScript

typeof null // "object"

This is a JavaScript bug from 1995.

■3. Implicit Coercion (automatic)

JavaScript

'5' + 2  // "52"
'5' - 2  // 3

■4. Explicit Coercion (manual)

JavaScript

Number("10") // 10
String(100)  // "100"
Boolean(1)   // true

■5. Why == is dangerous?

JavaScript

0 == false  // true

 Always use:
 
JavaScript

===  // strict equality


Q4: Primitive vs Non-Primitive (Reference) Data Types?

Definition:

In JavaScript, data types are divided into primitive and non-primitive (reference) types based on how they are stored and copied in memory.


■1. Primitive Types (Stored in Stack)

Primitive types include:

String, Number, Boolean, Null, Undefined, Symbol, BigInt

•These are stored in stack memory.

■2. Non-Primitive Types (Stored in Heap)

Object, Array, Function

•These are stored in heap memory, and variables store references (addresses).

■3. Copying Primitive Values

When copying primitives, a new independent copy is created.

JavaScript

let a = 10;
let b = a;

b = 20;

console.log(a); // 10 (unchanged)

■4. Copying Non-Primitive Values

When copying objects/arrays, reference is copied, not the actual data.

JavaScript

let obj1 = { name: "Ali" };
let obj2 = obj1;

obj2.name = "Ahmed";

console.log(obj1.name); // Ahmed (changed)

■5. Key Point

Primitives → pass by value

Objects/Arrays → pass by reference (actually reference value)


Q5: Pass by Value vs Pass by Reference?

Definition:

Pass by value means a copy of value is passed.

Pass by reference means a reference (address) is passed.

■1. Primitive Passed to Function

JavaScript

function changeValue(x) {
  x = 20;
}

let a = 10;
changeValue(a);

console.log(a); // 10 (unchanged)

•Primitive values are passed by value

■2. Object Passed to Function

JavaScript

function changeObj(obj) {
  obj.name = "Ahmed";
}

let user = { name: "Ali" };
changeObj(user);

console.log(user.name); // Ahmed (changed)

■3. Important Concept

•JavaScript is NOT truly pass by reference

• It passes reference by value

■4. Proof (Reassignment does NOT affect original)

JavaScript

function reassign(obj) {
  obj = { name: "New" };
}

let user = { name: "Ali" };
reassign(user);

console.log(user.name); // Ali (unchanged)

■5. Mutation DOES affect original

JavaScript

function update(obj) {
  obj.name = "Updated";
}

let user = { name: "Ali" };
update(user);



console.log(user.name); // Updated



Q6: Functions in JavaScript?

■1. What is a Function?

A function is a block of reusable code used to perform a specific task.

■2. Function Declaration Syntax

JavaScript

function greet(name) {
  return "Hello " + name;
}

■3. Hoisting Behavior

•Function declarations are hoisted

JavaScript

sayHi(); // works

function sayHi() {
  console.log("Hi");
}

■4. Parameters vs Arguments

•Parameter → variable in function definition

•Argument → actual value passed

JavaScript

function add(a, b) { // parameters
  return a + b;
}

add(2, 3); // arguments

■5. Return Value

If no return is written → function returns undefined

JavaScript

function test() {}
console.log(test()); // undefined

■6.  Example (Age Validation)

JavaScript

function isAdult(age) {
  if (age >= 18) {
    return "Adult";
  } else {
    return "Minor";
  }
}

console.log(isAdult(20)); // Adult

Keys Point:

•Functions are objects in JavaScript.

JavaScript

typeof function(){} // "function"



# section B

# Q1. CODING QUESTIONS ADD COMMENTS AND SCREESHOTS
  
B1.JS


// =====================================
// B1 - var / let / const + Hoisting
// =====================================

// Part 1: Predict and Explain

// console.log(a); // undefined
// Reason: var is hoisted and initialized with undefined

// console.log(b); // ReferenceError
// Reason: let is hoisted but in TDZ

// console.log(c); // ReferenceError
// Reason: const is hoisted but in TDZ

// var a = 10;
// let b = 20;
// const c = 30;

// Part 2

// var a = 99; // Allowed (re-declaration)
// let b = 88; // Error (cannot re-declare)
// const c = 77; // Error (cannot re-declare)

// Part 3

// const user = { name: "Asad" };

// user.name = "Ali"; // Allowed
// user = {}; // TypeError

// =====================================
// Corrected Version
// =====================================

var a = 10;
let b = 20;
const c = 30;

console.log("a =", a);
console.log("b =", b);
console.log("c =", c);

var score = 99;

let age = 88;

const country = "Pakistan";

console.log("score =", score);
console.log("age =", age);
console.log("country =", country);

const user = { name: "Asad" };

user.name = "Ali";

console.log("Updated user:", user);

SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14" src="https://github.com/user-attachments/assets/591b791f-b736-45c2-b0e0-0c25c48eb957" />




B2.JS



// =====================================
// B2 - typeAnalyser Function
// =====================================

function typeAnalyser(value) {
  return {
    input: value,
    typeofResult: typeof value,
    isArray: Array.isArray(value),
    isNull: value === null,
    toNumber: Number(value),
    toBoolean: Boolean(value),
    toString: String(value)
  };
}

console.log("42 =>", typeAnalyser(42));

console.log("hello =>", typeAnalyser("hello"));

console.log("null =>", typeAnalyser(null));

console.log("[] =>", typeAnalyser([]));

console.log("undefined =>", typeAnalyser(undefined));

console.log("true =>", typeAnalyser(true));

console.log("0 =>", typeAnalyser(0));

console.log("'' =>", typeAnalyser(""));


SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14 (1)" src="https://github.com/user-attachments/assets/568fa045-55d3-492b-9339-f067a4556da5" />


B3.JS 


// =====================================
// B3 - calculateDiscount
// =====================================

function calculateDiscount(price, userType, isMember) {

  if (typeof price !== "number" || price <= 0) {
    return "Invalid price";
  }

  if (userType === "admin") {
    price = price * 0.5;
  } else if (price > 1000) {
    price = price * 0.8;
  } else if (price > 500) {
    price = price * 0.9;
  }

  if (isMember === true) {
    price = price * 0.95;
  }

  if (price < 1) {
    price = 1;
  }

  return Number(price.toFixed(2));
}

// Test Cases

console.log(
  "calculateDiscount(1200,'user',false) =",
  calculateDiscount(1200, "user", false)
);

console.log(
  "calculateDiscount(1200,'user',true) =",
  calculateDiscount(1200, "user", true)
);

console.log(
  "calculateDiscount(600,'admin',true) =",
  calculateDiscount(600, "admin", true)
);

console.log(
  "calculateDiscount(-50,'user',false) =",
  calculateDiscount(-50, "user", false)
);

console.log(
  "calculateDiscount('abc','user',false) =",
  calculateDiscount("abc", "user", false)
);


SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14 (2)" src="https://github.com/user-attachments/assets/403f1318-cdbc-45ba-811b-fb2d64ebe6b2" />




B4.JS



// =====================================
// B4 - Shallow Copy & Pass By Reference
// =====================================

// =====================================
// Bug 1
// =====================================

// Problem:
// Spread operator performs a shallow copy.
// items array remains shared.

const cart1 = {
  items: ["JS Book", "React Book"],
  total: 150
};

const cart2 = { ...cart1 };

cart2.items.push("Node Book");

console.log("Bug 1 Output:", cart1.items);

// Fix

const fixedCart1 = {
  items: ["JS Book", "React Book"],
  total: 150
};

const fixedCart2 = {
  ...fixedCart1,
  items: [...fixedCart1.items]
};

fixedCart2.items.push("Node Book");

console.log("Fixed Cart1:", fixedCart1.items);
console.log("Fixed Cart2:", fixedCart2.items);

// =====================================
// Bug 2
// =====================================

// Problem:
// Function mutates original object.

function applyTax(order) {
  order.total = order.total * 1.17;
  return order;
}

const myOrder = {
  id: 1,
  total: 100
};

applyTax(myOrder);

console.log("Bug 2 Output:", myOrder.total);

// Fix

function applyTaxFixed(order) {
  return {
    ...order,
    total: order.total * 1.17
  };
}

const order2 = {
  id: 1,
  total: 100
};

const taxedOrder = applyTaxFixed(order2);

console.log("Original:", order2.total);
console.log("New:", taxedOrder.total);

// =====================================
// Bug 3
// =====================================

const defaultConfig = {
  theme: "dark",
  lang: "en",
  nested: {
    fontSize: 14
  }
};

function resetConfig(config) {
  config = { ...defaultConfig };
  config.nested.fontSize = 14;
}

const appConfig = {
  theme: "light",
  lang: "ur",
  nested: {
    fontSize: 20
  }
};

resetConfig(appConfig);

console.log("Theme:", appConfig.theme);
console.log("Font Size:", appConfig.nested.fontSize);

// Fix

function resetConfigFixed() {
  return structuredClone(defaultConfig);
}

const newConfig = resetConfigFixed();

console.log("Reset Config:", newConfig);


SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14 (3)" src="https://github.com/user-attachments/assets/40b1f3e0-7ef3-4c9a-a145-cb627424b0aa" />



B5.JS


// =====================================
// B5 - Pure Function Library
// =====================================

// 1. addToCart

function addToCart(cart, item) {
  return [...cart, item];
}

const cart = ["milk", "eggs"];
const updatedCart = addToCart(cart, "bread");

console.log("Original Cart:", cart);
console.log("Updated Cart:", updatedCart);

// =====================================

// 2. updateUserAge

function updateUserAge(user, newAge) {
  return {
    ...user,
    age: newAge
  };
}

const user = {
  name: "Ali",
  age: 25
};

const updatedUser = updateUserAge(user, 26);

console.log("Original User:", user);
console.log("Updated User:", updatedUser);

// =====================================

// 3. incrementScore

function incrementScore(scores, playerName) {
  return {
    ...scores,
    [playerName]: (scores[playerName] || 0) + 1
  };
}

const scores = {
  Ali: 5,
  Sara: 3
};

const updatedScores = incrementScore(scores, "Ali");

console.log("Original Scores:", scores);
console.log("Updated Scores:", updatedScores);

// =====================================

// 4. reverseString

function reverseString(str) {
  return str.split("").reverse().join("");
}

const text = "hello";

console.log("Original String:", text);
console.log("Reversed String:", reverseString(text));

// =====================================

// 5. removeItem

function removeItem(arr, index) {
  return arr.filter((_, i) => i !== index);
}

const numbers = [1, 2, 3, 4];

const updatedNumbers = removeItem(numbers, 1);

console.log("Original Array:", numbers);
console.log("Updated Array:", updatedNumbers);


SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14 (4)" src="https://github.com/user-attachments/assets/cbfaea9c-d197-4a81-bebe-274de926b024" />


# SECTION C

# Question. scenario-based questions


C1.E-Commerce product manager



// ==========================================
// C1 - Shopping Cart System
// ==========================================

// ==========================================
// TASK 1
// Predict and Explain Outputs
// ==========================================

// Output 1:
// Tab 1 cart items: 2
// Reason:
// cartB = cartA creates a reference, not a copy.
// When Mouse is added to cartB, it is also added to cartA.

// Output 2:
// Tab 1 total: 152500
// Reason:
// cartA and cartB point to the same object in memory.
// Updating cartB.total also updates cartA.total.

// Output 3:
// Original total: 450
// Reason:
// applyPromo() directly mutates the originalCart object.
// Therefore originalCart.total changes from 500 to 450.

// ==========================================
// TASK 2
// Original Code With Bug Explanations
// ==========================================

// BUG:
// Using var is not recommended in modern JavaScript.
// Use const or let instead.

var cartA = {
owner: "Asad",
items: [{ name: "Laptop", price: 150000 }],
total: 150000
};

// BUG:
// cartB is NOT a copy.
// Both variables point to the same object in memory.

var cartB = cartA;

// Tab 2 adds item

cartB.items.push({
name: "Mouse",
price: 2500
});

cartB.total = cartB.total + 2500;

console.log("Tab 1 cart items:", cartA.items.length);
console.log("Tab 1 total:", cartA.total);

// BUG:
// Function mutates the original object.

function applyPromo(cart, discount) {
cart.total = cart.total - discount;
cart.promoApplied = true;
return cart;
}

const originalCart = {
owner: "Sara",
items: ["Book"],
total: 500
};

const discountedCart = applyPromo(originalCart, 50);

console.log("Original total:", originalCart.total);

// ==========================================
// TASK 3
// Fixed Version
// ==========================================

const fixedCartA = {
owner: "Asad",
items: [{ name: "Laptop", price: 150000 }],
total: 150000
};

// Deep Copy

const fixedCartB = structuredClone(fixedCartA);

// Tab 2 changes

fixedCartB.items.push({
name: "Mouse",
price: 2500
});

fixedCartB.total += 2500;

console.log("\n===== AFTER FIX =====");

console.log(
"Tab 1 items:",
fixedCartA.items.length
);

console.log(
"Tab 1 total:",
fixedCartA.total
);

console.log(
"Tab 2 items:",
fixedCartB.items.length
);

console.log(
"Tab 2 total:",
fixedCartB.total
);

// Pure Function Version

function applyPromoFixed(cart, discount) {
return {
...cart,
total: cart.total - discount,
promoApplied: true
};
}

const fixedOriginalCart = {
owner: "Sara",
items: ["Book"],
total: 500
};

const fixedDiscountedCart =
applyPromoFixed(fixedOriginalCart, 50);

console.log(
"Original Cart Total:",
fixedOriginalCart.total
);

console.log(
"Discounted Cart Total:",
fixedDiscountedCart.total
);

// ==========================================
// TASK 4
// addItem Function
// ==========================================

function addItem(cart, item) {

return {
...cart,
items: [...cart.items, item],
total: cart.total + item.price
};

}

const shoppingCart = {
owner: "Ali",
items: [
{
name: "Keyboard",
price: 3000
}
],
total: 3000
};

console.log("\n===== BEFORE ADD ITEM =====");
console.log(shoppingCart);

const updatedCart = addItem(
shoppingCart,
{
name: "Headphones",
price: 2000
}
);

console.log("\n===== AFTER ADD ITEM =====");

console.log("Original Cart:");
console.log(shoppingCart);

console.log("\nUpdated Cart:");
console.log(updatedCart);



SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14 (6)" src="https://github.com/user-attachments/assets/0b6b07da-4c37-4032-bc17-8bf7cdda33a0" />



C2.USER REGISTER SYSTEM


// =====================================
// C2 - User Registration Validator
// =====================================

function validateUser(data) {

  const errors = [];

  // Name Validation

  if (
    typeof data.name !== "string" ||
    data.name.trim() === ""
  ) {
    errors.push("Name cannot be empty");
  }

  // Email Validation

  if (
    typeof data.email !== "string" ||
    !data.email.includes("@") ||
    !data.email.includes(".")
  ) {
    errors.push("Invalid email format");
  }

  // Age Validation

  const age = Number(data.age);

  if (isNaN(age)) {
    errors.push("Age must be a valid number");
  } else if (age < 13 || age > 120) {
    errors.push("Age must be 13-120");
  }

  // Password Validation

  if (
    typeof data.password !== "string" ||
    data.password.length < 8
  ) {
    errors.push("Password min 8 chars");
  }

  // Role Validation

  const role = data.role ?? "user";

  const allowedRoles = [
    "admin",
    "editor",
    "user"
  ];

  if (!allowedRoles.includes(role)) {
    errors.push("Invalid role");
  }

  // Return Errors

  if (errors.length > 0) {
    return {
      valid: false,
      errors
    };
  }

  // Return Valid User

  return {
    valid: true,
    user: {
      name: data.name,
      email: data.email,
      age: age,
      password: data.password,
      role: role
    }
  };
}

// =====================================
// Test Cases
// =====================================

console.log(
  "Test 1:",
  validateUser({
    name: "Ali",
    email: "ali@test.com",
    age: "25",
    password: "pass1234"
  })
);

console.log(
  "Test 2:",
  validateUser({
    name: "",
    email: "notanemail",
    age: 10,
    password: "abc"
  })
);

console.log(
  "Test 3:",
  validateUser({
    name: "Sara",
    email: "sara@x.io",
    age: 30,
    password: "secure99",
    role: "admin"
  })
);

console.log(
  "Test 4:",
  validateUser({
    name: "X",
    email: "x@x.com",
    age: "17abc",
    password: "hello123"
  })
);


SCREENSHOT:


<img width="1366" height="768" alt="2026-06-14 (10)" src="https://github.com/user-attachments/assets/cd34d633-a56a-4919-912d-98a19fc23baa" />




C3.STUDENT GRADE MANAGEMENT SYSTEM



const students = [
  { name: "Asad", scores: [85, 90, 78, 92], present: true },
  { name: "Sara", scores: [70, 65, "80", 75], present: true },
  { name: "Ali", scores: [55, 60, 50, null], present: false },
  { name: "Fatima", scores: [95, 98, 100, 92], present: true },
  { name: "Umar", scores: [], present: true }
];

const getAverage = (scores) => {
  const validScores = scores
    .filter(score => score !== null)
    .map(score => Number(score));

  if (validScores.length === 0) return 0;

  const total = validScores.reduce((sum, score) => sum + score, 0);

  return Number((total / validScores.length).toFixed(1));
};

const getGrade = (average) => {
  if (average >= 90) return "A+";
  if (average >= 80) return "A";
  if (average >= 70) return "B";
  if (average >= 60) return "C";
  if (average >= 50) return "D";
  return "F";
};

const generateReport = (students) => {
  return students.map(student => {
    const average = getAverage(student.scores);

    return {
      name: student.name,
      average,
      grade: getGrade(average),
      status: student.present ? "present" : "absent",
      passed: average >= 60 && student.present
    };
  });
};

const getSummary = (report) => {
  const total = report.length;

  const passed = report.filter(student => student.passed).length;

  const failed = total - passed;

  const topStudent = report.reduce((top, current) =>
    current.average > top.average ? current : top
  ).name;

  const classAverage = Number(
    (
      report.reduce((sum, student) => sum + student.average, 0) /
      total
    ).toFixed(1)
  );

  return {
    total,
    passed,
    failed,
    topStudent,
    classAverage
  };
};

const report = generateReport(students);
const summary = getSummary(report);

console.log("Report:");
console.log(report);

console.log("Summary:");
console.log(summary);

console.log("Original Students (Unchanged):");
console.log(students);


SCREENSHOT:

<img width="1366" height="768" alt="2026-06-14 (11)" src="https://github.com/user-attachments/assets/eeb5b083-8e38-4c22-a2bd-627f7fec7a81" />



