To ensure the health and sustainability of this project, we will be enforcing some basic programming hygiene.  
A pull request that does not satisfy the following rules will not be accepted.  

1. We'll be following [PEP8](https://www.python.org/dev/peps/pep-0008/).  
Make sure that it's reflected in your IDE setup (say PyCharm).   
In particular, lines should be less than 79 characters.

1. Non-tested code should be either in a `scripts/` or a `notebooks/` folder.  

1. Most code should be [tested](https://realpython.com/python-testing/).  
We will use `pytest` to run tests.

1. Refrain from writing comments describing the point of the code. Comments age badly.  
Instead, focus on writing focused, clear and eloquent code. Use explicit names that clarify the logic.  

1. Put regular effort into refactoring existing code. 

1. All pull requests to the `master` branch will require approval by another reviewer.  
We won't be using a `dev` branch.



Finally, if you haven't already read them, I **strongly encourage** you to read Robert Martin's [Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882), and Luciano Ramalho's [Fluent Python](https://www.amazon.com/Fluent-Python-Concise-Effective-Programming/dp/1491946008)



