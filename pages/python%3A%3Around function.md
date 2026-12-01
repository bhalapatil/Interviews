- What is the round() function? #card
	- rounds floats to integers
- What are the rules for rounding used in python?#card
	- python uses a rounding methodology called the `bankers rounding` method
	- The methods rounds away from zero. ex 2.8 is rounded to 3 and -2.8 rounds to -3
	- The value is rounded to the closest even integer. Ex : 2.5 round to 2
- How to use the round function with the value and exponent? #card
	- The round function can take two parameters, the value and the exponent and has the form
		- ```python
		  y = round(value, exponent)
		  ```
		- The exponent is the power of $1/10$ to which the value is rounded. The exponent of 1 means round to 0.1 , 2 means .01 and so on
		- The exponent can also be negative. -1 means round to 10. -2 means round to 100
		- thus the round function can not only be used to round the values after the decimal value but also before the decimal value
		- ![image.png](../assets/image_1790506413501_0.png){:height 381, :width 623}
- How are floats handled by the round function? #card
	- ![image.png](../assets/image_1790506582415_0.png){:height 368, :width 617}
	-
-