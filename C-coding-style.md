This page describes the C coding style for the armadito antivirus.

**Note** that at the moment, not all C code in armadito is compliant with this coding style. This is currently being fixed.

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

Do NOT use typedefs for structures and pointers, as in:

	typedef struct _FOO {
		int bar;
	} FOO, *PFOO;

(refer to Linux kernel coding style mentioned above for explanations)

typedefs may improve readability for pointers to functions, as in:

	typedef int (*request_cb_t)(struct request *req, void *data);

## functions

Functions MUST be short and fit into one screen (80 colums x 24 lines).

If a function is too long, it must be broken into smaller pieces.

Number of local variables should not exceed 5-10.

## commenting

Do NOT over-comment your code, as in:

	/* we allocate the buffer */
	buffer = malloc(BUFFER_SIZE);

## initialization of local variables

Initialize local variables ONLY when it is needed by the code logic, and do NOT over-initialize local variables, as in:

	int len = 0;
	struct a6o_conf *conf = NULL;
	
	len = strnlen(quarantine_dir, MAX_PATH);
	conf = a6o_get_conf(NULL);

Initialization is useless because the assignment to the variables always takes place. Consequently, it is very likely that the initialization is thrown out by the compiler.
