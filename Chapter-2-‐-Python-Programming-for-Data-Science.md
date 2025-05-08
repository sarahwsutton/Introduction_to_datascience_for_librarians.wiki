### 2.1 Introduction ###

This chapter includes example code snippets and code exercises. This version of the chapter includes images of the code snippets and coding exercises paired with images of their expected outputs. Readers are encouraged to download the [interactive (.ipynb) version of this chapter](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/Chapter%202.ipynb) then open it using Google Colab as is described below. To use the interactive file, click on the link then use the download icon as pictured in Figure 2.1.1 below to download a copy of the interactive file to your local machine. 

#### Figure 2.1.1 GitHub file download link
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/DownloadFile.png)

Once you have downloaded the file you will be able to upload it to your Google drive and click on it to open it in Google Colab. Once it is open you will be able to run the code snippets and compare the outputs you get to the outputs pictured in this version of the chapter.

### 2.2 Getting started in Google CoLab

There are a number of platforms on which Python code can be used and written. In data science these are often called integrated development environments, or IDEs for short. An IDE is a software application that combines multiple tools into a single interface or platform. Working in a programming interface makes programming (and troubleshooting or de-bugging) faster and more efficient, not to mention easier to learn.

IDEs come in a variety of levels of complexity from simple, like Google Colaboratory (Colab for short) to very robust, like Anaconda. IDEs simplify the process of sending commands to a computer's operating system. For instance, you might see a drop down menu to use for choosing the folder into which you save the files you create. IDEs work similarly to a graphical user interface (GUI) such as those used to communicate with library database like the EbscoHost platform.

In addition to IDEs, many advanced programmers will use their computer's command line interface, or CLI for short. The CLI appears as an almost blank window, see Figure 2.2.1. It is text-based means of communicating commands to a computer's operating system. Some CLIs will appear with a black background and white or green text.

#### Figure 2.2.1 Command line interface on my Macbook Air.
![Command line interface](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/2-1CLI.jpg)

For the exercises and examples in this book we'll be using Google Colab instead of the command line interface because you can store files on an existing Google account and because it does not require you to download and configure any new software to use it. It is recommended for this course that you use your student Google account with Colab.

### Exercise 2.1 Using Google Colab - Create a New Colab Notebook
#### Step 1 ####
To get started, you should navigate to and log in to your student Google account. Once there, it is recommended that you create a new folder in which to save the files you create while working through the exercises in this book.

After you've created that new folder, open it, then use the "+ New" icon to open a new Colab file. See Figure 2.3

#### Figure 2.3 Opening a new Colab file
![pop-up windows in Google Colab](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/2-2NewColabNotebook.jpg)

Your new file will be blank and have the name "Untitled.ipynb". It will have a single code box, see Figure 2.3.

#### Step 2 ####
Take a few minutes to hover your mouse over the various icons on your screen to see what they do. In the exercises in this book we'll primarily be using the Files icon on the left hand navigation menu, the + Text and the + Code icons, and the "File" drop down menu.

#### Step 3 ####
Give your file a new name by selecting the existing file name (the letters and numbers preceding the ".ipynb") then typing your new file name. Then either click on File and choose Save OR use the keyboard short cut CNTL+S to save your file with the new name. Check your Google drive folder to see if the new file appeared in the correct folder.

***Congratulations!***
 You've just created your first Python notebook, which uses the file type ".ipynb".


### 2.3 Syntax ###

The Oxford English dictionary definition of *syntax* is "The set of rules and principles in a language according to which words, phrases, and clauses are arranged to create well-formed sentences."  In the context of grammar, to be *well-formed* means to conform to the rules of grammar. In Python (and other programming languages), to be well-formed means to conform to the rules of Python, that is, to conform to Python syntax. This is important to us because only statements and commands that are well-formed, that is, correctly formatted according to the rules of the Python language will run correctly and output what is asked of them.

#### *Indentation* ###
Some programming languages use indentation to make the code human readable, but Python uses it to identify lines of code that "go together." It's often used for a complex command that includes multiple steps. For instance, if you want to execute one command or another depending on something you'd use a command called an "if" statement. Say you wanted to print the word "correct" if the answer to a simple mathematical operation is correct, you could ask for it this way:
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/Output2-1.png)

**NOTE:** In Python, print() is a function that sends whatever you've asked it to print to your screen (inside the parentheses), not to an actual printer.
___
### Sidebar: Elements of a Code Snippet and Output in Colab
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/Sidebar%20ch%202%20elements%20of%20a%20code%20snippet.png)
___

#### *Functions* ####

We're talking about functions in this section about syntax because functions also have rules to be followed in order for them to work correctly.

A Python **function** is a pre-written piece of code that sends a command to the computer. Python syntax requires that a function have no spaces in their names and that they be followed by parentheses. Sometimes a function needs an **argument**, that is, additional information, in order to run correctly. The argument(s) are placed between the function's parentheses. Sometimes the argument must be enclosed in quotation marks. When you use an argument in a function, you are said to have **passed** the argument to the function.

### Exercise 2.2 ####

print() is a simple function that will send whatever argument you include between the parentheses to your screen (which you saw in Exercise 2.1). Let's give it a try. In the code block below, replace "your name here" with your name (including the quotation marks).

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/Ex%202.2.png)

### 2.3 Comments ###

When you precede a line in a block of code with a hash mark, #, Python will read it as a comment and not act on whatever follows the hash mark. Comments are used to make code more readable, to explain a piece of code, and to prevent a piece of code from being executed while keeping it visible.

Comments made with a hash mark can only be use on a single line. If you need more than one line for your comment, use a triple set of quotation marks before and after your multi-line comments.

What do you think will be output to your screen based on the following code with comments?

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/2.3%20output.png)

### 2.4 Variables and data types ###

In order to work with data in Python, you have to give it a name and a value. The combination is referred to as a **variable**.The variable name is how you will refer to the data when you want the computer to do somthing with it. The value is the data itself. The value can be a single number or letter or a huge list of things.

Let's continue working with the print() function to look at a simple example of a variable.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/2.4.1%20output.png)

You can also use Python to do other thing to variables, like add them together.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/2.4.2%20output.png)

Notice that I didn't have to re-define x, it was still equal to 13 because Python once you've assigned a value to a variable, it doesn't change unless you take an action to change it.

It's important to know that variable names are case sensitive. It's also important not to use words Python is already using as variable names. Use the code below to view a list of these words that should not be used as variable names.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/2.4.3%20output.png)
Note that the output in this image is partial. You should open the interactive version of this chapter and run this code snippet to see the whole list.
