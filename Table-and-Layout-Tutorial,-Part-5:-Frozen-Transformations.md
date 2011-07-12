[[Part 1: The Goal|Table and Layout Tutorial, Part 1: The Goal]]  
[[Part 2: Resources and Selectors|Table and Layout Tutorial, Part 2: Resources and Selectors]]  
[[Part 3: Simple Transformations|Table and Layout Tutorial, Part 3: Simple Transformations]]  
[[Part 4: Duplicating Elements and Nested Transformations|Table and Layout Tutorial, Part 4: Duplicating Elements and Nested Transformations]]  
Part 5: Frozen Transformations, Including Snippets and Templates

(Comments to [Brian Marick](https://github.com/marick), please.)

Up to now, we've been computing transformations immediately. In a web server, though, the transformations have to be stored and run on demand. There are three common scenarios:

* The transformation is to take a list of nodes as input and produces another list as output.
* It takes an HTML resource as input and produces a list of nodes as output.
* It takes an HTML resource as input and produces strings as output.

## snippet*: nodes to nodes
## snippet: resource to nodes
## template: resource to strings
## Plugging into Noir
