Welcome to the CS690-Project wiki!


***


# Scenario: A Day in the Life of Kevin


***

Morning

Kevin wakes up to the sound of the washing machine clunking. “That doesn’t sound good,” he thinks. He remembers the machine is under warranty butcan’tfind the paperwork. “It must be in one of those drawers,” he mutters, rummaging through stacks of papers.


Late Morning

While working in his home office, Kevin notices a small dentinthe bookshelf. “When did I buy this?”hewonders. He thinks it might still be covered by the store’s repair policy butdoesn’tremember the purchase date or store details.


Lunch

At lunch, Kevin chats with his neighbor, who mentions a recent break-in down the street. “I should takean inventoryof my valuable items,” Kevin thinks. He feels uneasy about not having a record of his electronics and other important belongings.


Afternoon

Later, Kevin decides to clean out his garage. He finds an old toolbox filled with random tools and parts. “Do I even know what’s in here anymore?”heasks himself, realizing he often buys duplicate items because he forgets what he already owns.


Evening

At the end of the day, Kevinreflects onhow disorganized his home feels. “If I had a system to track what I own and important details like warranties, I’d feel so much more in control,” he resolves.



***


# Business Requirement

To create a software that helps to keep track of things bought and their information such as warranty.

* UC1 : Show the all items in table list
   - [FR2](https://github.com/Gorloot-dev/CS690-Project/issues/3) : A function the show all items in table list.
   - [FR3](https://github.com/Gorloot-dev/CS690-Project/issues/4) : Ability to navigate back to main menu

* UC2 : CRUD on Items information
   - [FR4](https://github.com/Gorloot-dev/CS690-Project/issues/5) : The system shall have ability to input new item's name, type and purchase location
   - [FR5](https://github.com/Gorloot-dev/CS690-Project/issues/6) : The system shall have ability to input date of purchase and Warranty length
   - [FR6](https://github.com/Gorloot-dev/CS690-Project/issues/7): The system shall allow the user to mark an item as "Important" (boolean)
   - [FR7](https://github.com/Gorloot-dev/CS690-Project/issues/8): The system shall allow the user to delete an existing item from the inventory
   - [FR8](https://github.com/Gorloot-dev/CS690-Project/issues/9): The system shall allow the user to edit/update the details of an existing item

* UC3 : System can identify the duplicated items 
   - [FR9](https://github.com/Gorloot-dev/CS690-Project/issues/10): The system shall provide a specific view or report listing items identified as duplicates
   - [FR10](https://github.com/Gorloot-dev/CS690-Project/issues/15): The system automatically checks for existing items with the exact same name when a new item is being added

* UC4 :  Search and Filter
   - [FR10](https://github.com/Gorloot-dev/CS690-Project/issues/11): The system shall allow the user to search for an item by name or ID.
   - [FR11](https://github.com/Gorloot-dev/CS690-Project/issues/12): The system shall allow the user to search for an item by name or ID.

* UC5 : Navigating and Data Saving
   - [FR12](https://github.com/Gorloot-dev/CS690-Project/issues/13): The system shall save the inventory data to a local file (text or CSV/JSON)
   - [FR13](https://github.com/Gorloot-dev/CS690-Project/issues/14): The system shall load the saved inventory data from the local file upon startup.
   - [FR1](https://github.com/Gorloot-dev/CS690-Project/issues/2): Menu to show options
***

# Prioritization

**HIGH** due to essential functionality - FR1 , FR2, FR3. FR4, FR5, FR12, FR13

**MEDIUM** Although its in the scenario, it is not high priority - FR8, FR9, FR10

**Low** Deletion usually does not happen since an item is only added after its bought. FR7, FR11


***

# Non-Functional Requirements

Potential easier UI accessibility and FR6 - the entry can be edited, the case of being deleted is very rare.

***

# Constraints

The UI will be console-based.

You have to use dotnet latest version (10 currently)


***

# Prototype


<img width="1081" height="832" alt="image" src="https://github.com/user-attachments/assets/c42f1eb6-7387-437f-97da-799e61e14f94" />



***

# Domain Model


<img width="985" height="513" alt="image" src="https://github.com/user-attachments/assets/7f965f9e-2127-48e1-bc26-cf7a53f46f18" />

# Activity Diagrams



## UC1 FR 

shows all the item in table form

<img width="907" height="510" alt="image" src="https://github.com/user-attachments/assets/e28b5d54-252a-452a-b0f3-35003af767aa" />


## UC2 FR2 

The feature to add the items information


<img width="682" height="582" alt="image" src="https://github.com/user-attachments/assets/56b98525-a1f8-4f5c-be5f-5c9bf26c4072" />


## UC2 FR3 

The feature to delete the item

<img width="562" height="678" alt="image" src="https://github.com/user-attachments/assets/202a2d6d-7d6d-428a-9b99-8e2ab4c4f307" />


## UC2 FR4 

This will edit/update the existing item

<img width="597" height="671" alt="image" src="https://github.com/user-attachments/assets/70f8256f-baaf-47e9-b307-2c279b68c21d" />

## UC3 FR5 

The feature will show all duplicated items or have the option to show the specific one.

<img width="832" height="612" alt="image" src="https://github.com/user-attachments/assets/995676f8-0519-4c91-ae2a-b11d2c8e87be" />


***

# Architecture

The program will follow Architecture of Dotnet 10, which is MVC.


<img width="876" height="613" alt="image" src="https://github.com/user-attachments/assets/925b1d1e-8e07-4a85-8d91-11fa05f3cbe7" />



***

# User Interface

<img width="743" height="789" alt="image" src="https://github.com/user-attachments/assets/a99ff68e-8501-4cb2-b3b5-9ee69c4b25d9" />


