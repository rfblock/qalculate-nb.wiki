The math "kernel" uses [Qalculate!](https://qalculate.github.io/) for all of its calculations. For a full description of Qalculate's abilities, see the [Qalculate! manual pages](https://qalculate.github.io/manual/)

## Basic Calculations

*For a full list of supported symbols and functions, see [[Symbols and Functions]]*

Math cells take typeset user input and treats it as a math expression. For example, typing <kbd>1</kbd><kbd>/</kbd><kbd>2</kbd> will create the fraction ½. Math cells can be ran by pressing enter. Pressing <kbd>Alt</kbd>+<kbd>Enter</kbd> will run the cell while also creating a new math cell below it.

To re-run the entire program, use the `Cell` menu or press <kbd>Alt</kbd>+<kbd>r</kbd>. This will also restart the kernel, clearing all variables.

## Units

*For a list of units, see [Appendix C of the Qalculate! Manual Pages](https://qalculate.github.io/manual/qalculate-definitions-units.html). Note that currencies cannot be used in the math kernel*

By default, the math kernel comes prepackaged with SI and SAE units. The math kernel automatically handles unit conversion and dimensional correctness. For example, the expression `(2 m)^2` will resolve to `4 m^2`. If the units are not dimensionally correct, it will not attempt to reduce the units (ex. `2 m + 4 s` does not get simplified).

### Unit Conversions

Unit conversions can be done with the `to` or `->` operators. For example, `3 m -> ft` will convert the quantity 3 meters to feet.

## Variables

Variables can be assigned using the assignment (`=`) operator. For example `A = 12 m^2` will assign a value of 12 square meters to the variable `A`. Variables can be multiple characters, contain subscripts, and accents marks such as vector arrows.

When a variable is assigned, a variable viewer panel will appear. This panel is purely visual and cannot be used to modify the variables.

If the variable name clashes with a previously defined variable, the new value will overwrite the old value. If the old value was from a global variable (such as a constant or unit), a warning message will be displayed. Such warnings will not be repeated if the same variable is overwritten twice.

## Constants

*For a list of constants, see [Appendix B of the Qalculate! Manual Pages](https://qalculate.github.io/manual/qalculate-definitions-variables.html)*

The math kernel contains many constants. Some constants include standard gravitational acceleration (`g_0`), Stefan-Boltzmann constant (`sigma`), and pi. Constants can be overwritten.

## Unknowns

By default, the math kernel provides `x`, `y`, and `z` as dedicated unknown real numbers, and `n` as an unknown integer. Other unknown values can also be used, as long as they are one character and have no previous value (for example, `M`). The math kernel will attempt to simplify the expression if it contains any unknown.

### (Numerical) Solutions

A solution to a equation can be found by using the equality operator (`=`). For example `x^2-1=0` will evaluate to `x = -1 or x = 1`. Alternatively, the `solve` function can be used in a similar manner, returning a vector instead: `solve(x^2-1=0)` yields `[1, -1]`.

Solutions can be assigned to a variable. If it's a single solution, just the numerical value will be assigned. If there are multiple solutions, the vector of solutions will be assigned (if using `solve`), or the entire expression will be assigned (`x = -1 or x = 1` in the previous case).

### Substitutions

An unknown variable can be substituted by using the `where` operator. For example `4xy+2y where y=1` will evaluate to `4x+2`. Likewise, `4xy+2y where y=1,x=3` will evaluate to `14`.

## Integrals

Both definite and indefinite integration are possible. To create an integral, type <kbd>i</kbd>+<kbd>n</kbd>+<kbd>t</kbd>. By default, this will create a definite integral. To convert it to an indefinite integral, delete the bounds with <kbd>Backspace</kbd> or <kbd>Del</kbd>. While not necessary, the differential "d" can be added by pressing <kbd>Alt</kbd>+<kbd>d</kbd>.

## Summation

A sum can be created by typing <kbd>s</kbd>+<kbd>u</kbd>+<kbd>m</kbd>. The index of summation can be any unknown variable.

## Plotting

Plotting can be achieved with the `plot(expression[,min,max][,options],...)` function. For example, `plot(x^2)` will plot `x^2`. `plot(x^2, -10, 10)` will plot the same function on the interval `[-10, 10]`. A list of options can be found on the [Qalculate! Manual Pages Appendix A](https://qalculate.github.io/manual/qalculate-definitions-functions.html). Any expression can be plotted, as long as it is a function of `x` (or any variable, if changed with the `var` option).

## Matrices

Matrices can be added by hovering on a cell, click on the hamburger menu, and clicking `Insert Matrix`. A matrix has a maximum size of 5 by 5 when created. Additional rows and columns can be added by right clicking on the matrix, up to 10 by 10.

### Matrix Functions

*For a full list of matrix functions, see [Appendix A of the Qalculate! Manual Pages](https://qalculate.github.io/manual/qalculate-definitions-functions.html)*

`det(...)` Take the determinant of a square matrix

`identity(n)` Create an `n x n` identity matrix

`identity(M)` Create an identity matrix with the dimension of the square matrix `M`

`rk(...)` The rank of a matrix

`rref(...)` The row reduced echelon form of the matrix

`M^n` The `n`-th power of the square matrix `M`. If `n = -1`, it will return the inverse.

### Styling

Usually when using matrices and vectors, variables are styled to represent the underlying type. To type a vector accent, use `\vec`. To type a bolded matrix, type the variable, select it, right click, and change the font style using the context menu. Note that not all font styles change the underlying variable name, confirm whether or not the variable name has been changed using the variable viewer panel.

## Boolean Logic

Boolean logic can be performed with `and`, `or`, and `not` operators. The math kernel will attempt to simplify boolean expressions. The constants `true` and `false` can also be used in place of `1` and `0` respectively.

## Messages

If a math expression contains a warning or error, a message will appear beneath the expression but above the output. If the document is printed to PDF, messages will not print. For example, an integral without the variable of integration will throw an error, while an expression with extra operators will throw a warning message.

## Comments

An expression can become a comment by adding a number sign (`#`). Anything after the number sign will be ignored. If the number sign is the first character of the expression, nothing will be printed. This is useful for showing derivations without invoking calculation.