## Introduction
The UX tests were conducted using the protocol described in the _“User Experience tests: How to”_ page of this wiki. We included a variety of users to gather multiple perspectives on possible UI improvements and to observe how users naturally interact with the app. The following sections describe the testing results and the conclusions drawn from these sessions.

## Logs
Only age and gender are included to help identify potential demographic patterns.

**User 1 (21,F)**: 
- Registering was very smooth no issues at all. 
- When changing username in account page didn't understand that the small check had to be pressed for the new username to be saved &#8594; said it wasn't visible enough/didn't draw sufficient attention. 
- The rest of the tasks were done without issue and seamlessly.
- **Overall**: Positive experience; minor visibility issue with the save action.

**User 2 (20,M)**: 
- No issue with any of the tasks apart from adding an item. 
- Didn't understand what fields were necessary or not, some had to be filled in for the item to be validated but not all.
- **Overall**: Smooth navigation; unclear form validation feedback.

**User 3 (15,F)**: 
- No issue registering just remarked that the location was a little clunky but that is something we are currenlty working to fix. Follow request was easily done. 
- When adding an item, forgot to to it the first time and then had to be told to correct this &#8594; had to redo. When adding the item found the categoriy parameter of the item a bit confusing in its mechanic and what exactly it was. 
- Notifications tab was a bit hard to locate which could indicate poor visibility.
- **Overall**: Mostly positive, but revealed discoverability and clarity issues.

**User 4 (52,F)**: 
- Found the date format in MM/DD/YYYY a bit confusing. 
- When editing username found it weird that pressing enter doesn't validate the new name. 
- When adding an item also found the category parameter not very clear. 
- The keyboard isn't cleared when swiping down whcih felt unintuitive. 
- Didn't notice bell icon for notifications at all. 
- **Overall**: Moderate usability with several small friction points.

**User 5 (19, M)**: ...


## Conclusions 

The main changes we decided to do after these tests were the following : 
- Change date format when registering to DD/MM/YYYY to better align with most users' habits.
- Change notifications icon visibility by modifying its color and/or size :white_check_mark:.
- Change the layout or color of the post and add items buttons when user has not yet added an item :white_check_mark:. 
- Change category parameter to be a dropdown menu where the user just picks out an option from a list (no typing) :white_check_mark:.
- Change the optional fields when adding an item to be distinct from mandatory ones :white_check_mark:.
- Pressing enter when changing a field in Account now saves the change :white_check_mark:.
- Instead of having "Next" text before posting change it to "Add items" to draw attention to that activity :white_check_mark:.


