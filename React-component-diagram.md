The diagram shows the interaction between React components.

'Components let you split the UI into independent, reusable pieces, and think about each piece in isolation.' - quoted from react website

This means that we will be able to build a modular user interface, where each module is a component. This will allow us to think about each component separately.
React components can take inputs from parent components and they use states to manipulate attributes.  

In the diagram we have the following notations:
* A square represents a React component.
* A dotted square represents a React component that might not be implemented.
* Dotted lines denote that the components are on the same level (can navigate from one to the other).
* Arrows with a full black head means that the parent component navigates to the child component.
* Arrows with an open head means that the children components are part of the parent component (i.e the parent component is made up of those children components).

**Diagram:**
![react_comp_diagram](https://user-images.githubusercontent.com/25393883/113432367-2ac80200-93d5-11eb-8853-91434840ec87.png)
