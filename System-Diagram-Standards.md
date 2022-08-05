# Introduction
The purpose of this page is to provide a common standard for creating and interpreting system diagrams. This page will discuss why system diagrams are necessary, the "language" to follow for creating official diagrams, and the recommended tools for creating them.

# Purpose and Goals
As with every documentation, there must be a good reason why we need System Diagrams to be created. While keeping track of abstract ideas about how a system is supposed to function can be doable in an individual's mind, this quickly becomes impractical when multiple individuals are working on the system. Creating a visual representation of the system makes sure everyone knows what the system is, and provides insights that may not otherwise materialize in other forms. Of course, part of NASA's Systems Engineering Paper also requires some diagrams, but this would not be a requirement for general club members if it didn't serve a purpose greater than just "for the competition." These standards will help construct system diagrams that outline the function of a system as well as highlight relationships between system elements and with other systems. System diagrams also go hand-in-hand with the creation of system requirements as the creation of helps the creation of the other.

# Iconogrophy and Standards
Because of the visual nature of system diagrams, much of the standards will focus on what specific shapes, sizes, and colors will represent, as shown in the example iconography depiction below.

![](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/System%20Diagram%20example.jpg)

Any system, subsystem, or component will be represented using a rectangle. Black box systems will simply be the name of the system inside a small rectangle. White box systems will be represented by a rectangular border with a title for the name of the system. In essence, a black box system is a white box system that has no internal elements (hence the name).

Arrows represent the interfaces (relationships) between systems. **Solid** lines represent **mechanical** interfaces, **dotted** lines (might show up just as a thinner line depending on resolution, which is acceptable) represent **electrical and magnetic** interfaces, and **dashed** lines represent **data** interfaces. Any connections between systems MUST have an arrowhead. Arrows cannot be double-headed, so two-way relationships must be split into two arrows. Arrows MUST originate and terminate at black box systems. This means arrows cannot go into or out of white box systems (only their components), and cannot go into or out of nowhere.

To label the interfaces, place text near the arrow line. The text can either fully describe the interface or have a number identifying the interface. If numbers are used, a separate list on the diagram should then fully describe the interface that each number refers to. All labels must EITHER be full descriptions or numbers, they cannot mix on the same diagram. Place labels so that they are obvious as to which interface it describes, but should multiple labels be in the vicinity of an interface, the uppermost and left-most label takes precedence. Labels MUST NOT intersect with interface lines or system boundaries.

A title must accompany the system diagram above it. The title should be much bigger and stand out compared to the rest of the text of the diagram.

Note that the location of an interface fork is important. If the fork is inside a system boundary, that system is responsible for doing and handling the split. If the fork is outside the system boundary, that split happens before it reaches the system, and from the system's perspective, receives two separate interfaces.

Colors should only be used when categorizing systems, subsystems, and components. If they do not need to be used, please stick to black and white.

Use of rounded aesthetics is encouraged, but as long as the aesthetic is consistent across the diagram, it will be acceptable. Other aesthetic choices are up to the system diagram author(s), but maintain consistency throughout the diagram.

Note that the standards above apply to official deliverables and do not apply as requirements for brainstorming work, however, these can help serve as a guide when generating ideas.

# Tools to Create System Diagrams
There are many tools for creating system diagrams, both online and in an app form. A powerful free option is called [diagrams.net](https://www.diagrams.net/), which comes with both an online version and an app version. Other options include [Lucidchart](www.lucidchart.com), [Zen Flowchart](https://www.zenflowchart.com/), and [SmartDraw](https://www.smartdraw.com/).