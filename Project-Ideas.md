# Compositor

A System for Composing Declarative Scoring Logic

Currently:
* Alek Eskilson
* Megan Teahan
* Grant Isom

From a high-level, Compositor is a web-app providing interfaces to declare data fields and types for tables of a generic competition. Additionally, it offers an editing interface providing a collection of logical and arithmetic blocks, which may be composed in a manner similar to UML diagrams to construct a flowchart describing the method for computing a score (or other computable attribute) from raw input data.

We'll probably use the following:
* Clojure - A functional LISP like language that runs on the Java Virtual Machine (used in the app backend, there's a whole stack of libraries we'll use here)
* MySQL - The tried and true RDBMs
* React - A JavaScript library for defining user interfaces
* iOS/Android - Data entry, score reporting