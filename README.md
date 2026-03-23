# Python Interactive Code Explainer Series

## Overview
This repository contains a definitive, detailed-level series of interactive technical documents designed to teach the Python programming language. 

The documents reject standard analogies and abbreviated explanations. Instead, they utilize a "no stones unturned" educational architecture, detailing the mechanical interactions between Python, the operating system, and the computer hardware. Every technical term is defined upon introduction, and every code block features an exhaustive, line-by-line technical breakdown.

## Architecture
Each document is constructed as a self-contained HTML file. No external servers or backend frameworks are required to run the application. 

The documents integrate **Skulpt**, a completely in-browser Python execution engine. This allows users to write, execute, and test real Python code directly within the document reading environment.

## Features
* **Dissertation-Level Breakdowns:** Rigorous, mechanical explanations of core Python concepts.
* **Live Python Sandbox:** An embedded code editor allowing real-time execution of Python code.
* **State-Based Unit Testing:** Progressive exercises (Easy, Medium, Hard) embedded at the end of each document. The JavaScript testing engine evaluates the user's code by inspecting the Python namespace and memory state, rather than relying on brittle string-matching.
* **Zero Backend Configuration:** All CSS, JavaScript, and Python parsing logic is bundled directly into the HTML files. 

## Included Documents
1. **Doc 2: Using the Python Interpreter** - Execution loops, arguments, and text encoding.
2. **Doc 3: An Informal Introduction to Python** - Variables, strings, lists, and while loops.
3. **Doc 4: More Control Flow Tools** - Conditional branching, for loops, and function architecture.
4. **Doc 5: Data Structures** - Advanced lists, comprehensions, tuples, sets, and dictionaries.
5. **Doc 6: Modules** - Namespaces, imports, script execution, and hierarchical packages.
6. **Doc 7: Input and Output** - F-strings, formatting, file context managers, and JSON serialization.
7. **Doc 8: Errors and Exceptions** - Tracebacks, try/except blocks, and custom error classes.
8. **Doc 9: Classes** - Object-oriented programming, instantiation, and generators.
9. **Doc 10: Brief Tour of the Standard Library** - OS interactions, math, and automated testing.
10. **Doc 11: Brief Tour of the Standard Library, Part II** - Safe templating, logging, threading, and exact decimal arithmetic.
11. **Doc 12: Virtual Environments and Packages** - Environment isolation and pip package management.
12. **Doc 13: What Now?** - Navigating official documentation and community ecosystems.
13. **Doc 14: Interactive Input Editing and History Substitution** - Auto-completion, command history, and enhanced REPL shells.
14. **Doc 15: Floating Point Arithmetic** - Base-2 hardware limits and precision mitigation.

## Usage
To utilize this project, clone or download the repository to your local machine. Double-click any of the HTML files to open them in a modern web browser. An active internet connection is required upon initial load to fetch the Skulpt Python engine and the FontAwesome icon library.