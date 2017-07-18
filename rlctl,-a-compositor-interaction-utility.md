*(this page is currently a work in progress)*

**rlctl** is a proof of concept command line utility for interacting with the Rustland compositor from the outside. This is developed alongside the compositor and makes use of the built-in TCP functionality.

Features
--------

* focus: Switch the focus to a specific element/location
* tree: Sends back a list of elements in the window layout in a tree like format.
* runapp: Executes an application to start in the focused position of the layout.
* moveto: Moves an element in the layout to another place. 