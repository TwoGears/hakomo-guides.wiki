### Software Requirements Specification – Outline 
* **Introduction**  
The introduction serves to orient the reader. It describes both the system and the SRS itself.
* **Purpose**  
This section describes the purpose of the document. Typically, this will contain a brief two- or three-sentence description, including the name of the project. For example: “The purpose of this document is to serve as a guide to designers, developers and testers who are responsible for the engineering of the (name of project) project. It should give the engineers all of the information necessary to design, develop and test the software.” This is to ensure that the person reading the document understands what he or she is looking at.
* **Scope**  
This section contains a brief description of the scope of the document. If the SRS is a complete description of the software, then it will state something similar to: “This document contains a complete description of the functionality of the (name of project) project. It consists of use cases, functional requirements and nonfunctional requirements, which, taken together form a complete description of the software.” For complex software, the requirements for the project might be divided into several SRS documents. In this case, the scope should indicate which portion of the project is covered in this document.
* **System Overview**  
This section contains a description of the system. This is essentially a brief summary of the vision and scope of the project.
* **References**  
Any references to other documents (including the vision and scope document) should be included here. These may include other documents in the organization, work products, articles, and anything else that is relevant to understanding the SRS. If there is an organizational intranet, this section often includes URLs of referenced documents.
* **Definitions**  
The definitions section contains any definitions needed to understand the SRS. Often it will contain a glossary, defining terms which the reader may not be familiar with (or which may have a specific meaning here that differs from everyday use). This section may also contain definitions of any data files that are used as input, a list of any databases which may be needed, and any other organizational or workflow-related information that is needed to understand the SRS.
* **Use Cases**  
This section contains a set of use cases that describe the external behavior of the software. A use case is a description of a specific interaction that a user may have with the software. Use cases are deceptively simple tools for describing the functionality of the software. 
A use case is a simple, straightforward tool that can be used to completely describe all of the behavior of a piece of software. It contains a textual description of all of the ways that the intended users could work with the software through its interface. Use cases do not describe any internal workings of the software, nor do they explain how that software will be implemented. They simply show how the steps that the user follows to use the software to do his work. All of the ways that the users interact with the software can be described in this manner.

|Use Case Field Name|Explanation|
|-------------------|-----------|
|**Name**|_Use case number and name_|
|**Summary**|_Brief description of the use case_|
|**Rationale**|_Description of the reason that the use case is needed_|
|**Users**|_A list of all of the categories of users which interact with this use case_|
|**Preconditions**|_The state of the software before the use case begins_|
|**Basic Course of Events**|_A numbered list of interactions between the user and one or more users_|
|**Alternative Paths**|_Conditions under which the basic course of events could change_|
|**Postconditions**|_The state of the software after the basic course of events is complete_|

This section will contain multiple use cases, enough to define all of the interactions the users will have with the software.  
Example (a simple search-and-replace function):

|Name|_UC-8: Search_|
|------------------|--------|
|**Summary**|_All occurrences of a search term are replaced with replacement text._|
|**Rationale**|_While editing a document, many users find that there is text somewhere in the file being edited that needs to be replaced, but searching for it manually by looking through the entire document is time-consuming and ineffective. The search-and-replace function allows the user to find it automatically and replace it with specified text. Sometimes this term is repeated in many places and needs to be replaced. Other times, only the first occurrence should be replaced. The user may also wish to simply find the location of that text without replacing it._|
|**Users**|_All users_|
|**Preconditions**|_A document is loaded and being edited._|
|**Basic Course of Events**|_**1.** The user indicates that the software is to perform a search-and-replace in the document. **2.** The software responds by requesting the search term and the replacement text. **3.** The user inputs the search term and replacement text and indicates that all occurrences are to be replaced. **4.** The software replaces all occurrences of the search term with the replacement text._|
|**Alternative Paths**|_**1.** In step 3, the user indicates that only the first occurrence is to be replaced. In this case, the software finds the first occurrence of the search term in the document being edited and replaces it with the replacement text. The postcondition state is identical, except only the first occurrence is replaced, and the replacement text is highlighted. **2.** In step 3, the user indicates that the software is only to search and not replace, and does not specify replacement text. In this case, the software highlights the first occurrence of the search term and the use case ends. **3.** The user may decide to abort the search-and-replace operation at any time during steps 1, 2 or 3. In this case, the software returns to the precondition state._|
|**Postconditions**|_ All occurrences of the search term have been replaced with the replacement text._|