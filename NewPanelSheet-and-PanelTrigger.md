This component’s function is to allow the user to create a new panel, while choosing a template curriculum, associate, and panel conductor.

When the panel is created, the user can also define whether or not the associate has given consent to record features such as; what the mode of communication will be, what the duration of the panel will be, and the date/time that the panel will start.

The user can click the cancel button at any point to be navigated back to the primary view component using the NavigateToHome event. 

When the user has completed the form, they can press submit to refresh it and allow them to continue creating panels, or they can press the next button to continue on to the conduct a panel sheet. 
When a panel is submitted, the PanelTrigger trigger acts on the record(s) twice, once before insert and once after insert. 

Before insert, the PanelTrigger calls incrementPanelRound from the PanelRoundHelper class, sending the inserted records, which counts the number of previous panels from that associate, and sets the Panel Round equal to one plus that amount, e.g. if the associate has completed two panels already, their third panel will have a Panel Round value of 3. 

After insert, the PanelTrigger calls createTopics from the TopicMaker helper class, sending the inserted records, which queries the Template Curriculum parent objects of each panel. Iterating through a list of Strings and a list of Integers drawn from the values in the CSV fields on the parent curriculum, the class creates topics with values populated from those fields, relates them to the parent Panel, then adds them to a list which is inserted all at once at the end of the method. 

At the end of this process, a new Panel is created with user-specified fields, and a related list of Topics populated using the CSVs from the parent Curriculum, Template__r. This means that the Panel, with associated Topics, is appropriately prepared for the RecordPanelData component.