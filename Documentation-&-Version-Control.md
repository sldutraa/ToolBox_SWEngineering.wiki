**Documentation** can be done for different proposals, also they might have different levels of detail and guidance.

Some examples of documentation levels are:
* **In-line Comments (#)**- basic comment(s) added to explain a specific line of your code;
  * Often used to guide a reader throughout the major steps of a complex/long code.
* **Docstrings (""")** - also done inside the code itself, but commonly used on top of a function or module to explain what they do. Best practice is that each function ideally need a docstring to:
  * Explain function's purpose;
  * List the arguments with an explanation of it as well as the data type it shall receive;
  * Describe the output of the function and how it is obtained.
  
   Additional information in the following links: [PEP257](https://peps.python.org/pep-0257/) & [numpydoc](https://numpydoc.readthedocs.io/en/latest/format.html)


* **Project Level** - the well-known README file added into a project folder to give an overview about structure and main functionalities of the files. It must contain at least:
  * An explanation about the project and what it does;
  * A list of files/code dependencies;
  * Clear instructions on how to use the files.
   
   Good examples of README: [scikit-learn](https://github.com/scikit-learn/scikit-learn) & [Bootstrap](https://github.com/twbs/bootstrap/blob/main/README.md)

***

**Version Control**
Good practices in versioning control include having besides the master also a development branch.
* Master Branch: contain all stable, tested and verified versions of the project.
* Development Branch: contain all work in progress and can also be used to originated other branches for different development tasks. 

Additionally, all the **work in progress shall be performed in a local branch**. Merging/Pushing to remote branches are recommended only when code runs properly to avoid co-workers to face some issues.

Another good practice is to **commit changes with comments while working** in developing a task, it helps to track the evolution of the code, and in case something goes wrong or the results are not improving as expected you can easily check the log history and go back to the most suitable commit.

**Merge Conflicts** can appear when two or more branches have changed the same file and pushed it. In this case it is necessary to instruct Git which change shall be taken. More on Merge Conflicts [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts).

This [article](https://nvie.com/posts/a-successful-git-branching-model/) provides more information on how to deal with branches, tags and release control using Git. 
  