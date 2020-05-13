The PanelHistory component consists of a data table that displays information from all of a specified associates completed panels.  
  
On each row of the data table there is a drop down action that allows a user to see a more detailed view of the panel by navigating to the corresponding DetailedPanelResults component.  
  
The PanelHistoryController apex class takes in a Contact.Id as an argument, and then performs a SOQL query that returns all panels that were assigned to the specified Contact.  