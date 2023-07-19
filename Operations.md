# The Operations Manifesto
We are developing better ways to coordinate the operational efforts of Purdue Lunabotics in our mission to deliver a robotic system and supplemental documentation for NASA. Through our collective experience, we have come to value:
* Ensuring **continuous feedback and collaboration** from all stakeholders
  * Cross-subteam communication should be frequent and not require escalation through chains of command
* Measuring progress by **working prototypes/models**
  * Documentation should exit to support working prototypes and models and never solely for the sake of habit or process
* **Providing** motivated individuals the **environment and support** they need, then **trusting** them to get the job done
  * Processes and tools should support individuals; people should not need to conform to processes and tools
* **Regularly reflecting** on successes and improvements
  * Find issues early and keep information up-to-date
* **Welcoming changes** to requirements and plans
  * The current plan is never correct, it can only get less wrong

# Our Responsibilities
The duty of operations to the club can be captured with the three industry roles/functions that this subteam encompasses:

### Systems Engineering
- Assist the rest of the team in following the engineering design processes
- Keep track of TPMs and implement corrective actions for concerning discrepancies or trends
- Maintaining the engineering lifecycle for the team

### Project Management
- Ensure the team schedule doesn't slip, and implement corrective actions if it does
- Maintain the task management system (ClickUp)

### Standardization
- Maintain the Standard Parts Catalog
- Maintain the templates, guides, and standards for the team

# Roles
As a small subteam, it doesn't really make sense to have project leads, but each person will have a role to play with their respective responsibilities. Members may serve multiple roles.

### Operations Assistant
This role is the default role for members joining the Operations subteam. Operations assistants help with administrative tasks and other miscellaneous tasks that the Operations Lead or other members of leadership might need to delegate. Operations assistants may also aid other subteams but must receive the Operations or Fabrication Lead's approval before leaving to work with another subteam.

### Editor
Editors are the only people other than the Operations Lead allowed to directly edit Operations deliverables for NASA (usually the Project Management Plan and the Systems Engineering Paper). Editors must have substantial technical writing proficiency, as well as a solid understanding of the mechanics and processes of the Operations subteam. Writing proficiency will not be trained, but Operations-specific knowledge may be trained should the Operations Lead determine the writing ability of the candidate is adequate.

### Proxy Reviewer
Proxy Reviewers are the only people other than the Operations Lead allowed to sign off on checklists. Questions from other team members regarding checklists will be the collective responsibility of the Operations Lead and the Proxy Reviewers to answer. Before being granted this position, candidates must complete a training session taught by the Operations Lead on the purpose and function of each checklist and demonstrate proficiency in understanding how the checklist ties into the engineering lifecycle.

### Project Manager
Project Managers are the only people other than members of leadership allowed to modify the official team schedule. Keeping the schedule up to date and the team on schedule will be the collective responsibility of the Operations Lead, (Vice) President, and Project Managers. Before being granted this position, candidates must complete training on the task management system (ClickUp) and demonstrate proficiency in communicating cross-subteam.

### Standards Architect
Standards Architects are responsible for working closely with the Chief Engineer and Fabrication Lead to maintain the Design Standards and the Manufacturing and Assembly Standards. Standards Architects will also maintain and manage the Standard Parts Catalog. Candidates must show proficiency in CAD design, manufacturing processes, and technical analysis.

# Core Concepts of Operations
## Systems Engineering
### What is Systems Engineering?
Imagine you're part of an organization of 50,000 engineers, scientists, technicians, developers, and numerous other support functions aiming to send a light sail spacecraft to a star system 50 light-years away, propelled by a space-based laser array up to 5% the speed of light. You're an engineer on the team developing the grinding machines to polish the mirrors for the lasers. What's a good way to make sure the machine ends up helping the overall mission? How do we make sure that the components we're making and buying don't end up creating an expensive trash fire? Enter systems engineering.

