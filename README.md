# Python_practice
Analysing datasets using python

## Installing My Python Tools to Running My First Python Programs
This article documents my first steps—from installing the required software to organising my workspace and writing my first practice programs. Although I have not yet started building full Python projects, setting up a proper development environment has already made my learning process much smoother.

##Why use Python?##
Python is one of the most beginner-friendly programming languages available today. Its clean syntax makes it easier to read and write compared to many other programming languages, while its versatility allows developers to build websites, automate repetitive tasks, analyse data, create machine learning models, and much more.
As someone interested in data analytics, Python is an essential skill because it integrates well with popular libraries. Learning Python is therefore an investment that will support my future work in data analysis and visualisation.

##Step 1: Installing the necessary tools##
The first tool I installed was Visual Studio Code (VS Code). Rather than downloading it from third-party websites, I downloaded it directly from the official Visual Studio Code website. Installing software from official sources helps ensure that the application is secure, up to date, and free from unwanted modifications.
VS Code is a lightweight yet powerful code editor developed by Microsoft. It supports many programming languages and can be extended using plugins, making it an excellent choice for beginners and professional developers alike. Some of the features that immediately stood out to me include:
- Integrated terminal
- Syntax highlighting
- Intelligent code completion
- Debugging support
- Extension marketplace
- Git integration

Having one application that brings all these features together makes writing code much more convenient.

##Step 2: Installing Python##

After installing VS Code, I downloaded and installed the latest version of Python. Installing Python is important because it provides the interpreter responsible for executing Python programs. Without the interpreter installed, VS Code would only be able to display the code but would not actually run it.
To verify that Python had been installed correctly, I opened the terminal and ran:

``python --version``

or

``python3 --version``

The terminal displayed the installed Python version, confirming that everything had been installed successfully. I also checked the Python package manager by running:

``pip --version``

Having pip available means I can later install third-party libraries such as:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

These libraries will become important as I continue learning data analytics.

##Step 3: Installing Jupyter Notebook##

Since my learning path includes data analytics, I also installed Jupyter Notebook. Unlike traditional Python scripts, Jupyter allows code to be written and executed one section at a time. This makes experimentation much easier because I can immediately see the output of each code cell without running the entire program.
Jupyter notebooks use the .ipynb file extension. The notebook environment combines executable code, explanations, equations, and visualisations into one document, making it ideal for learning and documenting work.

##Step 4: Organising My Workspace##
Instead of saving everything in one location, I created two separate folders:

``Python/``

This folder will contain all my standard Python scripts using the .py extension. I also created another folder:

``Jupyter-Note-Book/``

This folder is dedicated to all my Jupyter Notebook files using the ``.ipynb`` extension. Keeping these two environments separate makes it easier to locate files and keeps my workspace clean as the number of projects grows. Good folder organisation may seem like a small detail, but it becomes increasingly important as projects become larger.

##Step 5: Writing My First Practice Programs##

Although I have not yet started building complete Python applications, I have already begun practicing basic Python concepts inside Jupyter Notebook.
Working inside notebooks has helped me become comfortable with:

- Executing code cells
- Editing previous code
- Running cells multiple times
- Viewing immediate output
- Learning from small experiments

For example, one of the very first programs any Python beginner writes is:

```python
print("Hello World!")
```

Running this simple program confirms that Python is installed correctly and introduces the basic print() function. I also experimented with simple variables:

```python
name = "Dennis"
age = 27

print(name)
print(age)
```

Basic arithmetic operations are equally straightforward:

```python
x = 15
y = 10

print(x + y)
print(x - y)
print(x * y)
print(x / y)
```

Practicing these small examples helps build confidence before moving on to more advanced topics.

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/vo0dif5xgo2v44cs3zgf.png)

##Starting with Jupyter Notebook##
Many beginners immediately begin writing Python scripts inside VS Code. I chose to spend some time practicing in Jupyter Notebook first because it offers a more interactive learning experience. Some of the advantages include:

- Immediate execution of individual code cells
- Easy testing of small ideas
- Ability to correct mistakes without rerunning an entire program
- Better organisation of notes alongside code
- Excellent environment for data analysis

This interactive workflow allows me to concentrate on understanding Python concepts instead of worrying about writing large programs.

##My Current Learning Stage##
Although my original goal was simply to install the necessary tools and ensure everything was working correctly, I found myself progressing much further than I expected. Once my development environment was ready, I continued practising inside Jupyter Notebook and gradually became comfortable writing small Python programs.
So far, I have explored several fundamental Python concepts that every beginner should understand. These include creating and naming variables correctly, working with different data types, converting values between types through type casting, accepting user input, displaying formatted output, and documenting code using comments. I have also begun working with strings, learning how Python stores and manipulates text—an essential skill for anyone planning to work in data analytics.
One thing I have appreciated throughout this learning process is that every topic builds naturally upon the previous one. Understanding variables makes it easier to understand data types. Learning data types prepares you for type casting, while strings become especially useful when working with real-world datasets that require cleaning and formatting.
Although the programs I have written are still relatively small, they have given me confidence in reading Python syntax, understanding program flow, and solving simple problems. More importantly, I now have a solid foundation that will support more advanced topics such as functions, file handling, data analysis libraries, and automation.

##Next Steps##
With my development environment fully configured and the fundamentals now behind me, my next step is to begin writing larger Python scripts inside VS Code while continuing to use Jupyter Notebook for experimentation and learning.
I look forward to exploring concepts such as control flow, loops, functions, modules, file handling, exception handling, and eventually using powerful libraries like Pandas, NumPy, and Matplotlib for data analysis. My long-term goal is to combine Python with SQL, Excel, and Power BI to build complete data analytics projects and continue documenting my learning journey along the way.

GitHub repository: https://github.com/KratosOCS/Python_practice
Dev.to article link: https://dev.to/denoh/installing-my-python-tools-to-running-my-first-python-programs-3glh