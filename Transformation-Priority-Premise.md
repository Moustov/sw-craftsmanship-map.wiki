Uncle Bob's foundational article: 
* https://blog.cleancoder.com/uncle-bob/2013/05/27/TheTransformationPriorityPremise.html
 > "[...]Refactorings have counterparts called Transformations. Refactorings are simple operations that change the structure of code without changing its behavior. Transformations are simple operations that change the behavior of code. Transformations can be used as the sole means for passing the currently failing test in the red/green/refactor cycle. Transformations have a priority, or a preferred ordering, which if maintained, by the ordering of the tests, will prevent impasses, or long outages in the red/green/refactor cycle."
**The Transformations**
1.     ({} → nil) no code at all → code that employs nil
1.     (nil → constant)
1.     (constant → constant+) a simple constant to a more complex constant
1.     (constant → scalar) replacing a constant with a variable or an argument
1.     (statement → statements) adding more unconditional statements.
1.     (unconditional → if) splitting the execution path
1.     (scalar → array)
1.     (array → container)
1.     (statement → tail-recursion)
1.     (if → while)
1.     (statement → non-tail-recursion)
1.     (expression → function) replacing an expression with a function or algorithm
1.     (variable → assignment) replacing the value of a variable.
1.     (case) adding a case (or else) to an existing switch or if
_Uncle Bob also explicitly stated: "There are likely others". _

* [—Maura Valentino](https://science.jrank.org/programming/Transformation_Priority_Premis.html)
 > "TPP promises to improve the efficiency of developers working in a TDD environment by helping to avoid impasses. It provides useful means of overcoming obstacles in designing and implementing unit tests. Though the specific list of transformations applied may vary among developers, the premise of prioritizing simplicity establishes a system that is easy to follow. The technique is likely to increase in importance and applicability as it is studied, improved, and formalized."

* :movie_camera: NDC Conference (c2014): [Robert C. Martin - Advanced TDD: The Transformation Priority Premise](https://vimeo.com/97516288)
 > "Once you start to get good at TDD, you begin to learn the nuances of the discipline such as the fact that tests and code grow in very opposite directions. As the tests get more specific, the code gets more generic. You also begin to learn that in the red/green/refactor cycle there are just a few standard gestures that move a test from red to green. In this talk, Uncle Bob will discuss those gestures, called transformations, and will present the idea that they when applied in a particular order and priority they can have a profound effect on the resulting code. This one is at the bleeding edge of TDD research; and will leave you with something to ponder."