Main Page and Navigation Events Documentation

Purpose
_______

1. Main Page:
    - The Main Page component contains the tabset and handles the Navigation Events which coordinates Navigation between tabs.

2. Navigation Events:
    - "Navigate to Home Page," takes no parameters and returns the user to the homepage. 
    - "Navigate to Record Panel Data Date/Time," takes date/time and associate as parameters and takes you to the record panel data component. 
       Uses date/time and the Contact Id as a composite key to find the corresponding Panel.
    - "Go to Edit Event," takes a Panel Id as a parameter and takes you to the record panel data component.


Tabset
______

Contains the four main regions of our top level component.
1. View Panels: View panels goes to the "Top Level View Panel List" component.
2. View Panels By Associate: View Panels By Associate goes to the "Top Level View Contact List" component.
3. Conduct a Panel: Conduct a Panel goes to the "New Panel Sheet" component.
4. Create a Curriculum: Create a Curriculum goes to the "Curriculum Comp" component.