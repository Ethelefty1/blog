
## Variable declaration
<br>
In order to make a variable, you have to declare it using let, const, or var. You must use **camelCasing** (first word lowercase and the rest of the words after uppercase). Each variable declarator has its own uses and times to use it.
<br>
<br>
**let**: Use this when you expect the vakue to change. This is the usual way people declare a variable, and is the most common.
<br>
<br>
example: let myFood = "burger"
<br>
<br>
**const**: use this when you domt want the value to change. when you want it to be a set thing that will stay constant.
<br>
<br>
example: const myName = "Elijah"
<br>
<br>
**var**: older syntax to let. you should not use it because of difference of scopes. 
<br>
<br>
example: var myAge = 27

![The difference between let var and const](/blog/images/let.png "let,const,var")

## Data types
In javascript, data types classify what a variable can hold, which defines in what way the data will be stored
<br>
<br>
**Strings**: This data type always uses quotation marks and is best used for usernames, emails, and postal codes.
<br>
<br>
Example: "Bacon egg and cheese"
<br> 
<br>
**Number**: no quotation marks and is a number(whole and decimal)
<br>
<br>
Examples: 124, 587.21
<br>
<br>
**Boolean**: a true or false value.
<br>
<br>
examples: true, false
<br>
<br>
A common error people make is thinking that having a number or true or false with quotation marks would be a number or a boolean, but that is nit the case. Any value no matter the content with quotation marks surrounding it is a string.
<br>
<br>
**Practice**
<br>
<br>
Question:What is the data type of "124"?
<br>
Answer: A string, because of the quotation marks
<br>
<br>
Question: what is the data type of false?
<br> 
Answer: boolean
<br>
<br>
Question: what is the data type of "false"?
<br> 
Answer: string
<br>
<br>
## The difference between null and undefined
in javascript, there are two different values that symbolize nothing be being there.
<br>
<br>
**null**: the programmer specifically says nothing is there.
<br>
<br>
**undefined*: there was never a value there.
<br>
<br>
![The difference between undefined and null](/blog/images/difference.png "undefined vs null")
<br>
## Checking data types
<br>
In order to check what type of value is in a variable, you can use **typeof**.
<br>
<br>
console.log(typeof "Ham and Cheese") = string
<br>
<br>
**Practice**


<br>
<br>
Question: What is typeof true?
<br>
<br>
Answer: boolean
<br>
<br>
Question: what is type of null
<br>
<br>
Answer:object, this is what the type of null is.
<br>
<br>
Question: what it typeof "36"?
<br>
<br>
Answer: string, pay attention to the parentheses.
<br>
<br>
## Variable casing
Each syntax has different types of ways to format names of variables. Each one is used for different declarators.
<br>
<br>
snake_case: this is normally used in python and is all lowecase with underscores between each word.
<br>
<br>
camelCasing: this is the mosr common casing used in javascript and starts lowercase and has a uppercase for each new word.
<br>
<br>
SCREAMING_SNAKE_CASE: use this for unchanging variables and all uppercase letters with a underscore between each word.
<br>
<br>
PascalCase: same thing as camelCasing but starts with a uppercase letter.
<br>
<br>
## Conclusion
Understanding variables, data types, and naming conventions is the foundation of writing clean and bug-free JavaScript. By knowing when to use let versus const, recognizing how quotes change a value's data type, and following standard rules like camelCase, you can store and manage data effectively. Keep practicing with typeof and experimenting with different variables—mastering these basics will make learning more advanced JavaScript concepts much easier!