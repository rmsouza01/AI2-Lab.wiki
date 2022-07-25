# Python Packages, Programming Environments, and Extensions

The Python programming language was created in 1991. It is an interpreted, high-level, and general-purpose programming language. Let's discuss what this means:

- **Interpreted**: Python does not convert code to machine language before executing. When Python code is interpreted, its syntax is read and then executed directly, with no compilation stage. A program called an interpreter reads each program statement, following the program flow, then decides what to do and does it.

- **High-level**: Python is considered a high-level programming language because its syntax is closer to human languages and further from machine language.

- **General-purpose**: Python is used across multiple domains, such as backend web development, scientific computing, data analysis, and machine learning.

Python comes installed by default on many operational systems (OS), such as Linux and Mac OS. You can also install it using software distributions like [Anaconda](https://www.anaconda.com/) and [Miniconda](https://docs.conda.io/en/latest/miniconda.html). Anaconda comes with over 150 data science packages, whereas Miniconda comes with a handful of what is needed.

## Managing Python Packages

There are a number o freely available Python packages that are useful for a number of different domains. In this course, we focus mostly on the functions that come natively with Python, but we will also discuss the *Numerical Python* ([NumPy](https://numpy.org/)) library, which is used to process multi-dimensional arrays, and [*matplotlib*](https://matplotlib.org/), which is used for creating static, animated, and interactive visualizations.

There are two main tools for managing Python packages: [*pip*](https://pypi.org/project/pip/) and [*conda*](https://docs.conda.io/en/latest/). Installing a package is as simple as typing:

```console
foo@bar:~$ pip install <package name>
```

```console
foo@bar:~$ conda install <package name>
```

*pip* only installs Python packages that are available in the Python Package Index([PyPI](https://pypi.org/)). *conda* on the other hand can install not just Python packages but Python itself, executable files and other third-party software. *conda* searches [conda-forge](https://conda-forge.org/) for the software it is going to install.

## Virtual Environments

It is very common to work on multiple Python projects, which may have different package requirements. For example, project A requires package X version 1.0, while project B requires the same package but version 2.0. A virtual environment is a tool that helps to keep dependencies required by different projects separate by creating isolated Python virtual environments for them. 

Having one new virtual environment for every Python project you work on is generally recommended. So the dependencies of every project are isolated from the system (*i.e.,* not in the global Python installation that comes in Linux and Mac computers) and each other. With *pip*, you can install a module named [*virtualenv*](https://virtualenv.pypa.io/en/latest/), which is a tool to create isolated Python environments. *virtualenv* creates a folder which contains all the necessary executables to use the packages that a Python project would need. With *conda*, you have a built-in module to create virtual environments ([link](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)). 


## Programming Environments and Extensions

An integrated development environment (IDE) is a software application that provides a place for computer programmers to develop software efficiently. An IDE often has at least a source code editor and a debugger. IDEs often allow you to install extensions meant to make your life as a programmer easier. For example, in this class, you are learning Python programming, and you are programming using your own local computer. You can install extensions to allow you to code using other programming languages, or you may want to run your code on a remote server (i.e., the cloud). For that effect, you can install an ssh extension ([secure shell[(https://www.ssh.com/)), to access the remote server from your locally installed IDE.

- [PyCharm](https://www.jetbrains.com/pycharm/): A powerful Python IDE (*Integrated Development Environment*). Students can get a free license!
- [Visual Studio Code](https://code.visualstudio.com/): Another powerful IDE with a Python extension.
