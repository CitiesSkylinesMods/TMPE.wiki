# Code Style and Naming Guide

We are using spaces, not tabs. Tab width is 8. Indent is 4.

If an inconsistent naming is found, prefer project style, not file style.

## Type and Namespace Naming

* Use `CamelCase` for enums, classes and structs.
* Use `CamelCase` namespaces.
  * Prefer full namespace paths where you refer to a type. It helps reading the code. For example `UI.Button` is better than just `Button` because a similarly named type might exist elsewhere.

## Class Fields and Functions

* Private fields `camelCase_` (lowercase camel with underscore)
* All other fields `CamelCase`
* Functions and get properties to start with `Get`, `Is`, or another verb.
* Const values `UPPER_CASE`

## Function Args and Variables

* Prefer explicit types over `var`
* Arguments and local variables are `camelCase`