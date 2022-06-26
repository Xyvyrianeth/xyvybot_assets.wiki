This command requests a simple coordinate plane, from (-150, -150) to (150, 150), that can graph any number of functions (so long as they are a combined length below 2000 characters). This is in no way meant to be a real graphing calculator and should not be treated as such, please do not take it seriously. It's just something I made for fun and kept adding to because I have no sense of priority.

This page contains all the things this calculator is capable of and explains how you must use these features for it to be effective.

+ [Calculator Use](#calculator-use)
  - [Inputting Equations](#inputting-equations)
  - [Assigning Functions](#assigning-functions)
  - [Colors](#colors)
  - [Arithmetic](#arithmetic)
  - [Inequalities](#inequalities)
+ [Supported Functions](#supported-functions)
  - [Roots](#roots)
  - [Trigonometric Functions](#trigonometric-functions)
  - [Logarithms](#logarithms)
+ [Other Techniques](#other-techniques)
  - [Scaling and Moving Graphs](#scaling-and-moving-graphs)

# Calculator Use

### Inputting Equations

This calculator is primarily modeled after a traditional Ti graphing calculator, where equations are being graphed as *y* in terms of *x*; i.e., *y* = *f*(*x*).

| Example Inputs |
| -- |
`y = 5x + 8; red`
`y = sqrt((50^2) - ((x + 5)^2)); green`
`y = asin((x - 50) / 50) * 50; blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/usage1.png)

You request a graph using the command `x!graph` and then put the function after that, separated with a space:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/usage2.png)

Note that you do not have to include `y =` for the command to work properly. `y = 5x + 8` will yield the same result as just `5x + 8`.

Any number of functions can be inputted at a time (so long as the message is 2000 characters or less), and you separate functions with newlines (shift + enter):

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/usage3.png)

### Assigning Functions

With this calculator, you can assign equations to specific letter values and recall them in later equations:
| Example Inputs | 
| -- |
`f(x) = x^2 / 150; red`
`g(x) = sin(x / pi); blue`
`(f(x) * g(x)); purple`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/func1.png)

Note that you cannot use the letters _e_, _x_, and _y_ for these functions.

### Colors

By default, every function will have its own color, but sometimes you might not like the color it gives, or you want your functions to be the same color, such as 2 halves of a circle.

| Example Inputs |
| -- |
`y = sqrt(50^2 - x^2); #00f`
`y = -sqrt(50^2 - x^2); blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/colors1.png)

To color a function manually, you include a hexadecimal color value (a `#` followed by 3 or 6 of any digit or character between a - f) on the same line as the function you want to be that color, separated with a semicolon (`;`):

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/colors2.png)

Hexadecimals are not case-sensitive, you don't have to worry about that.

`#00f` would be the same as `#0000ff` (Blue), in case you were wondering how 3-digit works.

You can also use from a list of several preset color names, if you don't want to learn hexadecimal but still want to use your own colors:

Color Name | Hexadecimal (6-digit)
---------- | ---------------------
Red | #FF0000
Orange | #FF7F00
Yellow | #FEFE33
Lime | #BFFF00
Green | #008000
Teal | #008080
Blue | #0000FF
Purple | #A020F0
Brown | #964B00
Pink | #FFC0CB

You can also hide an equation by using the word "hidden" instead of a color.

| Example Inputs |
| -- |
`f(x) = (x / 100)^2 * 100; hidden`
`y = f(x); red`
`y = -f(x); blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/hidden.png)

### Arithmetic

This calculator supports all 4 basic means of arithmetic (addition, subtraction, division, and multiplication) as well as parentheses, exponents, and absolute values.

| Example Inputs |
| -- |
`y = x + 50; red`
`y = x - 50; orange`
`y = x / 5; yellow`
`y = x * 5; lime`
`y = (x + 50) * 10; green`
`y = (-x + 50) / 10; teal`
`y = (x - 50)^2 / 10; blue`
`y = -\|x + 50\|; purple`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/basic1.png)

### Inequalities

Sometimes you might want more than just a line, or want to distinguish an area between two functions. Fortunately, I discovered an easy way to do that after I changed the way functions are drawn.

Inequalities are distinct from equalities in the fact they cover more than just a single line. For inequalities, you use > (greater than) or < (less than) in the place of = (equal to). You can also use ≥ (greater than or equal to) and ≤ (less than or equal to):
| Example Inputs |
| -- |
`y > x / 2 + 75`
`y ≥ -x * 2 + 150`
`y < x / 2 - 75`
`y ≤ -x * 2 - 150`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/inequalities1.png)

You can also use >= and <= in place of ≥ and ≤, respectively. The bot also accepts underlined > and < (\_\_>\_\_ and \_\_<\_\_).

# Supported Functions

_As of version 3.0.5, functions no longer have to be prepended with a backslash (\\)_. All functions automatically apply to any number or group of numbers (grouped via parentheses) that come after it, and some will even utilize bracketed ([ ]) numbers.

### Roots

Squaring or cubing numbers is rather simple, but a little more work has to be done to do the reverse of that.
Possibly the most common root used in any circumstance is a square root, so I decided that it should be allowed its own function:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/roots1.png)

If you want a root other than 2, you'll have to use the function `rt[n](x)` where *n* is the radicand of which you want to find for the radical *x*:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/roots2.png)

| Example Inputs |
| -- |
`y = sqrt(x) * 10 + 25; green`
`y = rt[3](x) * 10; red`
`y = rt[4](x) * 10 - 25; blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/roots3.png)

### Trigonometric Functions

This calculator includes the 3 basic trigonometry functions (sine, cosine, tangent) as well as the 3 arc- and -h variants for each.

| Example Inputs |
| -- |
`y = sin(x*pi/45) * 10 + 100; red`
`y = tan(x*pi/100) * 25; orange`
`y = asin(x/25) * 25 + 50; yellow`
`y = atanh((x-50)/25) * 25; lime`
`y = sinh((x+50)/5) * 5; green`
| `y = asinh(x) * 5 - 100; teal`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/trig1.png)

_As of version 3.0.6, it now includes Secant, Cosecant, and Cotangent, as well as the 3 arc- and -h variants for each!_

### Logarithms

By default, JavaScript includes base-e logarithms, or natural logarithms, but through a lot of effort I was able to include logarithms that let you determine the base yourself.

Logarithms are like inverted exponents. For example, the log of 16 with a base of 4 is 2, and 4^2 = 16. Logs are inputted as `log[n](a)` with _n_ being the base and _a_ being the target. Natural logarithms are logarithms of _a_ with a base of _e_, the exponential growth constant, and are inputted simply with `ln(a)`.

| Example Inputs |
| -- |
`y = ln(x / 20) * 20; red`
`y = log[x / 20](20) * 20; blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/logs.png)

# Other Techniques

### Scaling and Moving Graphs

Due to budget cuts, there is no encoded way to zoom in or out or scroll to view a different part of a given equation, but there are ways to modify an equation itself to get the same results. These ways are simple: simply modify every instance of *x* in the equation using addition, subtraction, division, or multiplication, or use these methods on the final equation itself.

To move a graph along the y-axis (up and down), you must add to or subtract from the entire equation. Add to move up, and subtract to move down:
| Example Inputs |
| -- |
`f(x) = sin(x / 10) * 10; green`
`y = f(x) + 75; red`
`y = f(x) - 75; blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/moveY.png)

To move a graph along the x-axis (left and right), you must add to or subtract from *x* directly. Add to move left, and subtract to move right:
| Example Inputs |
| -- |
`f(x) = x^2 / 5 - 75; green`
`y = f(x + 100); red`
`y = f(x - 100); blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/moveX.png)

To scale a graph along the y-axis, you must multiply or divide the entire equation. Multiply to expand, and divide to contract:
| Example Inputs |
| -- |
`f(x) = 10sin(x / 10); green`
`y = f(x) * 5 + 75; red`
`y = f(x) / 5 - 75; blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/scaleY.png)

When both moving and scaling along the _y_-axis at the same time, you must scale first *then* move.

To scale a graph along the x-axis, you must multiply or divide to *x* directly. Multiply to contract, and divide to expand:
| Example Inputs |
| -- |
`f(x) = x^2 / 5 - 75; green`
`y = f((x + 100) / 4); red`
`y = f((x - 100) * 4); blue`

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/graph/scaleX.png)

When both moving and scaling along the _x_-axis at the same time, you must move first *then* scale.

Scaling and moving vertically may seem inverted and backwards compared to scaling and moving horizontally, but there is a reason for it. When you scale and move horizontally, you're making direct modifications to all _x_ values. When you scale and move vertically, you're modifying the _y_ value. However, due to the nature of this calculator, _y_ cannot be modified directly, so instead, the same effect can be achieved by doing the opposite to the other side of the equation.