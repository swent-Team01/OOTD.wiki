## Introduction
The UX tests were conducted using the protocol described in the _"User Experience tests: How to"_ page of this wiki. We attempted to use a variety of users to get multiple perpectives of what could be improved/modified for the UI mainly but also how to the user interacts with the app. The following sections describe the testing results and the conclusions drawn from said results.

## Logs
We give only the ages and gender of the testers to see if we could extract any patterns from this data.

**User 1 (21,F)**: Registering was very smooth no issues at all. When changing username in account page didn't understand that the small check had to be pressed for the new username to be saved &#8594; said it wasn't visible enough/didn't draw sufficient attention. The rest of the tasks were done without issue and seamlessly.

**User 1 (20,M)**: No issue with any of the tasks apart from adding an item. Didn't understand what fields were necessary or not, some had to be filled in for the item to be validated but not all.

**User 1 (15,F)**: No issue registering just remarked that the location was a little clunky but that is something we are currenlty working to fix. Follow request was easily done. When adding an item, forgot to to it the first time and then had to be told to correct this &#8594; had to redo. When adding the item found the categoriy parameter of the item a bit confusing in its mechanic and what exactly it was. Notifications tab was a bit hard to locate which could indicate poor visibility.

**User 1 (52,F)**: Found the date format in MM/DD/YYYY a bit confusing. When editing username found it weird that pressing enter doesn't validate the new name. When adding an item also found the category parameter not very clear. The keyboard isn't cleared when swiping down whcih felt unintuitive. Didn't notice bell icon for notifications at all.


## Conclusions 

The main changes we decided to do after these tests were the following : 
- Change date format when registering to DD/MM/YYYY to better align with most users' habits.
- Change notifications icon visibility by modifying its color and size
- Change the layout of the post and add items buttons when user has not yet added an item. 
- Change cateogry parameter to be a dropdown menu where the user just picks out an option from a list (no typing).
- Change the optional fields when adding an item to be dashed.
- Pressing enter when changing a field in Account now saves the change.


