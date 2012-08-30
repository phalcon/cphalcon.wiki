The aim of this document is to explain the functions used internally in the development of the C extension.

## General Considerations

We have developed a number of features to help the programmer to write code more interoperable with PHP in a easier way.

The way the code is written is not the usual, this has several objectives:

* `Don't repeat yourself <http://en.wikipedia.org/wiki/Don%27t_repeat_yourself>`, if PHP has a functionality already developed, why do not simply use it? 
* 