Systems engineering is **a process that we can use to develop something that is too complex to design and build as a single monolithic entity**. Fundamentally, it's about meeting the objectives of a complex project in an efficient way through minimizing rework, catching errors early, and communicating effectively between all stakeholders.

### The Systems Engineering Process
The core of systems engineering really boils down to the process of turning some desires into something that can achieve those desires and the V model describes that process in detail. The left side of the V is where the design process happens, translating requirements into system architecture and decomposing the system into subsystems and basic elements. The right side of the V is where verification happens, making sure that what was created conforms to the requirements and achieves what it intends. Of course, it's pretty much guaranteed that things will not work on the first try, refinement will constantly be happening as depicted in the middle of the V. While some V models portray the process as strictly moving from left to right (excluding the refinement), realistically, there will be back and forth between stages. Moving down the left side uncovers how top-level systems are designed and how requirements will be achieved. Moving back up the left side tells us why these more basic elements were necessary, and if the justification is not sufficient, redesign at the higher level needs to happen. Moving up the right side is the process of verifying if results work as intended, but if they don't, traversing back down can help locate where problems are arising.  
![Systems Engineering V Model](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Systems%20Engineering%20V%20Model.png?raw=true)

### Index
**Architecture** - a mapping that captures the relationships between elements in a system.  
**Black Box** - a system where only the inputs and outputs are known, not its implementation.  
**Decomposition** - the process of breaking down larger systems into and defining smaller ones.  
**Element** - a basic component in a system.  
**Stakeholder** - an individual or group that affects and/or is impacted by a program.  
**System** - a collection of elements and subsystems functioning together.  
**Systems Engineering** - a process to develop something that is too complex to design and build as a single monolithic entity.  
**Trade Study** - the process of comparing two or more options by judging how they balance conflicting requirements and goals.  
**Validation** - an activity that ensures that an end product stakeholder’s true needs and expectations are met.  
**Verification** - a test of a system to prove that it meets all its specified requirements at a particular stage of its development.  
**White Box** - a system where its inputs, outputs, elements, and component relationships are known.  

