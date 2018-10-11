<h6>Upto date with Sep 2018 results</h6>

## Controls

### Link 
* Support for an inline icon (optional) 
* Outline for keyboard support 


### Label
* Label is only used in the context of a form element and not the same use cases as `fd-label`or `fd-satus-label`
* `*` is used to indicate required label and a `:` for accessibility (screen readers work better if there is colon). 
* Example - `Lable:*`
* Optional error state could include an icon before the text - `[i]Label:*` 

### Button
* The button consists of one or two clickable areas. The first area can either contain text or any kind of content. The second area (optional) contains a drop-down arrow. <BR><img width="413"  src="https://user-images.githubusercontent.com/15215400/46753089-7e35bb00-cc84-11e8-8c25-11dea3609603.png"> <br> 
* Split button with actions <br> <img width="157" src="https://user-images.githubusercontent.com/15215400/46753528-bee20400-cc85-11e8-9a6b-56c9fb732e06.png">



### Dialog :new:
* simlar to `fd-modal`, but does not dim out the background <br><img width="367" src="https://user-images.githubusercontent.com/15215400/46756799-e63ccf00-cc8d-11e8-9125-f81fbe5135d9.png"><br>
* [Full specs](https://teams.microsoft.com/_#/pptx/viewer/teams/https%3A~2F~2Fsap.sharepoint.com~2Fteams~2FDDBWorkstreams~2FShared%20Documents~2FDesign%20Specifications~2FSpecifications~2FControls~2FDialog.pptx?threadId=19%3A6d7fc92ef619458eb00db162f50935e0%40thread.skype&baseUrl=https%3A~2F~2Fsap.sharepoint.com~2Fteams~2FDDBWorkstreams&fileId=719219C1-45D0-4962-801B-86A711BB56E3&ctx=files&viewerAction=view)

### Check Box
* Keyboard support - border around the label as well as the checkbox <br><img width="662" src="https://user-images.githubusercontent.com/15215400/46757801-ceb31580-cc90-11e8-968f-cc7e7d77b212.png"><br>
* Semantic colors <br><img width="203" src="https://user-images.githubusercontent.com/15215400/46757870-0621c200-cc91-11e8-82cb-852e9c659d70.png"><br>
* Cozy/compact support
* RTL, LTR
 
### Combo Box (part of input) 

### Date Picker
* Time picker diffrent from current fdui implimentation <br><img width="220" src="https://user-images.githubusercontent.com/15215400/46811364-3b351f80-cd38-11e8-8dfd-3ba5c129802b.png"><br>
* Date time combo <br><img width="528" src="https://user-images.githubusercontent.com/15215400/46812511-77697f80-cd3a-11e8-8f2b-ee825941923c.png"><br>
* Date range picker <br><img width="512" src="https://user-images.githubusercontent.com/15215400/46812920-581f2200-cd3b-11e8-9c8c-8700f3ee5325.png"><br>


### Radio Button
* Keyboard support <br><img width="117" alt="screen shot 2018-10-11 at 10 03 56 am" src="https://user-images.githubusercontent.com/15215400/46813908-36269f00-cd3d-11e8-91a5-9835a6b7503f.png"><br> 
* Symantic colors <br> <img width="287" src="https://user-images.githubusercontent.com/15215400/46813954-53f40400-cd3d-11e8-88b9-6178f4951329.png"><br>

### Select (part of input) 

### Text Area
* The maximum length of the content shall be defined in characters. If defined, the number of remaining / exceeding characters are shown
<br><img width="463" alt="screen shot 2018-10-11 at 10 08 54 am" src="https://user-images.githubusercontent.com/15215400/46814134-b2b97d80-cd3d-11e8-9c0e-8ea65e30db68.png"><br>
* We don't show any error states for text area (same as input states) 

### Input Field
* token support inside an input field<br><img width="291" src="https://user-images.githubusercontent.com/15215400/46811096-b2b67f00-cd37-11e8-9d47-900975930885.png"><br>
* RTL support
  
## Icons 
![](https://user-images.githubusercontent.com/15215400/46690150-39981a00-cbc7-11e8-83b5-51a9729d5b36.png)

## UI Text 
Agreed upon UI Text 

| UI Text  |   Description |
|----------|-------------|
| Accept   |  Accept invitations, contracts. (Neg: Decline) |
| Add      |  Add an existing object to a list. (Neg: Remove)|
| Approve  |  Grant permission (for example, for budget or vacation). (Neg: Reject) |
| Back     |  Go back to the previous screen.|
| Cancel   |  Standard term for aborting an action without saving any changes. |
| Close    |  Close the dialog or window. |
| Copy     |  Create a new object or item based on an existing one. In this case, the user adapts the core data copied from an existing object. |
| Cancel   |  Standard term for aborting an action without saving any changes. |
| Decline  |  Decline invitations. |
| Delete   |  Delete the object or item itself. Use “Delete” if the object or item has already been actively saved. |
| Discard  |  Discard a draft for a new object, or a draft version containing changes to an existing object. Use “Discard” if the object or item has not yet been actively saved by the user. |
| Delete   |  Delete the object or item itself. Use “Delete” if the object or item has already been actively saved. |
| Edit     |  Trigger Action: Make changes to an existing object. |
| Filter   |  Depends on the context. Typically an icon text (e.g. to filter table entries). See the Icons tab. |
| Forward  |  Forward a request to a manager or decision-maker. |
| Next     |  Continue to the next screen (in a workflow with the sequence of activities). |
| OK       |  Confirm settings that may or may not have been changed (for example, filter settings for a table).Note: In most cases, a specific action verb is preferable. |
| Reject   |  Refuse permission. (Pos: Approve) |
| Remove   |  Remove the reference to an item (e.g. remove a person from a distribution list). (Pos: Add) |
| Save     |  Standard action for saving changes to existing objects when no workflow is being triggered. |
| Share    |  Tooltip text for the share icon . Opens a menu with sharing actions. |
| Show Less|  Collapse a list or screen area. (Also 'Show [n] less') |
| Show More|  Expand a list or screen area (Also 'Show [n] more') |
| Sign In  |  Log on to SAP Fiori. |
| Sign Out |  Log off SAP Fiori. |
| Submit   |  Submit to a workflow (for example, for manager approval). |

Additional Agreements 

| UI Text  |   Description |
|----------|:-------------:|
| Create and New |  Finalizing action: Create an object from scratch and return to the create screen to add another new object. |
| Save As        |  Triggering action: Save an copy of an existing object with any changes made. (Finalizing action: Save) |
| Create         |  Triggering action: Save an copy of an existing object with any changes made. (Finalizing action: Save) |
| Save and Next  |  Finalizing action: Use when editing a series of existing objects.|
| Finish         |  FinishTrigger the completion of a workflow or process where finishing the workflow closes the loop on the process. Other labels may be used when finalizing action kicks off a subsequent process. |

