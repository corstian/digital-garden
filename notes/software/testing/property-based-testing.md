---
title: "Property based testing"
date: 2026-06-02
layout: default
---

Property based testing is a testing technique where random values are used for input to assert the characteristics of some functionality. This forces one to reassess the functionality of the system in primitives rather than use arbitrary input output checking.

There are two ways to test functionality with random values:

- Use a different expression of the operation; e.g. `a + b = b + a` (though this comes with limited usefulness, this has its places)
- Use random values for parameters which should not be relevant to the asserted primitive thus proving they are not relevant


A library one can use to do this with C# is [CsCheck](https://github.com/AnthonyLloyd/CsCheck).