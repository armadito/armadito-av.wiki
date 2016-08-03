This page describes the coding style for the armadito antivirus.

Armadito coding style is fully inspired by the [Linux kernel coding style](https://www.kernel.org/doc/Documentation/CodingStyle).

Here is just a summary of the Linux kernel coding style:

## indentation

Indentation is made with tabs, not spaces. A tab is 8 characters.

## Breaking long lines and strings

A code line longer that 80 columns must be broken into smaller chunks.

## Placing Braces and Spaces

Opening { at the end of the line:

	if (x is true) {
		we do y
	}

except for functions:

	int function(int x)
	{
		body of function
	}

Use a space:
* after keywords if, switch, case, for, do, while
* around most binary and ternary operators

Do not use a space:
* after sizeof
* between function and opening parenthesis
* between '*' and the variable name when declaring pointers
* after unary operators

## naming

Do NOT use the so-called Hungarian notation (encoding the type into the name).

Use underscore, not camel-case

Use descriptive names for exported functions.

## typedefs

Do NOT use typedefs for structures and pointers!

	typedef struct _FOO {
		int bar;
	} FOO, *PFOO;

