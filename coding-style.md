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
