# Introduction
The purpose of this page is to provide a common standard for creating and interpreting system requirements. As a foundational piece of the systems engineering puzzle, it is paramount that requirements retain their quality and function through collective understanding. This page will detail the types of requirements and their functions, followed by the structure of a requirement and some guides for creating proper requirements. This page will conclude with instructions for creating these requirements in ClickUp and how they will be approved.

# Types of Requirements
Here at Purdue Lunabotics, there are three types of system requirements: 1) **functional**, 2) **performance**, and 3) **safety**. As illustrated by the [Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true), the functional and performance requirements are defined first at a given level of a system. This is because while safety is critical, the purpose of the system must be satisfied to justify its existence in the first place.

Functional system requirements **describe what a system needs to be able to do under normal operating conditions**. These requirements often verify whether an ascribed function of a system is achievable. Testing is usually rather involved and complicated, which while it verifies useful functions of a system, provides poor insight for diagnosing failures. When possible, either break them down into performance and safety requirements or at the minimum, have supplemental performance and safety requirements. These requirements are more useful for higher-level systems. Ex. "The Drivetrain System shall be capable of traversing around an obstacle 50 cm in diameter starting from where the front of the Robot is 25 cm away."

Performance system requirements **describe metrics that a system needs to meet to be desirable**. These requirements _must_ have an associated numerical metric that can be measured in a standardized test. Subcategories include the major system interfaces of **mechanical** requirements for **physical characteristics**, **electrical** requirements for **electrical and magnetic characteristics**, and **data** requirements for **informational characteristics**. Ex. "The Frame System mass shall not exceed 15 kg."

Safety system requirements **capture functions and characteristics that must be met to guarantee reliability and mitigate failure risks**. These requirements are further divided into **failure** and **reliability** requirements. Failure requirements are similar to functional requirements, but **describe what a system needs to be able to do under failure conditions**. These requirements typically don't contribute to the actual performance of the system but enhance its security and provide insurance against catastrophic failures. Ex. "The Robot shall stop all movement within 0.25 seconds of depressing the safety switch." Reliability requirements focus on **the aggregate behavior of a system through repeated usage**. These requirements are similar to performance requirements as they both use metrics, but the metrics for reliability requirements typically involve percentages, ratios, or rates. Ex. "The cable chain shall transmit at above 95% nominal signal strength through 50 actuation cycles of the excavation arm."

It's important to note that requirements CANNOT fall under multiple types. Should a requirement feel ambiguous, the requirement needs to be clarified and possibly split or removed.

# The Anatomy of System Requirements
## Structure
There are three parts to a system requirement:
1. **Description** - outlines the need that is captured by the requirement. Descriptions must be simple, concise, and clear.
2. **Justification** - provides the reason why this requirement exists. Justifications must either point to a parent requirement it was derived from or a customer desire.
3. **Verification** - describes the criteria for acceptance, delineating the method of examination, analysis, test, or demonstration that will be required to satisfy this requirement. Verifications must produce objective results that can falsify the description while not specifying the implementation for testing.

## Terminology
When specifying a requirement, there are terms to avoid and terms to use in a specific manner. The following terms determine the nature of the statement made:

**Shall** - Denotes a requirement  
**Should** - Denotes a design goal  
**Will** - Denotes a statement of fact

Other terms below should be avoided as they are ambiguous:
- Support (Systems do not "support" activities, they provided specific functions)
- But not limited to (No clear limit is set)
- Etc. (Do not let the reader assume)
- And/or (either "and" or "or," both is confusing)

When specifying the system of interest, use either "the system," "the subsystem," or the proper name of the system.

Proper grammar rules apply when writing requirements. With regard to units, abbreviate when possible but write them out fully if they are uncommon or might be ambiguous within the context of the requirement.
# Tips for Good Requirements

### State _what_ is needed, not _how_ it will be accomplished.
This is the basic implementation trap where the design gets written into the requirement. Think of the system of interest as a black box and ask what that black box needs to be able to accomplish. The inner workings are up to the designer.

### Avoid stating operations as requirements.
Operations describe how a system will be operated and do not describe clearly what is required and are difficult to verify. Require the functions that need to work for the operation to be successful, not the operation itself. Should context be necessary, use "will" to denote intended usage.

### Avoid ambiguous terms.
When the requirement is unclear due to terminology, it becomes unverifiable. Common ambiguous terms are:
- Maximize
- Minimize
- Rapid
- User-friendly
- Easy
- Sufficient
- Adequate
- Quick

### Avoid over-specifying.
Unnecessary requirements create unnecessary costs and artificially constrain designs. When justifying the requirement, ask what larger goal it serves and if that goal can be achieved without this requirement being met.

# A Note About Design Goals
Design goals do not need to follow the same stringent set of rules that requirements do as their purpose is to aid designers with optimization in their design. They are not verifiable and do not go through the approval process. Design goals should be bundled with associated requirements when possible. Ex. "The subsystem shall not exceed 30 A of peak current draw. The subsystem should minimize peak current draw."

# Creating Requirements in ClickUp
System requirements formally reside in the "System Requirements" folder for the designated design season. Requirements are created as subtasks under the system group that it specifies, or the requirement group that it falls under. **System groups** group requirements under a specific system or subsystem while **requirement groups** organize requirements based on some category. To ensure the creation of requirements that conform to the most recent standards, use the System Requirement template by following the process below:

1. Create a new subtask with the requirement description in the name.
2. Open the ellipse menu for the task.
3. Select **Template Center**.
4. Click **Browse Templates**.
5. Select "Quick Use" for the template **System Requirement**.

Dependencies help track how requirements relate to one another. If a requirement is derived from a parent requirement, the child "blocks" the parent and the parent is "waiting" on the child. Set this by adding the respective requirements in the "dependencies" column.

Requirements ultimately apply to an assembly or a part so the assembly or part can be approved. The "linked tasks" column links the requirement to where it will be used to verify a component. This is not required for the approval of the requirement as it will be established after the approval.

People can be assigned to requirements to work on them, but this does not affect the approval and function of the requirement other than who will be contacted when communicating information.

To label the requirement type, task tags can be assigned with the respective requirement type. Only one tag is allowed per requirement, and none are allowed on system groups or requirement groups.

# Approving Requirements
In order for a requirement to pass approval, it must complete the Requirements Checklist. This checklist ensures that the description, justification, and verification sections of the requirement follow the standard above. It also verifies that proper relations with other requirements have been assigned and the proper tags were applied, as described in [the section above](https://github.com/PurdueLunabotics/wiki/wiki/System-Requirement-Standards#creating-requirements-in-clickup).