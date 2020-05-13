%RecordPanelData.cmp%
Record Panel Data
This component will display contact information to the panel. The information displayed is: 
 - Name : Name of interviewee
 - Template : Curriculum for interviewee
 - Date/time : Date/Time when the interview will start.
 - Duration : How long interview time was.
 - Mode : Type of system used for interview. (Example: Skype, Google Hangout) 
 - Panel Round : How many Rounds of panel interviewee have
 - Recording Consent :  Checkbox for asking if we eligiable to see this data.
Above are output fields and can not be edited on this page. They are for viewing only. 

A set of topics related to the contact will also be displayed. These topics are described in the 'Record Panel Data Topic' section. 

The 'Record Panel Data' component also allows the following fields to be edited: 
 - Overall feedback: Interviewers can provide feedback about the interviewee.
 - Client interview ready: Checkbox to determine if interviewee is professional interview ready. 
 - Panel Comments: Interviewers can add additional comments. 
 - Recording Link: If recording consent has been granted, type URL link where video is stored. 

%%RecordPanelDataController.js%%
Contains a two functions. 

The 'recordLoaded' function  loads the specific panel to be displayed. It does so by accessing the panel Id 
from the component view and using the getTopics function in Apex controller. Then it performs the 
usual Callback stuff to update topics in the component view. 

The 'handleSaveRecord' function updates and saves the modified panel and related topic records. Starts by Priming the 
'updatePanelTopics' method in the Apex controller acquiring the attributes from the component view.
Then pass the panel Id and its associated topics into Apex controller method. Afterwards, Fire  an event that returns 
the user to the home page. 
    

%RecordPanelDataTopics.cmp %
Record Panel Data Topic
Create attributes for each topic field, including the topic object itself, to store information in variables. 
View each Topic field for edit. Name and Max Score display only. Modify Actual Score, Repanel, and Comments field. 

This component is placed inside 'Record Panel Data' component. Displays information for the topic:
 - Name : Name of Component.
 - Max score : Max score to be inputed by Curriculum - Read Only.
 - Actual score : This is editable and will update once update is selected.
 - Repanel : Editable and is checked if interviewee is required to repanel on this topic.
 - Comments: Comments for current topic

 %RecordPanelDataController.cls%
 Apex controller responsible for validating topics and panel to be updated. Also updates the panel and topic and returns a boolean
 responsible for letting the client side controller whether or not to redirect to home or to prompt user to fill in comments in panel.