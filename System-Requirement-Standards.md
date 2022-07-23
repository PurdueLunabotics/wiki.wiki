# Introduction
The purpose of this page is to provide a common standard for creating and interpreting system requirements. As a foundational piece of the systems engineering puzzle, it is paramount that requirements retain their quality and function through collective understanding. This page will detail the types of requirements and their functions, followed by the structure of a proper requirement and some guides for creating proper requirements. This page will conclude with instructions for creating these requirements in ClickUp.

# Types of Requirements
Here at Purdue Lunabotics, there are three types of system requirements: 1) **functional**, 2) **performance**, and 3) **safety**. As illustrated by the [Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true), the functional and performance requirements are defined first at a given level of a system. This is because while safety is paramount, the purpose of the system must be satisfied to justify its existence in the first place.

Functional system requirements **describe what a system needs to be able to do under normal operating conditions**. These requirements often verify whether an ascribed function of a system is achievable. Testing is usually rather involved and complicated, which while it validates useful functions of a system, provides poor insight for diagnosing failures. When possible, either break them down into performance and safety requirements or at the minimum, have supplemental performance and safety requirements. These requirements are more useful for higher-level systems. Ex. "The Drivetrain System shall be capable of traversing around an obstacle 50 cm in diameter starting from 25 cm away."

Performance system requirements **describe metrics that a system needs to meet to be desirable**. These requirements _must_ have an associated numerical metric that can be measured in a standardized test. Subcategories include the major system interfaces of **mechanical** requirements for **physical characteristics**, **electrical** requirements for **electrical and magnetic characteristics**, and **data** requirements for **informational characteristics**. Ex. "The Frame System mass shall not exceed 15 kg."

Safety system requirements **capture functions and characteristics that must be met to guarantee reliability and mitigate failure risks**. These requirements are further divided into **failure** and **reliability** requirements. Failure requirements are similar to functional requirements, but **describe what a system needs to be able to do under failure conditions**. These requirements typically don't contribute to the actual performance of the system but enhance its security and provide insurance against catastrophic failures. Ex. "The Robot shall be capable of stopping all movement within 0.25 seconds of depressing the safety switch." Reliability requirements focus on **the aggregate behavior of a system through repeated usage**. These requirements are similar to performance requirements as they both use metrics, but the metrics for reliability requirements typically involve percentages, ratios, or rates. Ex. "The cable chain shall transmit at above 95% nominal signal strength through 50 actuation cycles of the excavation arm."

It's important to note that requirements CANNOT fall under multiple types. Should a requirement feel ambiguous, the requirement needs to be clarified and possibly split or removed.

# The Anatomy of Systems Requirements
## Structure
## Terminology


# Tips for Good Requirements

# Creating Requirements in ClickUp

