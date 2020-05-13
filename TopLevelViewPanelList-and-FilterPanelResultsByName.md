The TopLevelViewPanelList is used to switch between DetailedPanelResults and FilterPanelResultsByName.
By default the component will display the FilterPanelResultsByName component.  
  
The FilterPanelResultsByName will display all panels in the org, and can then be filtered by searching for  a specific contact name.  
  
The search query term is used to perform a SOQL query that returns panels where the Contact.Name is a fuzzy match to the user input.  
  
For each returned panel in the list, it is possible to perform two actions.  
  
The View_Panel_Results action will navigate to the DetailedPanelResults for the given panel, and the Edit_Panel_Info will fire the GoToEvent.evt and pass in the Panel.Id as an argument.  