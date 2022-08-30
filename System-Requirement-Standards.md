# Introduction
The purpose of this page is to provide a common standard for creating and interpreting system requirements. As a foundational piece of the systems engineering puzzle, it is paramount that requirements retain their quality and function through collective understanding. This page will discuss the purpose of using system requirements, then detail the types of requirements and their functions, followed by the structure of a requirement and some guides for creating proper requirements. This page will conclude with instructions for creating these requirements in ClickUp, how they will be approved, and how parts will be verified using the requirements.

# Purpose and Goals
Why go through all this fuss for system requirements? Well, aside from NASA's mandate to use them, system requirements are a tool of system engineering that keep complex projects cohesive and help achieve goals more efficiently. By forcing the conversation about what a system is supposed to do, we ensure that the end product we deliver is truly what the customer wants. The top portion of the [Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true) is the high-level design and check for the result we are delivering. It's quite easy to get carried away with the details of subcomponents, so by properly defining what the design is aiming to achieve, we prevent unnecessary work and keep the design aligned with intent.

# Types of Requirements
Here at Purdue Lunabotics, there are four types of system requirements: 1) **functional**, 2) **performance**, 3) **safety**, and 4) **implementation**. As illustrated by the [Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true), the functional and performance requirements are defined first at a given level of a system. This is because while safety is critical, the purpose of the system must be satisfied to justify its existence in the first place.

Functional system requirements **describe what a system needs to be able to do under normal operating conditions**. These requirements often verify whether an ascribed function of a system is achievable. Testing is usually rather involved and complicated, which while it verifies useful functions of a system, provides poor insight for diagnosing failures. When possible, either break them down into performance and safety requirements or at the minimum, have supplemental performance and safety requirements. These requirements are more useful for higher-level systems. Ex. "The Drivetrain System shall be capable of traversing around an obstacle 50 cm in diameter starting from where the front of the Robot is 25 cm away."

Performance system requirements **describe metrics that a system needs to meet to be desirable**. These requirements _must_ have an associated numerical metric that can be measured in a standardized test. Subcategories include the major system interfaces of **mechanical** requirements for **physical characteristics**, **electrical** requirements for **electrical and magnetic characteristics**, and **data** requirements for **informational characteristics**. Ex. "The Frame System mass shall not exceed 15 kg."

Safety system requirements **capture functions and characteristics that must be met to guarantee reliability and mitigate failure risks**. These requirements are further divided into **failure** and **reliability** requirements. Failure requirements are similar to functional requirements, but **describe what a system needs to be able to do under failure conditions**. These requirements typically don't contribute to the actual performance of the system but enhance its security and provide insurance against catastrophic failures. Ex. "The safety switch will be depressed in the event the robot poses a serious risk to lives or property. The Robot shall stop all movement within 0.25 seconds of depressing the safety switch." Reliability requirements focus on **the aggregate behavior of a system through repeated usage**. These requirements are similar to performance requirements as they both use metrics, but the metrics for reliability requirements typically involve percentages, ratios, or rates. Ex. "The cable chain shall transmit at above 95% nominal signal strength through 50 actuation cycles of the excavation arm." Reliability requirements also typically specify some condition that needs to be met after a certain amount of time, cycles, or uses, and can require visual inspections. Ex. "The Power and Hardware Box shall contain negligible amounts of dust after 5 minutes of nominal driving."

Typically, we want to avoid any implementation specifications in system requirements as that should be the designers' job and should be restricted through the above three types of requirements. There are instances where a customer may request certain components to be used or restrict the usage of certain components, so implementation system requirements **restrict the usage of components in a system**. These restrictions could range from type of component or cost of the component to the exact component needed or forbidden.

It's important to note that requirements CANNOT fall under multiple types. Should a requirement feel ambiguous, the requirement needs to be clarified and possibly split or removed.

# The Anatomy of System Requirements
## Structure
There are four parts to a system requirement:
1. **ID** - A number unique to each requirement for the purpose of documentation and conversion to a classic list. This will be assigned by the Systems Lead based on the order of initial approval.
2. **Description** - outlines the need that is captured by the requirement. Descriptions must be simple (should not be divisible into multiple requirements), concise (no unnecessary words), and clear (unambiguous what it asks for).
3. **Justification** - provides the reason why this requirement exists. Justifications must either point to a parent requirement it was derived from or a customer desire and also explain the rationale behind the allocation of metrics or assignment of features to this system.
4. **Verification** - describes the criteria for acceptance, delineating the method of examination, analysis, test, or demonstration that will be required to satisfy this requirement. Verifications must produce objective results that can falsify the description while not specifying the procedures for testing.
    - A quick note on verification for functional requirements. To be "objective," the verification just needs to produce a "yes" or "no" with regards to whether the description was met.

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

# Tips for Gathering Requirements
### Keep in mind the purpose of the system.
Ultimately, requirements are there to make sure that the purpose of the system can be achieved with as little rework and redesign as possible. If the purpose is questionable, that system may not even be needed, so no requirements need to be gathered.

### Analyze the interfaces.
Interfaces show how the system will interact with other components and the environment. This can show where the system needs to be hardened against certain noises or interference, as well as where the system can minimize its impact on other systems. This is also a great way to see what other systems expect from the system of interest and how those interactions will be controlled.

