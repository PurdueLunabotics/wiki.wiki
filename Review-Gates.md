# Purpose
Review gates serve as important milestones for the team to aim for to ensure on-time deliverable submission and completeness of work. They can also serve as separators between different phases of the engineering lifecycle. By specifying concrete deadlines and intermediate deliverables expected by the deadlines, team members can spend efforts on the tasks on hand while leadership can track progress and implement changes should that be necessary.

# Engineeging Lifecycle
The engineering lifecycle identifies the distinct phases that the team will go through during the competition year. These phases are important to understand the environment that the team is operating under and provide context for the review gates that need to happen.
![Engineering Lifecycle Diagram](https://github.com/PurdueLunabotics/wiki/blob/master/wiki-images/Engineering%20Lifecycle.jpg)

# Our Reviews
Each review will have the following attributes defined:

**Purpose** - why this review is necessary  
**Review Package** - documents prepared for the review and the information about the review, with review slides highlighting documents from the review package  
**Entrance Criteria** - everything that is needed _before_ this review can take place  
**Success Criteria** - everything that needs to happen to pass this review, along with any actions that need to happen after the review for the associated deliverables  
**Responsible Party** - the owners responsible for ensuring the entrance criteria are completed  
**Participants** - who will be invited to participate in the review  
**Schedule** - when this review will take place  
**Tools** - what resources are expected to be used before and during the review  
**Sample Agenda Outline** - an example of a rough outline for what the agenda could look like on the day of the review

### Notes About Semantics
- Materials for the review package do not contain verbs, adverbs, or adjectives that are past particle forms of verbs
- Criteria include a past participle form of a verb prefixed to a deliverable, but no verbs or adverbs
- Unordered lists and tables are sorted in alphabetical order
- "Accepted" means feedback was given to the design authorities during the review and all relevant members accepted the deliverable after feedback, but feedback has not yet been implemented
- "Baselined" refers to a completed initial draft
- "Released" refers to a final and unmodifiable draft

## Program Kickoff

### Purpose
Review the scope, cost, and schedule for the upcoming year's club activities.

### Review Package
*Configuration Item
|Material|Responsible Party|
|:---|:---|
|Competition rulebook|NASA|
|Funding estimate|Business Lead|
|Program Kickoff meta-information*|Operations Lead, President|
|SEMP*|Operations Lead|
|Team schedule|President|

### Entrance Criteria
|Criterion|Responsible Party|
|:---|:---|
|Initial team schedule|President|
|Released competition rulebook|NASA|
|Updated funding estimate|Business Lead|
|Updated SEMP release|Operations Lead|

### Success Criteria
|Criterion|Post Review Actions|
|:---|:---|
|Funding estimate accepted|Implement feedback|
|Customer requirements baselined|Release to the team|
|SEMP accepted|Implement feedback, approve, and release|
|Request for clarification to NASA baselined|Query the team for additional requests before sending to NASA|
|Team schedule baselined|Release to the team|

### Participants
- Leadership

### Schedule
Within two (2) weeks after the first release of the Rulebook, if released before the start of school. Otherwise, within a (1) week after the first release of the Rulebook.

### Sample Agenda Outline
1. Operations Lead will review how stakeholder requirements are structured and what to look for
2. Leadership team will review relevant sections and create stakeholder requirements for NASA
3. Leadership team will draft questions about ambiguous or concerning requirements for NASA; Operations Lead will polish up customer requirements
4. Leadership team will sign off the initial version of customer requirements
5. Operations Lead will review the CMP and receive feedback
6. President will review the initial team schedule
7. Leadership team will agree upon a schedule to commit to
8. Business Lead will review the initial budget estimate
9. Leadership team will agree upon an initial budget to commit to

## System Requirements Review (SRR)

### Purpose
Ensure system requirements are valid, adequate, and satisfy stakeholder requirements.

### Review Package
*Configuration Item
|Material|Responsible Party|
|:---|:---|
|Budget estimate|Business|
|SRR meta-information|Operations|
|Stakeholder requirements*|Operations|
|Team schedule|President|
|Top-level system requirements*|Operations|
|Top-level TPMs|Operations|

### Entrance Criteria
|Criterion|Responsible Party|
|:---|:---|
|Baselined stakeholder requirements|Operations|
|Baselined top-level system requirements|Operations|
|Baselined top-level TPMs|Operations|
|Passed Program Kickoff|Leadership team|
|Updated budget estimate|Business|
|Updated team schedule|President|

### Success Criteria
|Criterion|Post Review Actions|
|:---|:---|
|Stakeholder requirements accepted|Implement feedback and release|
|Top-level system requirements accepted and verified against stakeholder requirements|Implement feedback and release|
|Top-level TPMs accepted and verified against system requirements|Implement feedback and release|

### Participants
- Club supervisor
- Leadership
- Club members

### Schedule
Within two to three (2-3) weeks after the official start of club activities.

### Agenda Outline
1. Operations will review the stakeholder requirements and receive feedback
2. Operations will review the top-level system requirements and TPMs, and receive feedback
3. Business will review the updated budget estimate
4. President will review the updated schedule and deliver final remarks

## System Design Review (SDR)

### Purpose
Ensure that lower-level system requirements align with top-level system requirements and that technical concepts are plausible, compelling, and achievable.

### Review Package
*Configuration Item
|Material|Responsible Party|
|:---|:---|
|Budget estimate|Business|
|DFMEAs*|Engineering subteams|
|Integration Plan*|Operations|
|Low-level system requirements*|Engineering subteams|
|SDR meta-information|Operations|
|System architectures|Engineering subteams|
|Team schedule|President|
|TPM allocation|Chief Engineer, engineering subteam leads|

### Entrance Criteria
|Criterion|Responsible Party|
|:---|:---|
|Baselined Integration Plan|Operations|
|Baselined low-level system requirements|Engineering subteams|
|Baselined system architecture|Engineering subteams|
|Baselined TPM allocation|Chief Engineer, engineering subteam leads|
|Baselined DFMEA|Engineering subteams|
|Passed SRR|Team|
|Submitted reuse approach|Engineering subteams|
|Updated budget estimate|Business|
|Updated team schedule|President|

### Success Criteria
|Criterion|Post Review Actions|
|:---|:---|
|DFMEAs accepted and verified for recommended actions|Implement feedback and release|
|Integration Plan accepted|Implement feedback. approve, and release|
|Low-level system requirements accepted and verified against top-level system requirements|Implement feedback, approve, and release|
|System architecture accepted and verified against system requirements|Implement feedback and release|
|TPM allocation accepted and verified against system requirements|Implement feedback and release|

### Participants
- Club supervisor
- Leadership
- Club members
- Possibly members of industry/academia

### Schedule
Within three to four (3-4) weeks after SRR.

### Agenda Outline
1. Engineering subteams will present their system requirements, system architecture, TPM allocations, and DFMEA, and receive feedback
2. Operations will present the Integration Plan and receive feedback
3. Business will review the updated budget estimate
4. President will review the updated schedule and deliver final remarks

## Preliminary Design Review (PDR)

### Purpose
Ensure initial design efforts align with system requirements while not posing integration issues and maintain acceptable levels of cost/schedule risk.

### Review Package
*Configuration Item
|Material|Responsible Party|
|:---|:---|
|Budget estimate|Business|
|Changes to previously accepted documents|Engineering subteams|
|ConOps|Chief Engineer|
|DFMEAs*|Engineering subteams|
|PDR meta-information|Operations|
|Preliminary BOM|Chief Engineer|
|Preliminary design specifications|Engineering subteams|
|Proceduralized procurement process|Business|
|Proceduralized standard parts request|Operations|
|Team schedule|President|
|TPM status|Chief Engineer|
|Trade studies|Engineering subteams|

### Entrance Criteria
|Criterion|Responsible Party|
|:---|:---|
|Baselined BOM|Chief Engineer|
|Baselined ConOps|Chief Engineer|
|Baselined design specifications|Engineering subteams|
|Passed SDR|Team|
|Released trade studies|Engineering subteams|
|Updated budget estimate|Business|
|Updated DFMEA|Engineering subteams|
|Updated procurement process|Business|
|Updated standard parts request|Operations|
|Updated system architecture|Engineering subteams|
|Updated team schedule|President|
|Updated TPM allocation and status|Chief Engineer, engineering subteam leads|

### Success Criteria
|Criterion|Post Review Actions|
|:---|:---|
|ConOps accepted and verified against system requirements|Implement feedback and release|
|Design specifications accepted and verified against system requirements|Implement feedback|
|DFMEAs accepted and verified for recommended actions|Implement feedback and release|
|Procurement process accepted|Implement feedback and release|
|Standard parts request accepted|Implement feedback and release|
|System architecture accepted and verified against system requirements|Implement feedback and release|
|TPM allocation accepted and verified against system requirements|Implement feedback and release|

### Participants
- Club supervisor
- Leadership
- Club members
- Possibly members of industry/academia

### Schedule
Within one to two (1-2) weeks before Thanksgiving break.

### Agenda Outline
1. Chief Engineer will present ConOps and review TPM status, and receive feedback
2. Engineering subteams will present their initial designs and DFMEA, and receive feedback
3. Operations will present the standard parts request system and receive feedback
4. Business will present the procurement process and receive feedback
5. Business will review the updated budget estimate
6. President will review the updated schedule and deliver final remarks

## Critical Design Review (CDR)

### Purpose
Review design prior to engineering release in preparation for manufacturing, assembly, and testing.

### Review Package
*Configuration Item
|Material|Responsible Party|
|:---|:---|
|Additional trade studies|Engineering subteams|
|BOM|Chief Engineer|
|Budget status|Business|
|CDR meta-information|Operations|
|Changes to previously accepted documents|Engineering subteams|
|DFMEAs*|Engineering subteams|
|Design specifications and supporting analyses|Engineering subteams|
|Integration Analysis|Operations|
|Manufacturing schedules|Engineering subteams, Operations, Fabrication|
|Team schedule|President|
|Testing schedules|Engineering subteams, Operations, Fabrication|
|TPM status|Chief Engineer|

### Entrance Criteria
|Criterion|Responsible Party|
|:---|:---|
|Baselined manufacturing schedules|Engineering subteams, Operations, Fabrication|
|Baselined testing schedules|Engineering subteams, Operations, Fabrication|
|Passed PDR|Team|
|Released BOM|Chief Engineer|
|Released design specifications|Engineering subteams|
|Released Integration Analysis|Operations|
|Released trade studies|Engineering subteams|
|Updated budget status|Business|
|Updated ConOps|Chief Engineer|
|Updated DFMEA|Engineering subteams|
|Updated system architecture|Engineering subteams|
|Updated team schedule|President|
|Updated TPM allocation and status|Chief Engineer, engineering subteam leads|

### Success Criteria
|Criterion|Post Review Actions|
|:---|:---|
|ConOps accepted and verified against system requirements|Implement feedback and release|
|Design specifications accepted and verified against system requirements and for manufacturability|Implement feedback|
|DFMEAs accepted and verified for recommended actions and high RPN values|Implement feedback and release|
|Manufacturing schedules accepted|Implement feedback and release|
|System architecture accepted and verified against system requirements|Implement feedback and release|
|Testing schedules accepted|Implement feedback and release|
|TPM allocation accepted and verified against system requirements|Implement feedback and release|

### Participants
- Club supervisor
- Leadership
- Club members
- Possibly members of industry/academia

### Schedule
Within two to three (2-3) weeks after the start of the second semester.

### Agenda Outline
1. Chief Engineer will review the TPM status
2. Engineering subteams will present their designs, DFMEAs, trade studies, supporting analyses, manufacturing schedules, and testing schedules, and receive feedback
3. Operations will present the Integration Analysis and receive feedback
4. Fabrication will present safety information and rules for using the manufacturing spaces
5. Business will review the updated budget status
6. President will review the updated schedule and deliver final remarks

## Test Readiness Review (TRR)

### Purpose
Review manufacturing progress and facilities set up in preparation for Proof of Life.

### Review Package
*Configuration Item
|Material|Responsible Party|
|:---|:---|
|Budget status|Business Lead|
|Manufacturing schedules|Engineering subteam leads|
|POLP*|Operations Lead|
|STEM Engagement Report|Business|
|Systems Engineering Paper|Operations Lead|
|Team competition presentation|President|
|Team schedule|President|
|Testing schedules|Engineering subteam leads|
|TPM status|Chief Engineer|
|TRR meta-information|Operations Lead, President|

### Entrance Criteria
|Criterion|Responsible Party|
|:---|:---|
|Baselined POLP|Operations Lead|
|Baselined STEM Engagement Report|Business|
|Baselined Systems Engineering Paper|Operations Lead|
|Baselined Team competition presentation|President|
|Updated budget status|Business Lead|
|Updated manufacturing schedules|Engineering subteam leads, Fabrication Lead|
|Updated team schedule|President|
|Updated testing schedules|Engineering subteam leads, Fabrication Lead|
|Updated TPM allocation and status|Chief Engineer, engineering subteam leads|

### Success Criteria
|Criterion|Post Review Actions|
|:---|:---|
|Manufacturing schedule accepted or corrective actions baselined|Implement corrective actions|
|POLP released|Release to the team|
|STEM Engagement Report accepted|Implement feedback and submit to NASA|
|Systems Engineering Paper accepted|Implement feedback and submit to NASA|
|Team competition presentation accepted|Implement feedback and submit to NASA|
|Testing schedule accepted or corrective actions baselined|Implement corrective actions|
|TPM status verified against system requirements or corrective actions baselined|Implement corrective actions|

### Participants
- Leadership

### Schedule
Within two to three (2-3) weeks before Proof of Life is due.

### Agenda Outline
1. Engineering subteam leads will discuss their manufacturing and testing progress, and receive feedback
2. Operations Lead will present the Proof of Life Plan and receive feedback
3. Business Lead will present the STEM Engagement Report and receive feedback
4. Operations Lead will present the Systems Engineering Paper and receive feedback
5. President will present the team competition presentation and receive feedback
6. Business Lead will review the updated budget status
7. President will review the updated schedule

# Index

## Tools
- Charting tools
  - [diagrams.net](https://www.diagrams.net/)
  - [Lucidchart](www.lucidchart.com)
  - [SmartDraw](https://www.smartdraw.com/)
  - [Zen Flowchart](https://www.zenflowchart.com/)
- Discord
- Google Docs
- Google Forms
- Google Sheets
- Google Slides
- Jama

## Review Package Material
- **BOM** - Bill of Materials
- **ConOps** - Concept of Operations
- **Design specifications** - CAD and drawings
- **DFMEA** - Design failure mode effects analysis
- **Integration Analysis** - A summary of key characteristics that pose integration threats and their likely impact on manufacturing, as well as recommended solutions
- **Integration Plan** - A plan for determining and monitoring key characteristics that pose integration threats
- **Manufacturing schedule** - A schedule for when and where parts and assemblies will be manufactured and assembled
- **Meta-information** - All the information about a specific review, including the final agenda
- **POLP** - Proof of Life Plan; The plan for completing Proof of Life, including open actions for facilities and the agenda/schedule for recording and editing
- **Reuse approach** - A form about what technologies/materials will be reused from previous years, and what could be reused in the future
- **SEMP** - Systems Engineering Management Plan
- [**Stakeholder requirements**](https://github.com/PurdueLunabotics/wiki/wiki/Stakeholder-Requirement-Standards)
- **Supporting analyses** - Includes FEA, calculations, etc.
- [**System architecture**](https://github.com/PurdueLunabotics/wiki/wiki/System-Diagram-Standards)
- [**System requirements**](https://github.com/PurdueLunabotics/wiki/wiki/System-Requirement-Standards)
- **TPM** - Technical Performance Measure; A technical quantity derived from system requirements that should be tracked regularly to ensure major design issues are caught well in advance
- **Testing schedule** - A schedule for when and where parts and assemblies will be tested
- [**Trade studies**](https://github.com/PurdueLunabotics/wiki/wiki/Trade-Study-Standards)