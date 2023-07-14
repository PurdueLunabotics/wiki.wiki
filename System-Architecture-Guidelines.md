# Introduction
The purpose of this page is to provide a guide for creating and interpreting system architecture diagrams. This page will discuss why system architecture diagrams are important, the "language" to follow for creating diagrams, and the recommended tools for creating them.

# Purpose and Goals
As with every documentation, there must be a good reason why we need System Architecture Diagrams to be created. While keeping track of abstract ideas about how a system is supposed to function can be doable in an individual's mind, this quickly becomes impractical when multiple individuals are working on the system. Creating a visual representation of the system makes sure everyone knows what the system is, and provides insights that may not otherwise materialize in other forms. Of course, part of NASA's Systems Engineering Paper also requires some diagrams, but this would not be a requirement for general club members if it didn't serve a purpose greater than just "for the competition." These guidelines will help construct system diagrams that outline a system's function and highlight relationships between system elements and other systems. System architecture diagrams also go hand-in-hand with the creation of system requirements as the creation processes are inevitably intertwined.

# Iconogrophy and Standards
Because of the visual nature of diagrams, much of the guidelines will focus on what specific shapes, sizes, and colors will represent, as shown in the example iconography depiction below. A sample diagram is also included below.

### Note: The below diagrams are old. Please use "architecture" instead of "diagram" in the title

![](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/System%20Diagram%20example.jpg)
![](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/RMR%20System%20Diagram.jpg)

Any system, subsystem, or component will be represented using a rectangle. Black box systems will simply be the name of the system inside a small rectangle. White box systems will be represented by a rectangular border with a title for the name of the system. In essence, a black box system is a white box system that has no internal elements (hence the name).

Arrows represent the interfaces (relationships) between systems. **Solid** lines represent **mechanical** interfaces, **dotted** lines (might show up just as a thinner line depending on resolution, which is acceptable) represent **electrical and magnetic** interfaces, and **dashed** lines represent **data** interfaces. Any connections between systems MUST have an arrowhead. Arrows cannot be double-headed, so two-way relationships must be split into two arrows. Arrows MUST originate and terminate at black box systems. This means arrows cannot go into or out of white box systems (only their components), and cannot go into or out of nowhere.

To label the interfaces, place text near the arrow line. The text can either fully describe the interface or have a number identifying the interface. If numbers are used, a separate list on the diagram should then fully describe the interface that each number refers to. All labels must EITHER be full descriptions or numbers, they cannot mix on the same diagram. Place labels so that they are obvious as to which interface it describes, but should multiple labels be in the vicinity of an interface, the uppermost and left-most label takes precedence. Labels MUST NOT intersect with interface lines or system boundaries.

A title must accompany the system diagram above it. The title should be much bigger and stand out compared to the rest of the text of the diagram.

Note that the location of an interface fork is important. If the fork is inside a system boundary, that system is responsible for doing and handling the split. If the fork is outside the system boundary, that split happens before it reaches the system, and from the system's perspective, receives two separate interfaces.

Colors should only be used when categorizing systems, subsystems, and components. Please stick to black and white if they do not need to be used.

The use of rounded aesthetics is encouraged, but any aesthetic theme will be acceptable if it is consistent across the diagram. Other aesthetic choices are up to the system diagram author(s) but should maintain consistency throughout the diagram.

Note that the standards above apply to official deliverables and do not apply as requirements for brainstorming work, however, these can help serve as a guide when generating ideas.

# Tools to Create System Diagrams
There are many tools for creating system diagrams, both online and in an app form. A powerful free option is called [diagrams.net](https://www.diagrams.net/), which comes with both online and app versions. Other options include [Lucidchart](www.lucidchart.com), [Zen Flowchart](https://www.zenflowchart.com/), and [SmartDraw](https://www.smartdraw.com/).