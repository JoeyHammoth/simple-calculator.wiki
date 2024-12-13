# Important Terminology #
- Scene graph: Tree data structure that arranges (and groups) graphical objects for easier logical representation.
- Stage: JavaFX representation of a native OS window. At any given time a stage can have a **single Scene** attached to it.
- Scene: Container for the JavaFX scene graph.

All elements in the JavaFX scene graph are represented as Node objects.

In the scene graph, many properties of a parent node are shared by children nodes. For instance, a transformation or an event applied to a parent node will also be applied recursively to its children. As such, a complex hierarchy of nodes can be viewed as a single node to simplify the programming model. We will explore transformations and events in later sections.