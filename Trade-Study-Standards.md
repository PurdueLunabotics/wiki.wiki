# THIS PAGE IS UNDER REVIEW AND MAY NOT REFLECT THE REVISED STANDARDS

# Introduction
The purpose of this page is to provide a guide and standard for documenting important decisions using trade studies. Being an engineering competition club, the core of what we do is make decisions. While most decisions are done by individuals and can be informally or implicitly recorded, other more consequential decisions would benefit from a more formal process. This page will discuss the purpose of documenting decisions before breaking down the levels of trade studies used in this club.

# Purpose and Goals
Decision-making is often the most time-consuming and effortful part when it comes to design, so it's in our best interest to write down how that process went down. Documenting our decisions becomes helpful because we can refer back to them to justify the choices we make later, fall back on an alternative if the first choice fails, and aid similar future decisions. Having a rigorous method backing decisions made also helps instill confidence in the design when presenting to other stakeholders, which may be crucial in earning their acceptance.

# Levels of Trade Studies
Depending on the severity of the decisions being made, different levels of documentation may be optimal. Under-documenting important decisions can lead to headaches later in the process, but over-documenting simple decisions can stifle innovation and progress. Note that for the levels below, only one type of documentation is needed at a time (if a Full Preemptive trade study is used, a Basic trade study is not needed for that same decision).

## Basic
### Purpose
A simplified trade study to capture decisions made quickly and from intuition/experience.

### When to Use
- **Required** at a minimum for subteam level and project team level systems
- Encouraged for all significant decisions and lower-level systems

### Elements
- System/component in question
- List of solutions along with descriptions for each
- Winning solution
- Justification for choosing the winning solution
- Relative ranking of the other solutions compared to the winner
- People involved in the process (at all)
- Who made the decision
- Chief Engineer and Systems Lead approvals

### Process
1. Identify the system or component of interest.
2. Identify and/or brainstorm solutions.
3. Evaluate the solutions.
4. Identify the winning solution.
5. Receive approval from the Chief Engineer for the decision and the Systems Lead for following documentation standards.
- Alternatively, if applied retroactively simply document the elements as accurately as possible and obtain the Chief Engineer's and Systems Lead's approvals.

## Full Preemptive
### Purpose
A comprehensive trade study done in anticipation of a complex decision to be made, usually when prior experience is lacking or when the system is critical.

### When to Use
- **Required** for subteam systems that the club has no prior experience with
- Encouraged for subteam level and project team level systems

### Elements
- System/component in question
- List of relevant system requirements and design goals
- List of criteria developed along with its scoring type, weight, and which system requirements or design goals they map to
- Names of people that developed the criteria
- List of solutions along with descriptions for each
- Names of people that created the solutions
- Scoring breakdown for each solution
- Names of people that scored the solutions (preferably mapped to which solutions they scored)
- Winning solution
- Justification for choosing the winning solution
- Who made the decision
- Date the decision was made
- Chief Engineer and Systems Lead approvals

### Process
1. Identify the system or component of interest.
2. Identify the system requirements and design goals that apply to the system or component of interest.
3. Develop the scoring criteria based on the system requirements and design goals, noting who contributed.
4. Identify and/or brainstorm solutions, noting who contributed.
5. Score the solutions based on the scoring criteria, noting who scored what solution.
6. Decide on a winning solution based on the scoring results, combined with other experiential factors.
7. Document who made the decision and what the rationale behind the decision was, along with the date the decision was made.
8. Receive approval from the Chief Engineer for the decision and the Systems Lead for following documentation standards.

## Full Reactive
### Purpose
A comprehensive trade study done when an intuitive solution is not clear and the solutions are controversial.

### When to Use
- Should be used when intuitive judgment is insufficient or inconclusive
- Should be used when reassessment is necessary for a previous decision

### Elements
- System/component in question
- List of relevant system requirements and design goals
- List of criteria developed along with its scoring type, weight, and which system requirements or design goals they map to
- Names of people that developed the criteria
- List of solutions along with descriptions for each
- Scoring breakdown for each solution
- Names of people that scored the solutions (preferably mapped to which solutions they scored)
- Winning solution
- Justification for choosing the winning solution
- Who made the decision
- Date the decision was made
- Chief Engineer and Systems Lead approvals

### Process
1. Identify the system or component of interest.
2. Identify the system requirements and design goals that apply to the system or component of interest.
3. Develop the scoring criteria based on the system requirements and design goals, noting who contributed.
4. Score the solutions based on the scoring criteria, noting who scored what solution.
5. Decide on a winning solution based on the scoring results, combined with other experiential factors.
6. Document who made the decision and what the rationale behind the decision was, along with the date the decision was made.
7. Receive approval from the Chief Engineer for the decision and the Systems Lead for following documentation standards.

# Best Practices
## Developing Scoring Criteria
The scoring criteria should be derived from the relevant system requirements and design goals for the system or component of interest. Looking at the numerical requirements associated with them can help with determining what the criteria should evaluate. Scoring can either be a threshold scoring that eliminates a solution if they don't meet a certain threshold or an optimization scoring that favors solutions that better optimize some parameter. Qualitative parameters should be carefully mapped to a numerical counterpart. Ideally, optimization scoring should use a scale from 1 to 5, and all criteria should have the same scoring range. Weights for each criterion should ideally sum to one so that the maximum score is simple to calculate.

## Scoring Solutions
The people responsible for scoring the solutions should have as little personal investment in the solutions as possible to prevent conflict of interest. When a conflict of interest is unavoidable, employ multiple people to score a solution. Rather than average different scores from different people, try to have multiple people be part of a committee that decides on the scores together when employing multiple people to score a solution.

## Selecting a Winner
When choosing a solution, the scores that may have resulted from a full trade study provide a piece of strong advice and baseline but should not be the sole factor of consideration. If some external considerations not captured by the criteria were important, then that should also play a role in the decision-making process. Playing the Devil's Advocate helps here to identify potential flaws that may not be reflected by the scores alone. Whatever the winning solution is, be sure to document why it was the winner.