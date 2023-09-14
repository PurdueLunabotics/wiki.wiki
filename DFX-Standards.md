# THIS STANDARD IS UNDER REVIEW PENDING ONGOING RESEARCH AND CONSULTING

# Introduction
The purpose of this page is to provide a standardized checklist when creating and designing parts. Being an engineering competition club, the ultimate focus for the majority of the club is on the product which will compete in competitions. Still, to facilitate smooth development and construction, best practices should be followed. This page will discuss the purpose of the DFX checklist before diving into the details for passing each check and who is responsible for doing the check.

# Purpose and Goals
DFX stands for Design For X, where X is a factor that is important to consider in the design process. It's quite common to consider how a part will be used when operating in the field, but it can be easy to forget all the work that needs to be done to get that part into use in the first place. Creating a checklist ensures a level of standardization that reminds designers to make the lives of other people (or themselves, in a small organization like this club) easier in the future, avoiding costly and time-consuming redesign or rework. It is nearly always optimal to have the full lifecycle of a product considered at design rather than worked around later on.

# Design for System Requirements (DFSR)
DFSR is a check to make sure that the design creates a part or system that will pass the System Requirements written for that part or system it belongs to. The purpose of system requirements is to ensure that the customer gets what they asked for and the design doesn't add unnecessary features or miss critical features. This check will be verified by the **Systems lead**.

# Design for Revision (DFR)
DFR is a check to make sure that the design work was done in a way that can be modified and improved upon later on if necessary. This mostly manifests itself in the [Design Standards](https://github.com/PurdueLunabotics/wiki/wiki/Design-Standards) to follow for CAD, ensuring that the next designer can understand the thought process and make changes without needing to reinvent the wheel. This also includes metadata such as the part naming convention. This check will be verified by the **Systems lead**.

# Design for Function (DFF)
DFF is a check to make sure that the part or system is designed in a way that makes a substantial and optimal contribution to the overall goals of the final product. This is a somewhat subjective review of the overall design from people with technical expertise and experience in the relevant fields verifying the theoretical performance of the design. The design goals and their associated technical performance metrics may be used as a factor to perform this check. This check will be verified by the **Chief Engineer**.

# Design for Integration (DFI)
DFI is a check to make sure that integration with the broader system is considered within the design process. Parts and subsystems may function as intended, but if the broader system doesn't achieve its goals, then the part ultimately fails its responsibility. By looking at where the part or system interfaces with other elements and how it contributes to the system requirements of the broader system, integration can be performed smoother. This check will be verified by the **Systems lead**.

# Design for Procurement (DFP)
DFP is a check that intends to make optimizations for the acquisition of the materials, capital, and labor necessary to create the design. Areas of concern here are the usage of standard parts, material type, and sourcing of said material. Ultimately, designs cannot be made if the product cannot be created in a timely and cost-effective manner. This check will be verified by the **Systems lead**.

# Design for Manufacturing (DFM)
DFM is a check that ensures the creation of the part or system is feasible and optimized for the intended manufacturing method. Each fabrication method has its benefits, drawbacks, and quirks. Designing with these factors in mind helps speed up the actual fabrication process and reduces rework or rejection potential. Reference to the [Manufacturing Standards](https://github.com/PurdueLunabotics/wiki/wiki/Manufacturing-and-Assembly-Standards) will aid in meeting this check. This check will be verified by the **Fab-Ops lead**.

# Design for Testing (DFT)
DFT is a check that ensures verification of system requirements is plausible. A design may adhere to a system requirement, but if it cannot be verified, there is no way of ensuring the end result matches expectations. Referring to the [Testing Standards](https://github.com/PurdueLunabotics/wiki/wiki/Testing-Standards) and the verification methods of the system requirements will be necessary to pass this check. This check will be verified by the **Fab-Ops lead**.

# Design for Assembly (DFA)
DFA is a check that reminds the designer that everything needs to come together somehow. Unless the manufacturing method is capable of creating the component or system in place, the part or system needs to go through interim stages before fitting into its final form. Considering the steps needed to assemble the overall system will help reduce rework in the future and ensure a smooth physical integration of parts and subsystems. This check will be verified by the **Fab-Ops lead**.