### Run through use cases and scenarios.
Playing out how the system will actually be used can be a great way to visualize and add context to what needs to happen. Isolated interfaces may be too abstract, so walking through the ways the system can use or break can uncover other useful requirements.

### You will never get everything, just do your best now and adjust as needed.
In the end, it's important to remember that the requirements are there to _minimize_ rework and redesign, not _eliminate_. Requirements, typically written at the beginning of the design process, might not be complete. If someone is determined enough, they will find a way to get around all the requirements written. Treat requirements as a scaffold to help designers create something useful, not a mold that strictly defines the final result.

# Tips for Good Requirements

### State _what_ is needed, not _how_ it will be accomplished.
This is the basic implementation trap where the design gets written into the requirement. Think of the system of interest as a black box and ask what that black box needs to be able to accomplish. The inner workings are up to the designer. The exception here is that implementation system requirements will necessarily specify how in certain respects.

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
System requirements formally reside in the "System Requirements" folder for the designated design season. Requirements are created as subtasks under the system group that it specifies, or the requirement group that it falls under. **System groups** group requirements under a specific system or subsystem while **requirement groups** organize requirements based on some category. To ensure the creation of requirements that conform to the most current standards, follow the process below:

### If the system group doesn't exist
1. Create a new task (not subtask) with the system group's name in the name.
2. Open the task, then add a checklist with the template **System Group Checklist** using "Quick Use."

### If the requirement group doesn't exist
1. Create a new subtask (not task) with the requirement group's category in the name.

### If requirement/system group exists
1. Create a new subtask (not task) with the requirement's description in the name.
2. Open the ellipse menu for the task.
3. Select **Template Center**.
4. Click **Browse Templates**.
5. Select "Quick Use" for the template **System Requirement**.
6. Open the task, then add a checklist with the template **Requirement Checklist** using "Quick Use."

Dependencies help track how requirements relate to one another. If a requirement is derived from a parent requirement, the child "blocks" the parent and the parent is "waiting" on the child. Set this by adding the respective requirements in the "dependencies" column.

Requirements ultimately apply to an assembly or a part so the assembly or part can be approved. The "linked tasks" column links the requirement to where it will be used to verify a component. This is not required for the approval of the requirement as it will be established after the approval.

People can be assigned to requirements to work on them, but this does not affect the approval and function of the requirement other than who will be contacted when communicating information.

To label the requirement type, task tags can be assigned with the respective requirement type. Only one tag is allowed per requirement, and none are allowed on system groups or requirement groups.

**DO NOT** check the checklist unless you are the Systems Lead. This is official documentation indicating approval by the Systems Lead. A separate checklist can be copied and used by the requirement author(s) if desired, but make sure the checklist title clearly indicates it as an unofficial checklist.

**DO NOT** add a requirement ID to the requirement, that is done by the System Lead upon initial approval.

The ID of the requirement group can be added and chosen at will, but once chosen please don't change it.

# Approvals
## Requirements
In order for a requirement to pass approval, it must complete the Requirement Checklist. This checklist ensures that the description, justification, and verification sections of the requirement follow the standard above. It also verifies that proper relations with other requirements have been assigned and the proper tags were applied, as described in [the section above](https://github.com/PurdueLunabotics/wiki/wiki/System-Requirement-Standards#creating-requirements-in-clickup). The requirement must also follow grammar conventions and use proper terminology.

Once a requirement is approved for the first time, a requirement ID will be assigned and prepended to the description.

## System Groups
In order for a system group to pass approval, it must complete the System Group Checklist. This checklist ensures that all requirements are approved and that the requirements for the system adequately cover all the different types of requirements. The determination that the requirements are complete will be subjective.

# Verifying Systems
Once a system requirement is in place, it will be used to verify that a component or system was manufactured and assembled within expectations. Verification requires evidence that the verification method was used. Once test data has been gathered, aggregate them in a Google doc or somewhere else that can be linked in the comments section on ClickUp. This will be how evidence will be gathered and will be required for a system to pass a requirement.

# Maintaining Templates
This section is for Systems members but is a good reference for all Purdue Lunabotics members.

## Requirement Checklist
This is the checklist that the System Lead will use to approve a system requirement. If an update needs to be made, save updates to the template "Requirement Checklist." The revision should be incremented every time a change is made. When making a revision, provide instructions to the rest of the team about how to handle their current checklist (ex. restart, use version x as is, remap requirements, etc.).

## System Group Checklist
This is the checklist that the System Lead will use to approve a system group. If an update needs to be made, save updates to the template "System Group Checklist." The revision should be incremented every time a change is made. When making a revision, provide instructions to the rest of the team about how to handle their current checklist (ex. restart, use version x as is, remap requirements, etc.).

## System Requirement
This is a template for creating a proper system requirement as a task object in ClickUp. When saving a new template, make sure to update the existing template called System Requirement and only save the description.

# Converting System Requirements to a Classic List
For documentation purposes and for submitting deliverables to NASA, a classic hierarchical list representation of the requirements will need to be constructed occasionally. All requirements from the same system group will collect under the same heading/page/document. Requirements will then be listed in numerical order of their ID. Requirement groups will also be included at their appropriate position and hierarchy level.