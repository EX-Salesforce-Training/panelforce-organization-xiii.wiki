Curriculum Component Technical Documentation

Purpose
_______

The Curriculum Component's purpose is to save a curriculum object's topic max score and topic name fields in a comma separated value list, 
in addition to creating a curriculum object. The component has five buttons:

    1. A "-" button to remove topics fields. 
    2. A "+" button to add topic fields.
    3. A previous page button to navigate to the previous page of the component where field values are stored.
    4. A next page button to navigate to the next page of the component where field values are stored.
    5. A submit button to submit the curriculum sObject with the comma seperated field value lists.

The component in combination with the buttons provide an interative experience for the user when creating curriculum for the New Panel Sheet component.

Apex Controller
________________

The Apex controller submits a curriculum object to the database once the name,max score and topic fields are filled by the user. 

JavaScript Controller
_____________________

The JavaScript controller provides functionality for all buttons through their respective methods. 

Buttons of note:  
    1. The "+" button adds new input fields to the curriculum component every time it is clicked. 
        - These input fields create temporary topic sObjects that store their respective "max score" and name fields. 
          Once the list of objects are populated, the "max scores" and name fields are referenced and converted into a comma seperated string. 
          These strings are then added to the curriculum component's fields. 
          For example : The list of topic's "max score" fields are turned into a comma seperated list and placed into the curriculum component's "max scores" field. 

    2. The "-" button removes the input fields from the curriculum compoenet every time it is clicked.
        - The topic sObjects are removed in addition to the reference of their respective fields to the curriculum object. 

Component's View
________________

Initialization is performed through the "doInit" method from the aura handler "init". 
This initializes the view of the component, including the buttons, input fields and helper style methods.