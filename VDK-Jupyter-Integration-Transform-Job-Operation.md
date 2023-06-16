Overview
--------
With the integration of VDK (Versatile Data Kit) and Jupyter, we're unveiling a novel form of data job that incorporates notebook files. Within this innovative setup, a "notebook job" is commonly built around a single notebook file that encompasses all the SQL and Python code required for the data job. While it's certainly possible to have a combination of file types, such as .sql, .py, and .ipynb, this is less commonplace due to the standard development flow in the Jupyter notebook environment.

The advent of this new data job style catalyzes an interesting use case - transitioning from a traditional data job comprised solely of .py and .sql files (representing distinct job steps) to this fresh design which integrates notebooks.

In this comprehensive document, we will walk you through two practical strategies to perform this transformative operation. We will provide an in-depth analysis of the pros and cons of each approach to determine the most suitable choice. Through this exploration, we aim to provide valuable insights and assist in optimally leveraging this new data job format for specific needs.

Make sure you are familiar with [VDK dictionary](https://github.com/vmware/versatile-data-kit/wiki/dictionary) and [VDK Jupyter Integration](https://github.com/vmware/versatile-data-kit/tree/main/specs/vep-994-jupyter-notebook-integration) before continuing reading.

Data Jobs
---------
As previously outlined, we differentiate between two data job types: the initial variant excludes notebook files while the second variant includes them. To facilitate user understanding of these differences, we'll dissect a specific data job example [from those provided in VDK](https://github.com/vmware/versatile-data-kit/wiki/Examples).

To familiarize yourself with the data job, please refer to this [rest_job](https://github.com/vmware/versatile-data-kit/wiki/Ingesting-data-from-REST-API-into-Database). This source offers a comprehensive explanation of the data job, demonstrating its structure using only .py and .sql files.

Next, we will navigate through the notebook rendition of that job. Here's how the notebook version appears:
<img width="1730" alt="Screenshot 2023-06-16 at 16 05 29" src="https://github.com/vmware/versatile-data-kit/assets/87015481/d2500305-8f34-4597-a516-d055ce82b944">


The contrasts between these two versions are quite evident:

* In the notebook job, we consolidate the code from three distinct files into a single, comprehensive notebook file.
* The original variant necessitates the use of a 'run' function to utilize the 'job_input'. Contrarily, in the notebook variant, 'job_input' can be accessed directly.
* In the initial version, each file signifies a new data job step. However, in the notebook version, a single file encompasses multiple steps. (Note: Cells tagged with 'VDK' are considered individual steps).

Transform job
-------------
Let's delve into the transformation use case - specifically, how we can convert a job comprised solely of .py and .sql files into a notebook job.

We have two possible routes for this transformation. The first approach involves compiling all contents from the initial variant's files into a single comprehensive notebook file. In contrast, the second approach entails the creation of multiple notebooks - with several .sql files consolidated into one notebook, and each .py file encapsulated within its own notebook.

Regardless of the chosen method, it's important to emphasize that the sequence of code execution remains consistent in both scenarios. The operational flow of the job will be preserved in its original order, ensuring continuity and consistency of results.

* **Single notebook approach**

As previously discussed, one potential approach is to encapsulate each job step's code, which is originally contained in separate files, into a single comprehensive Jupyter notebook. The code from each individual file will be placed into a separate cell, maintaining the execution order from the original setup. Therefore, the cell corresponding to the first file to be executed will be positioned at the top of the notebook, while the cell associated with the last file will be located at the bottom. To facilitate tracking, all cells will be tagged with VDK.

For .sql files that contain only a single SQL statement, the cell corresponding to this step will execute the command `job_input.execute_query(statement_from_file)`. This straightforward translation ensures that no issues arise from .sql files.

However, the process becomes more complex when consolidating multiple Python files into a single Jupyter notebook due to potential scoping issues. If different files share function or variable names, complications can arise. To overcome this obstacle and maintain proper scoping, we propose a refactoring approach. By encapsulating the code within classes, we create separate scopes naturally. This technique ensures that overlapping names across different Python files do not cause conflict or confusion in the consolidated notebook.

The output we can expect from the transformation operation would closely resemble the following representation:
<img width="1470" alt="Screenshot 2023-06-16 at 16 40 39" src="https://github.com/vmware/versatile-data-kit/assets/87015481/14ddc0d0-8a28-472d-aabe-62761ecaa6fb">

The code is from [life-expectancy example](https://github.com/vmware/versatile-data-kit/tree/main/examples/life-expectancy).

Adopting this strategy may give rise to several challenges, a few of which are listed below:

> * **_Loss of Context:_** If a Python file relies on global variables or state, this context could be lost when the code is refactored into a class. The class methods won't have access to these global variables unless they are passed as arguments or made into class variables.
> *_** Conflicts with Other Classes or Modules:**_ When converting files to classes, you might inadvertently create classes with the same name as existing classes or modules in your project or Python's standard library, leading to naming conflicts.
> * **_Increased Complexity:_** Classes can make the code more complex, especially for novice programmers. Some Python files are straightforward scripts that do not benefit from the object-oriented nature of classes.
> * **_Incompatibility with Functional Code:_** If your original Python files were written in a functional programming style, translating them into a class may not be appropriate and could complicate matters.
> * **_Static Methods Limitations:_** If you're using static methods as in the provided example, remember that they don't have access to any instance-specific data or methods. This limits what they can do if your original Python files were designed with a lot of function interdependencies.
> * **_Dependency Inversion:_** If a second file uses functions from the first file, these functions would now be methods within the class of the first file. This could break the dependencies as methods within a class cannot be imported in the same way standalone functions can. You would need to instantiate the class or adjust the code structure to maintain access.

* **Multiple notebook approach**