### Resources
[Intro to System Diagrams](https://deseng.ryerson.ca/dokuwiki/design:system_diagram)  
[NASA Systems Engineering Handbook](https://www.nasa.gov/seh/index.html)  
[NASA Systems Engineering YouTube series for competition](https://youtube.com/playlist?list=PLStC43yAV6zRhiTcHM4x5pF1e-ODXs2Ht)  
[Systems Engineering Introduction](https://www.youtube.com/playlist?list=PLn8PRpmsu08owzDpgnQr7vo2O-FUQm_fL)  
[Ways to Gather Requirements](https://www.jamasoftware.com/requirements-management-guide/requirements-gathering-and-management-processes/11-requirements-gathering-techniques-for-agile-product-teams)  
[Writing Good Requirements](https://reqexperts.com/wp-content/uploads/2015/07/writing_good_requirements.htm)  
[V Model Introduction](https://www.youtube.com/playlist?list=PLR4WCkIP2VgPtr2BwJNRYvVd14mEy2cIy)

## Lean Manufacturing and Six Sigma (or Lean Six Sigma)
### What is Lean Manufacturing?
At its core, lean manufacturing is about **continually improving the production process by eliminating waste**. This is accomplished through streamlining the processes and procedures involved in production. The core philosophy of lean is that everything goes through a process, so the goal is to optimize those processes with respect to what is defined as value. Lean manufacturing is often shortened to "lean," a term that allows these ideas to apply in a broader context.

Lean organizations incorporate the following five principles:
1. **Defining Value** - determined from the perspective of the customer and relates to how much they are willing to pay for products or services.
2. **Mapping the Value Stream** - involves analyzing the materials and other resources required to produce, covering the entire product lifecycle.
3. **Creating Flow** - remove functional barriers which could interrupt and disharmonize production to improve lead times and reduce costs.
4. **Establishing a Pull System** - work is only commenced where there is demand.
5. **Pursuing Perfection** - accomplished through continuous improvement, called **Kaizen**.

There are eight types of waste recognized by lean:
1. Unnecessary transportation
2. Excess inventory
3. Unnecessary movement of people, equipment, or machinery
4. Waiting (either people or idle equipment)
5. Over-production of a product
6. Over processing or adding unnecessary features to a product
7. Defects that require costly correction
8. Unused talent and ingenuity

Some common methods to implement lean include automation, load leveling, continuous improvement, and pull processing. Common lean tools include control charts, Kanban boards, the 5S methodology, and value stream mapping.

### What is Six Sigma?
Six Sigma is about taking a scientific approach to reducing defects through tightening process variation, aiming for the gilded 6 sigma of product acceptance. In plain English, the philosophy of Six Sigma aims to get parts made with fewer issues by identifying variables that contribute to the issue, then controlling it. Similar to Lean, Six Sigma aims to reduce waste, but unlike Lean where the approach is through rethinking the processes taken, Six Sigma tackles the problem by refining the steps in the processes themselves.

The seven core principles of Six Sigma are:
1. **Always focus on the customer** - in order to identify "waste," we need to know what is "value."
2. **Understand how work really happens** - in order to make improvements, we need to know how the process actually occurs, not just how we think it should occur.
3. **Make your processes flow smoothly** - identify bottlenecks, then use root cause analysis to mitigate them.
4. **Reduce waste and concentrate on value** - a great way to do this is with Lean.
5. **Stop defects through removing variation** - this is all about standardizing processes, which removes variation and allows for longer optimal performance.
6. **Get buy-in from the team through collaboration** - people are part of processes, so we must work with people to get the job done.
7. **Make your efforts systematic and scientific** - the data-driven nature ensures a broader theory of understanding can be gleaned from each attempt at process improvement.

One common tool used to adhere to the data-driven nature of Six Sigma is DMAIC, which stands for:
- **Define** - map the project and understand your aims.
- **Measure** - gather the data to understand performance.
- **Analyze** - understand where the problems in your processes lie.
- **Improve** - work out how defects could be reduced.
- **Control** - plan out how you will implement your solutions.

### Lean Six Sigma in Purdue Lunabotics
As with all practices, they must be tailored to the organization that uses them. Purdue Lunabotics does similar work to modern prototyping labs but also differs pretty starkly in some areas.

Due to the extremely low volume of one (1) product for the year, most lean practices don't apply. Several ideas can be borrowed, however, including the idea of designing simple systems, continually searching for ways to improve, and ensuring buy-in from stakeholders when making changes. These are captured in [The Systems Manifesto](https://github.com/PurdueLunabotics/wiki/wiki/Systems#the-systems-manifesto).

Prototyping will inevitably produce enormous quantities of what is considered "waste," especially as a student group learning how to operate in an industrial environment. With that being said, proper system design and scheduling can help reduce waiting time for people. Using systems engineering can reduce defects from production, and proper coordination amongst the team leaders can better utilize the talent of each club member.

### Index
**Kaizen** - the pursuit of perfection via a continued process of improvements.  
**Lean Manufacturing** - a production process based on an ideology of maximizing productivity while simultaneously minimizing waste within a manufacturing operation.  
**Six Sigma** - a method of data-driven management seeking to minimize waste by improving processes.  
**Value** - something that the customer desires and is willing to pay for.  
**Waste** - anything that doesn't add value that the customer is willing to pay for.

### Resources
[Overview of Lean Manufacturing](https://www.twi-global.com/technical-knowledge/faqs/faq-what-is-lean-manufacturing)  
[Principles of Six Sigma](https://www.process.st/six-sigma-principles/)

## Agile
### What is Agile?
The concept of Agile and its counterpart, Waterfall, originated from software development philosophies in the 1990s and 2000s. The Agile methodology for developing software, at its core, focuses on **iterative work cycles**, **incremental improvements to products**, and **designs that evolve** with growing understanding and changing environments. This method of work has been adopted by other industries, with the core principles and attitudes generalized for different types of work.

### Agile Manifesto and Principles
> We are uncovering better ways of developing software by doing it and helping others to do it. Through this work we have come to value:
> 
> **Individuals and interactions** over processes and tools  
> **Working software** over comprehensive documentation  
> **Customer collaboration** over contract negotiation  
> **Responding to change** over following a plan
> 
> That is, while there is value in the items on the right, we value the items on the left more.

> We follow these principles:  
> 1. Our highest priority is to satisfy the customer through early and continuous delivery of valuable software.
> 2. Welcome changing requirements, even late in development. Agile Processes harness change for the customer's competitive advantage.
> 3. Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale.
> 4. Business people and developers must work together daily throughout the project.
> 5. Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done.
> 6. The most efficient and effective method of conveying information to and within a development team is face-to-face conversation.
> 7. Working software is the primary measure of progress.
> 8. Agile processes promote sustainable development. The sponsors, developers, and users should be able to maintain a constant pace indefinitely.
> 9. Continuous attention to technical excellence and good design enhances agility.
> 10. Simplicity--the art of maximizing the amount of work not done--is essential.
> 11. The best architectures, requirements, and designs emerge from self-organizing teams.
> 12. At regular intervals, the team reflects on how to become more effective, then tunes and adjusts its behavior accordingly.

### Scrum
To implement the Agile model, scrum is often the tool used to organize teams. In the scrum framework, people are grouped into Scrum Teams with a Scrum Master, a Product Owner, and developers. Developers could be generalized to be engineers or whatever role that the Agile model is applied. A product is broken down into smaller tasks ordered by the Product Owner and put into the product backlog. Work is done in periods called Sprints, a cycle where the Sprint is planned, worked on, reviewed for results, and reflected on in a Sprint Retrospective before going to the next iteration. The Scrum framework ensures helps meet the principles of Agile by focusing on short cycles of iteration and feedback, concentrating on working products, and continually improving through retrospectives.

### Agile vs Waterfall
Waterfall is the model that is often compared to sprint and one used by many large, traditional engineering organizations. In this model, the project is split into linear phases with reviews that act as a "gate" to the next phase. In Waterfall, all the initial planning is done early on and solidified before moving into design and testing. Testing is done after design and is a distinct phase. In the Agile model, planning, design, and testing are built into each iteration and are done continually. Agile is often credited for being much more flexible and adaptable than Waterfall, able to deliver working products earlier and faster. The Agile model is seen as something that focuses on the _product_ (features) rather than the _project_ (documentation).

### Agile in Purdue Lunabotics
Purdue Lunabotics has yet to adopt the full Scrum model as this is still experimental even for the broader non-software engineering industry. The principles and mindest of Agile don't need to have Scrum to work, however, and have been encoded in [The Systems Manifesto](https://github.com/PurdueLunabotics/wiki/wiki/Systems#the-systems-manifesto). We aim to focus on providing a flexible and adaptable system of work for the club to compete with and continually improve based on feedback and assessment.

### Index
**Agile** - an approach to work that emphasizes adaptability, self-organization, cross-functionality, and continual improvement.  
**Product Owner** - the person on the Scrum Team accountable for maximizing the value of the product resulting from the work done by the Scrum Team.  
**Scrum** - a light framework that helps people, teams, and organizations generate value through adaptive solutions for complex problems.  
**Scrum Master** - the person on the Scrum Team accountable for teaching the principles of Scrum and ensuring proper implementation of Scrum for the team.  
**Scrum Team** - the smallest unit of organization in the Scrum framework, consisting of 3 to 9 people.  
**Sprint** - a single work period that is iterated through in the Scrum framework.  
**Waterfall** - an approach to work that breaks down project lifecycles into linear and distance phases.

### Resources
[Agile Manifesto](https://agilemanifesto.org/)  
[Agile Principles](https://agilemanifesto.org/principles.html)  
[Introduction to Scrum](https://www.scrum.org/resources/what-is-scrum)  
[Overview of Agile](https://en.wikipedia.org/wiki/Agile_software_development)