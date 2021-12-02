**Part 4 -- Final Checkpoint**

* US 01.02.01: _"As a doer, I want a habit to have a plan for what days of the week it should regularly occur."_
  * Created the repeat frequency attribute on the Firebase habit documents.
  * Repeat frequency can be set (by days), and number of recurrences for each habit can also be set.

* US 01.04.01: _"As a doer, I want to edit the details of a habit of mine."_
  * User can edit every details (title, reason, repeat frequency, date, etc.) associated with each habit.

* US 01.07.01: _"As a doer, I want to see what habits I need to do today."_
  * Habits that need to be completed today will be shown in "today" tab of the main menu
  * Once habit is checked off from the "today" tab, corresponding habit event will be generated in "event" tab.
  * Un-checking the habit from "today" tab will remove the generated habit event from "event" tab.
  * Depending on the repeat frequency of a habit (US 01.02.01), same habit can recur on specific day of the week.

* US 01.09.01: _"As a doer, I want for each habit on the list, a visual indicator to show how closely I am following its plan over time."_
  * User may set habit to repeat weekly during add habit or edit habit activity.
  * The progress of habit is shown as number of completed habits / total number of repeat set by user.

* US 02.03.01: _"As a doer, I want a habit event to have an optional photograph to record what happened."_
  * Photo can now be saved on the habit event.

* US 02.03.02: _"As a doer, I want the photograph for a habit event to be taken with the camera within the app."_
  * Using the camera button on the edit habit event dialog will bring up a camera, which user can use to take a photograph.

* US 02.05.01: _"As a doer, I want to edit the details of a habit event of mine."_
  * User can edit the comment (up to 20 characters limit), photo, and location of the habit event.

* US 03.01.01: _"As a doer, I want to be uniquely identifiable in the system."_
  * Each user is stored separately in the Firebase database.
  * Habits, and habit events are tied to each user.

* US 05.01.01: _"As a doer, I want to ask another doer to follow all their public habits."_
  * Using the "Send Request" menu in side tab, user can send follow request to another user using their email address.

* US 05.02.01: _"As a doer, I want to grant or deny another doer permission to follow all my public habits."_
  * Using the "Following Request" menu in side tab, a user can grant them or deny any pending follow request.
  * Followers of the user can be identified from the "Follow You" menu in side tab.

* US 05.03.01: _"As a doer, I want to view the public habits and visual indicators of the other doers I am granted to follow."_
  * Using the "You Follow" menu in side tab, a user can see who they are following, and by clicking on that user's name, see their public habits.
  * Visual indicator work similarly to US 01.09.01, where progress is calculated by numbers of habit completed / numbers of total repeat set by user.

* US 06.01.01: _"As a doer, I want a habit event to have an optional location to record where it happened."_
  * Location functionality has been implemented. User can now mark a location and save it to the habit event.

* US 06.01.02: _"As a doer, I want the location for a habit event to be specified using a map within the app, with the current phone position as the default location."_
  * When no previous coordinate is available, user's device location is used as the default coordinate of the map and the marker.

***

**Part 3 -- Half-way Checkpoint**

* US 01.01.01: _"As a doer, I want to add a habit, giving it a brief title, reason, date to start, and whether it is public or private."_
  * Created Habit object.

* US 01.03.01: "As a doer, I want to view a given habit and its details."
  * Detail of each habit object, including reason, date, repeat, can be seen.

* US 01.05.01: "As a doer, I want to delete a habit of mine, and any corresponding habit events."
  * Habit can now be deleted.
  * **[UPDATE]** Once a habit is deleted, all event generated from that habit will also be deleted.

* US 01.06.01: _"As a doer, I want a habit title to be up to 20 characters and habit reason to be up to 30 characters."_
  * Char limit for habit title and habit reason implemented.

* US 01.08.01: _"As a doer, I want to see a list of all my habits."_
  * Habits are saved on the list, visible on the main menu of the app.

* US 02.01.01: _"As a doer, I want to denote a habit event when I have done a habit as planned."_
  * Created object for the Habit Events.
  * Still need to implement functionalities for camera and map.
  * **[UPDATE]** Map & Photo functionality has been implemented.

* US 02.02.01: _"As a doer, I want a habit event to have an optional comment of up to 20 characters."_
  * Habit event contains Optional comments, with 20 character limit.
  * However, with Edit fragment function not implemented, no way to set it yet.
  * **[UPDATE]** Edit habit fragment has been implemented.

* US 02.04.01: _"As a doer, I want to view a given habit event and all its available details."_
  * Habit event's detail, including some details of the habit itself where event was made from, can be seen.
  * Still need to implement photograph and map function for the habit event details.
  * **[UPDATE]** Map & Photo functionality has been implemented.

* US 02.06.01: _"As a doer, I want to delete a habit event of mine."_
  * Habit event object can now be deleted.