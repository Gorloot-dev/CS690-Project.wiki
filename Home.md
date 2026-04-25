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

* UC1 : Show the all items in table list and navigating
   - [FR1](https://github.com/Gorloot-dev/CS690-Project/issues/2): Menu to show options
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
   - [FR11](https://github.com/Gorloot-dev/CS690-Project/issues/12): The system shall allow the user to filter the inventory list by category (e.g., Electronics, Tools)

* UC5 : Manage Categories
   - [FR12](https://github.com/Gorloot-dev/CS690-Project/issues/13): The system shall allow the user to define custom categories for organizing items.
   - [FR13](https://github.com/Gorloot-dev/CS690-Project/issues/14): The system shall allow the user to assign items to specific categories during creation or editing.

***

# Prioritization

**HIGH** due to essential functionality - FR1 , FR2, FR3. FR4, FR5, 

**MEDIUM** Although its in the scenario, it is not high priority - FR8, FR9, FR10

**Low** Deletion usually does not happen since an item is only added after its bought. FR7, FR11, FR12, FR13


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


![Domain Model](https://github.com/user-attachments/assets/d99dbbd5-2299-4ba0-967e-0da9c3f404db)

# Activity Diagrams



## UC1 



![UC 1](https://github.com/user-attachments/assets/a5394f11-e77d-444d-828a-a9ede4246290)



## UC2  



![U2](https://github.com/user-attachments/assets/1f51281b-ad9a-46db-9c76-b7dc08a73df9)

![UC 2](https://github.com/user-attachments/assets/cbc3f997-b1a2-4f67-baa2-75a19e681501)



## UC3



![UC 3 ](https://github.com/user-attachments/assets/1d55cb95-9175-4f76-8190-be9fa78d00de)



## UC4



![UC4](https://github.com/user-attachments/assets/3ffa1f51-3e9c-441a-aa9c-16753a18d2cc)

## UC5


![UC 5](https://github.com/user-attachments/assets/b082084e-cba9-4e69-a6b3-cc46ed70be11)


***

# Architecture

The program will follow Architecture of Dotnet 10, which is MVC.


<img width="876" height="613" alt="image" src="https://github.com/user-attachments/assets/925b1d1e-8e07-4a85-8d91-11fa05f3cbe7" />



***

# User Interface

<img width="743" height="789" alt="image" src="https://github.com/user-attachments/assets/a99ff68e-8501-4cb2-b3b5-9ee69c4b25d9" />

***
# User document

This application helps you to manage items bought and its detail. An inventory tracker for busy people.

* Show All
   - This option will show everything that is saved in the system
 
* Add items
   - All fields are required to be entered.
   - The fields are Name, Type, Purchase location, Home location, Purchase Date, Warranty End, and Importance
   - The date can be input only year and month

* Edit Items
   - The option will show the tables and ask you which ID entry you want to edit.
   - Everything is editable except for the ID
   - There is sub-menu that allows user to delete an entry by ID

* Show Duplicate

   - The option will show you the duplicates in the inventory based on the name
   - The program will also provide count of duplicate items. If there are four items and two of them share the same name, the count will be two.

* Exit
   - This will simply exit the program.


***
# Development document 

Inventory Manager is a console based and dotnet program.

* Install .NET SDK from [.Net](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
  - Spectre.Console is required to run.

* Install Git from Official Git website

* Clone or Download the program - 
  - use command : dotnet clone https://github.com/Gorloot-dev/CS690-Project
* Run the program
  - use command: dotnet run
* Test the Program
  - use the command to test : dotnet test

* Usage Guide
  - Add Item: Select option 2. Enter details like Name, Type, and Location.
  - Edit Item: Select option 3. Enter the ID of the item you wish to modify.
  - Show All: Select option 1 to view a table of all current items.

* Contributing
 You are welcome to contribute. Please follow below.

  - Fork the repository.
  - Create a feature branch.
  - Commit your changes.
  - Push to the branch and open a Pull Request.

***
# Deployment


***
## Prerequisites

* [.Net 10 ](https://versionsof.net/core/10.0/10.0.1/) SDK should be installed
* Go to the latest release - https://github.com/Gorloot-dev/CS690-Project/releases
* Download and unzip CS690-Project-main-1.0.0.zip
* Spectre.Console is required - dotnet add package Spectre.Console

## Execution

* CD to the directory  using terminal  
  - /CS690-Project-main\CS690-PROJECT - **dotnet run**
  - Go to Directory \CS690-Project-main\CS690-PROJECT\bin\Release\net10.0 - **dotnet run CS690-PROJECT.dll**


***







