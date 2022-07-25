# Python Packages and Programming Environments

The Python programming language was created in 1991. It is an interpreted, high-level, and general-purpose programming language. Let's discuss what this means:

- **Interpreted**: Python does not convert code to machine language before executing. When Python code is interpreted, its syntax is read and then executed directly, with no compilation stage. A program called an interpreter reads each program statement, following the program flow, then decides what to do and does it.

- **High-level**: Python is considered a high-level programming language because its syntax is closer to human languages and further from machine language.

- **General-purpose**: Python is used across multiple domains, such as backend web development, scientific computing, data analysis, and machine learning.

Python comes installed by default on many operational systems (OS), such as Linux and Mac OS. You can also install it using software distributions like [Anaconda](https://www.anaconda.com/) and [Miniconda](https://docs.conda.io/en/latest/miniconda.html). Anaconda comes with over 150 data science packages, whereas Miniconda comes with a handful of what is needed.

## Managing Python Packages

There are a number o freely available Python packages that are useful for a number of different domains. In this course, we focus mostly on the functions that come natively with Python, but we will also discuss the *Numerical Python* ([NumPy](https://numpy.org/)) library, which is used to process multi-dimensional arrays, and [*matplotlib*](https://matplotlib.org/), which is used for creating static, animated, and interactive visualizations.

There are two main tools for managing Python packages: [*pip*](https://pypi.org/project/pip/) and [*conda*](https://docs.conda.io/en/latest/). Installing a package is as simple as typing:

```console
foo@bar:~$ pip install <package number>
```

```console
foo@bar:~$ conda install <package number>
```


