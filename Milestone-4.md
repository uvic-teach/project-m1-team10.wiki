## Architecture Documentation Package
Refer to the [Software Architecture Document Wiki](https://github.com/uvic-teach/project-m1-team10/wiki/Software-Architecture-Document)


## Review of the Architecture Package
### 1. Question Set Name: Supporting Development

### 2. Purpose
The purpose of this question set is to get support and feedback on the current state of the Software Architecture Document (SAD), and why or how it can be improved in the context of supporting the development of the system it describes.The goal is to improve its effectiveness in supporting the development of the described system.

### 3. Stakeholders and Concerns
Everyone who is a partner in the architecture of the software system should be up to date with its contents.

The system architects are concerned that the SAD is a comprehensive description of the system and contains enough information to allow for development of the system.

The developers are concerned that the SAD has enough detail to allow them to base their implementation off of the information in the SAD.

### 4a. Questions
**Respondents:** System Architects
1. Between units are you able to see different dependencies?
2. Does each view that requires development have enough description to develop a suitable view?
3. Are there enough different views of description to allow the development of the system?
4. How are you able to tell if the view that requires development has enough description?
5. Are there any grey areas in the description that will cause uncertainties in decision blocks of the development?
6. Are there any specific challenges or ambiguities in the description of dependencies between units that might impact the overall clarity and decision-making during the development process?


**Respondents:** Developers
1. Are you able to see what parts need development?
2. For the units that require development, are you able to tell how much developmental resources they will take?
3. Is there enough development resources?
4. Can a schedule of what needs to be done be laid out for this development?
5. Are there enough descriptions to implement all units of the design? 
6. Is there enough description to know when a view should be changed in the system?

**Respondents:** All stakeholders
1. Can you identify open, partially resolved, or unresolved issues in the SAD?

### 4b. Expected Answer
In the case of the developers and software architects, a persuasive justification for each question should be presented to create a convincing argument that the SAD entails all the important attributes to implement the design.

### 4c. Criticality
Any concerns or flaws arising from the questions should be considered highly significant and be addressed with clarification by the stakeholders and subsequent changes to the SAD.

### 5. Advice
N/A

## Review Results

### Our Answers 

**Respondents:** System Architects

1. Yes, diagrams and descriptions show dependencies between microservices. 
2. Yes, there are enough textual descriptions and diagrams to develop, except the UI 
3. No, there was no documentation of the UI view in the SAD 
4. System was implemented with provided description 
5. Yes – documentation doesn’t state specifics of how views should be implemented 

**Respondents:** Developers

1. No, this was not included in the SAD 
2. Can tell what technical resources will be required but SAD does not include information about human resources 
3. Unknown 
4. No, not without more information about human resources required 
5. Yes, functionality of each unit is described in detail 
6. No 

**Respondents:** All stakeholders

1. Yes

### EcoPower’s Answers 

**Respondents:** System Architects

1. Yes, it is shown in the system’s C&C diagram 
2. Yes, this is shown across the document in various sections (Element Catalogue, Relevant Use Case Diagrams) 
3. They noted enough time was not given so no 
4. N/A 
5. No, the description is not ambiguous 
6. No

**Respondents:** Developers

1. No, progress on development is not very clear 
2. N/A 
3. N/A 
4. N/A 
5. N/A 
6. N/A 

**Respondents:** All stakeholders

1. Yes 

### Analysis 

The questions for System Architect stakeholders received similar responses from both teams. Each team thought that their Architecture Documentation package had enough description to see dependencies between units and develop views of the system, however, both teams also thought that there was not enough description in their documentation to implement all parts of the system. One difference between the teams was that the EcoPower team thought that there were no grey areas in their documentation package, while our team thought that there were some grey areas in the descriptions of how the system should be implemented. 

The EcoPower team had not finished development and had not written their documentation for the use of developers, so they did not find the questions for Developer stakeholders to be applicable to their documentation package. Due to this, they only answered the first question, and stated that the documentation was not clear on the development progress. This was the same answer given by our team. Since our team found these questions to be applicable to our documentation, we answered the rest of the questions. We found that our documentation package contained details about units of the system that required implementation but did not contain enough information about the human resources required for this system for concrete plans or timelines for the project to be made. 

Both teams could identify open, partially resolved, or unresolved issues in their documentation packages. 

The differences in the answers from each team could be due to the fact that each team wrote their documentation packages with different audiences in mind. This resulted in the major difference of the EcoPower team not answering all questions directed at Developers. 

## Final System Implementation
The final sprint full implementation of appointment booking for patient and doctors, health history, patient lookup, and doctor availability.
Watch a [demo](https://www.youtube.com/watch?v=E9zOyw9fvbA) of the health record system. 

## Contribution Summary

| Name | Contributions |
|----- | ------------- |
| Jack Klobchar| Created login functionality for users, appointments interface for users |
| Sydney Macdonald | Coded login functionality for doctors, wrote Architecture Documentation review results |
| Saxon Forster| Added How the SAD is Organized, How a View is Documented, Problem Background |
|Tyler Le | Software architecture package, review, and worked on the SAD |
| Oluwatoni David | Created health history section of ui, doctor availability  |
| Noah Araki | Software architecture package, review |
 