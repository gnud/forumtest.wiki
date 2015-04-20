Each post will have this button, clicking the button will open a popup with vertical panel, one at the top containing the original post, which will have checkboxes on the left and button to push the selection in the reply form (or drag and drop), at the bottom the **reply editor**, will contain those selected lines, normal text operation can be done around the lines (where the lines can be only edited with annotations (strike down, underline, bold, italic, change text color, color markings), where a button that says show original will toggle the view between annotated and plain (button position will be at some corner of the quote box).

Each of these panels will have text search which filters the text to find stuff quicker.

In view mode, that is when the post is already published, clicking the **Reply Excerpt** block will show toolbar containing:
* Show full post - popup that displays the post, where there will be side panel allowing the user to choose between revisions, **Reply Excerpt** saved revision number will be shown in different color.
* Switch to annotation mode - quick inline mode to annotate the quote box (saves time to open the full editor)
* Remove (for Topic owner only)
* Report post - as spam

Reply data will be saved as:
1. #t-#p-1
 - t- means current topic
2. #t-2#p-1
 - t-2 means topic with id of 2
p-1 means post id

Questions:

1. What happens when the whole original post is deleted ?
 - Only the current revision is left.
 - The post will not be visible in the original topic.
 - The quote box will be the same as it was before post deletion.
 - Open full post will display the current revision, showing no other revision.
2. A central administration button for space saving, which can make posts with given date range to remove other data than the quoted text.
 - This requires to list all the rows (documents) using that post, and then find which lines are unused.
 - This can be done in two steps:
  a). Calculation step, showing how much space will free.
  b) The actual removal, where the results of the calculation will be saved, so no recalculation is needed before launching the cleaner.
 - For a cleaned quote, there will be no display full topic button.

3. Alternative to the cleanup may be an option that replaces all the post id's to archive id's, where maintainer bot will weekly archive posts older than x months to another db partition (needs here research how NOSQL handles partitioning and whether is good idea).