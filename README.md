🔢 Decimal to Binary Visualizer
A dynamic web application that converts decimal numbers to binary while providing an interactive, visual representation of the Recursive Call Stack. This project was developed as part of the freeCodeCamp JavaScript Algorithms and Data Structures curriculum.
🚀 Live Demo
(https://github.com/Abdullahi23-H)
🧠 The "Why" Behind This Project
Most beginners find recursion and the "Call Stack" abstract and difficult to grasp. This project solves that by visualizing how a recursive function:

Pushes new frames onto the stack.

Reaches a Base Case.

Pops frames off the stack while returning values to the previous caller.


Key Technical Features
1. Visualizing the Call Stack
Using an animationData object, the app triggers a sequence of asynchronous events.

Asynchronous Orchestration: Leverages multiple setTimeout calls to simulate the time-intensive process of recursive execution.

DOM Manipulation: Dynamically creates, updates, and removes elements to reflect the "LIFO" (Last-In, First-Out) nature of a stack.

2. Recursive AlgorithmThe core conversion logic utilizes a classic recursive approach:$$decimalToBinary(n) = decimalToBinary(\lfloor n/2 \rfloor) + (n \pmod 2)$$This ensures the binary string is built correctly as the stack unwinds.


3. Responsive UI/UX
CSS Variables: Uses a modular color palette for easy maintenance.

Flexbox Layout: Ensures a clean experience across mobile and desktop.

Input Validation: Robust handling of empty, non-numeric, or negative inputs.

💻 Tech Stack
HTML5

CSS3 (Custom properties, Media queries, Clamp)

JavaScript (ES6+) (Recursion, Asynchronous programming, Arrow functions)

📖 What I Learned
Asynchronous Flow: Managing the timing of UI updates to ensure the user can follow the logic without being overwhelmed.

Data-Driven UI: Using an array of objects to drive an animation sequence rather than hard-coding values into the logic.

Edge Case Handling: Implementing specific UI triggers for certain inputs (like the number 5) to demonstrate complex concepts.

🏗️ Setup
Clone the repository.

Open index.html in any modern browser.

Enter a number (try 5 for the full animation!) and click Convert.
