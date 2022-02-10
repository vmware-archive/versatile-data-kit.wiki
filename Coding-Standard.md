:warning: In progress

We aim for:

* Code [maintainability](https://en.wikipedia.org/wiki/Maintainability)
* Low [coupling](https://en.wikipedia.org/wiki/Coupling_(computer_programming)#Types_of_coupling) and high [cohesion](https://en.wikipedia.org/wiki/Cohesion_(computer_science)#Types_of_cohesion)
* Simplicity (don't overengineer)

VDK coding styles aim for code style and formatting consistent across its components. The value of consistency is enabling automated formatting, avoiding back and forth reformatting, and making the code easy to read for all team members. 

## REST API and Services 
TODO
ideas: 
https://opensource.zalando.com/restful-api-guidelines/#100

We follow [12 factor app](https://12factor.net) recommendation for building web/api services. 

## Java 
TODO: maybe https://google.github.io/styleguide/javaguide.html

## Python

The coding standard is the Python regular [PEP 8](https://www.python.org/dev/peps/pep-0008/). It's enforced by [pre-commit hooks](https://github.com/vmware/versatile-data-kit/blob/main/.pre-commit-config.yaml#L18) like [black](https://github.com/psf/black) 

### Clarification on access modifiers in python

Python uses `_` (underscore) symbol to determine the access control for a specific data member or a member function of a class
- Public methods have not underscore prefix
- Protected methods or attributes have single underscore as prefix - for example `_execute_protected()`
- Private methods or attributes have double underscore as prefix - for example `__execute_private()`

### Public Python interfaces 

Any backwards compatibility guarantees apply only to public interfaces. Public interfaces are modules and packages defined or imported in vdk.api.*. unless the documentation explicitly declares them to be provisional or internal interfaces. Anything else is considered internal. All public interfaces (classes or methods) must have documentation.


## CLI (Command Line interfaces)

CLI is built following [12 Factor CLI Apps](https://medium.com/@jdxcode/12-factor-cli-apps-dd3c227a0e46) 

