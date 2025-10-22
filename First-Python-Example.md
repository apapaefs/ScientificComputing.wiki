# A First Example in JupyterLab

JupyterLab is a web-based, interactive development environment for notebooks, code, and data. Here, we will use it to run Python code. 

First, log into the JupyterHub server on Timur: https://github.com/apapaefs/FirstYearScholars/wiki#logging-into-the-jupyterhub-server.

After you have performed step 4, you should have a new notebook open called ```Untitled.ipynb```. You can write code in there. 

As a first test, let's load the NumPy (numerical Python) module and use it to get the value of π. 

Type: 

```python
import numpy as np

print("The value of pi is", np.pi)
```

To "execute" the block of code, make sure it is currently active and either press the "play" button, or hit Shift-Enter. 

If this successful, then congratulations, you've written your first Python script!

You can also use Python to calculate the value of $π^2$. In the same notebook, add in a following block:

```python
pisq = np.pi**2 
```

This has created a new variable called ```pisq``` and assigned it to the value of $π^2$. 

You can now print it by adding:

```python
print("The value of pi^2 is", pisq)
```

As an exercise: figure out how to get the value of the Euler constant from NumPy! (See the NumPy manual on the web). 
