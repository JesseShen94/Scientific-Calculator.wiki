<h1>Design Documentation</h1>

<h2>Design Summary</h2>

<h3>Design Structure</h3>

**Interface:** 

1.  Welcome Interface

2.  User Interface

**Java.class:**

1.  MainActivity.java: 

        the main activity of the app, which can respond users' clicking action, call other class, print 
        input equation and result that is returned.

2.  Calculate.java: 

        *#input* a String formula; *#output* a String result. This class will be called by 
        *MainActivity.java*

        used to calculate the equation and return the result. (Internal functions' details seen at 
        comments next to codes in the class.)

3.  Welcome.java:

        the class to define *Welcome Interface*.

4.  Transformation.java:

        this class will be called by *MainActivity.java*

        used to transform input equation to the form which can be idetified by *Calculate.java*. This 
        class is also used for assigning the value of variables *X* and *Y* while user is defining 
        functions.  

<h3>Process Chart</h3>

![1bgYpVaGuf4yOI9y-Fpz6FbycRvV3sR59](https://drive.google.com/uc?export=view&id=1bgYpVaGuf4yOI9y-Fpz6FbycRvV3sR59)

<h3>Functions Design<h3>

    The SCCL can a legal input equation including functions below:
        numbers[0~9], *E*, *PI*, *.*, *+*, *-*, *x*, */*, *=*, *Delete*, *AllClear*, *Nagetive*, *lg*, 
        *ln*, *Pow*, *Sqrt*, *sin*, *cos*, *tan*, *(*, *)*, *X*, *Y*, *Save*, *Load*, *Assign*.

1.  Scientific Keyboard Support: 

    All buttons responce will add a String to the String #input. When it's not a number, it will also 
    add a "_" both before and after (e.g., when get clicking "+", #input will show a "+" at the las char,
    and String #function which will be sent to Calculate.java, will add "_+_". The "_" is used to split
    the String to identified by functions.

    While Calculate.java find a special math symbol such as "sin", it will immediately calculate sin + 
    the next number, then replace the "sin" by the result and replace the next number as " ". This 
    function is for simplify the calculate process.   

2.  Parsing & execution equation with brackets

    To deal with brackets, the first step is use Calculate.transform() to change the equation from infix
    notation to postfix notation. Postfix notation is a language of math notation easier for computer to
    read.

    After transforming, use stack to store the elements one by one, when it finds ")", get the closest 
    "(" in stack and calculate the numbers and operator in bracket. Then use the result as a new number 
    and continue.

3.  Equation editing

    Using delete button implement formula editing. When the index of null character equals the length of the input String minus3, we can judge that it can execute delete action. After the execution complete, print input string on the inputview.

    

4.  Defining function
   
    Using save, load and assign buttons define, save, load and assign functions. Firstly, input function formula in input. Click save function, the function would be saved by SCCL. Secondly, assign any value for function. There are four circumstance:1) the function just contains variable X, after clicking assign button, print "input X' on the screen, input any value and click assign button again, variable X would be assigned. After that, customer can do any actions to this formula. 2) the function just contains variable Y, the operation process is the same as before. 3) the function contains both X and Y. For the first time click assign, print "input X,Y" on the screen. After input one value, the app would recommend customer input another value, after the third clicking assign and input another value ,the formula have been assigned completed. In the any time of operation, call load button would load the function saved before.
 
5.  Save and Load
    
    use Andriod Stream to save and load 

<h2>Testing Summary</h2>

<h3>Unit Testing:</h3>

    Test the functions used in the MainActivity using methods including boundary values, traversal, 
    combination, etc.

1.  CalculateTest.java:
        Composed by getResult()test, transform()test, fixNotation() test, calInspecial() test.

        Set up six String arrays which are:
 
        *oneNotation:* including strings with one notation 

        *towNotation:* including Strings with two notations, 

        *threeNotation:* including strings with three notations

        *fourNotation:* including strings with four notations and ErrorFuction including illegal 
        functions.
  
        All the strings in there stringArrays are in the form which have been processed by the function 
        *Transformation.transform*.

2.  TransformationTest.java
        Set up four String arrays which are *functionWithX*, *functionWithY*, *functionWithXY*, 
        *functionWithNovariable*. 

        These test cases would be tested by *assignNumber()*, *assignX()*, *assignY()*, 
        *assignXY()*, *transfer()*. 



<h3>Espresso Testing</h3>

    Use Espresso for UI testing, using method of onVIew().perfrom().check() to test whether the buttons 
    are responsive.