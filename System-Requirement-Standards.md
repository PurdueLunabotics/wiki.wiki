# Introduction
The purpose of this page is to provide a common standard for creating and interpreting system requirements. As a foundational piece of the systems engineering puzzle, it is paramount that requirements retain their quality and function through collective understanding. This page will discuss the purpose of using system requirements, then detail the types of requirements and their functions, followed by the structure of a requirement and some guides for creating proper requirements. This page will conclude with instructions for creating these requirements in Google Docs, how they will be approved, and how parts will be verified using the requirements.

# Purpose and Goals
Why go through all this fuss for system requirements? Well, aside from NASA's mandate to use them, system requirements are a tool of system engineering that keep complex projects cohesive and help achieve goals more efficiently. By forcing the conversation about what a system is supposed to do, we ensure that the end product we deliver is truly what the customer wants. The top portion of the [Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true) is the high-level design and check for the result we are delivering. It's quite easy to get carried away with the details of subcomponents, so by properly defining what the design is aiming to achieve, we prevent unnecessary work and keep the design aligned with intent.

# Types of Requirements
Here at Purdue Lunabotics, there are four types of system requirements: 1) **functional**, 2) **performance**, 3) **safety**, and 4) **implementation**. As illustrated by the [Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true), the functional and performance requirements are defined first at a given level of a system. This is because while safety is critical, the purpose of the system must be satisfied to justify its existence in the first place.

Functional system requirements **describe what a system needs to be able to do under normal operating conditions**. These requirements often verify whether an ascribed function of a system is achievable. Testing is usually rather involved and complicated, which while it verifies useful functions of a system, provides poor insight for diagnosing failures. When possible, either break them down into performance and safety requirements or at the minimum, have supplemental performance and safety requirements. These requirements are more useful for higher-level systems. Ex. "The Drivetrain System shall be capable of traversing around an obstacle 50 cm in diameter starting from where the front of the Robot is 25 cm away."

Performance system requirements **describe metrics that a system needs to meet to be desirable**. These requirements _must_ have an associated numerical metric that can be measured in a standardized test. Subcategories include the major system interfaces of **mechanical** requirements for **physical characteristics**, **electrical** requirements for **electrical and magnetic characteristics**, and **data** requirements for **informational characteristics**. Ex. "The Frame System mass shall not exceed 15 kg."

Safety system requirements **capture functions and characteristics that must be met to guarantee reliability and mitigate failure risks**. These requirements are further divided into **failure** and **reliability** requirements. Failure requirements are similar to functional requirements, but **describe what a system needs to be able to do under failure conditions**. These requirements typically don't contribute to the actual performance of the system but enhance its security and provide insurance against catastrophic failures. Ex. "The safety switch will be depressed in the event the robot poses a serious risk to lives or property. The Robot shall stop all movement within 0.25 seconds of depressing the safety switch." Reliability requirements focus on **the aggregate behavior of a system through repeated usage**. These requirements are similar to performance requirements as they both use metrics, but the metrics for reliability requirements typically involve percentages, ratios, or rates. Ex. "The cable chain shall transmit at above 95% nominal signal strength through 50 actuation cycles of the excavation arm." Reliability requirements also typically specify some condition that needs to be met after a certain amount of time, cycles, or uses, and can require visual inspections. Ex. "The Power and Hardware Box shall contain negligible amounts of dust after 5 minutes of nominal driving."

Typically, we want to avoid any implementation specifications in system requirements as that should be the designers' job and should be restricted through the above three types of requirements. There are instances where a customer may request certain components to be used or restrict the usage of certain components, so implementation system requirements **restrict the usage of components or processes in a system**. These restrictions could range from the type of component or cost of the component to the exact component needed or forbidden.

**System groups** indicate requirements that are under a specific system or subsystem.  
**Requirement groups** organize requirements based on some category other than the system they belong in.

It's important to note that requirements CAN NOT fall under multiple types. Should a requirement feel ambiguous, the requirement needs to be clarified and possibly split or removed.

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
Design goals follow the same rules that requirements do, however, they are not verifiable. Rather than a "verification" section, that section will be termed the "measurement" section which is functionally the same but indicates validation of systems will not require this assessment. Design goals act as separate entities, just like requirements. Ex. "The subsystem should minimize peak current draw." Use "should" rather than "shall" language when specifying design goals.

# Creating and Approving Requirements
System requirements are created from a template that will be prepared by the Systems team. This template should have a worksheet to work through and generate requirements, a section to write the requirements, and an example of proper system requirements.

System requirements are a Control Item, meaning they must follow the configuration management process outlined in the System Engineering Management Plan. This means the new revision will be checked in with the Systems team for acceptance, and any further revisions will require alerting the Systems team before approval. The Systems team will maintain the released copies that other subteams should reference until a new revision is released.

# Validating Systems
Validation is done by verifying each requirement with the modeled/built system. This will be facilitated through checksheets and a full system verification at the subteam and robot level.
