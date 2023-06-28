# Topics

* Before TPAC
  * Define Policies (deadlines, late proposal policy, hybrid, public, no zoom links made public to avoid zoom-bombing, registration policy, fee policy)
  * Reach out to last year's session planners to gather any additional feedback.
  * Gather sessions
  * Train session organizers (chairing, tools, accessibility)
  * Strategy Team (or CG) should work so that hot topics are surfaced at TPAC.
  * Create the GitHub repo for this year's TPAC.
  * Create the W3C Calendar for this year's TPAC.
* Close to TPAC:
  * Schedule sessions (rooms and sizes, slot lengths, tagging for themes, timing constraints, avoiding conflicts, mergers, ...)
* During TPAC:
  * Last-minute management of sessions (scheduling or room changes)
  * Help those running sessions (IRC or other, minutes)
  * Strategy Team (or CG) should be aware of breakouts and attend critical ones.
* After TPAC:
  * Communicate (feedback, gather minutes, "next steps" as GitHub discussion)
  * Strategy Team (or CG) should review breakouts
* Throughout:
  * Collaborate with meeting planners (space, communications)
  * Maintain tools (IRC bots, calendar)

# Calendar and Communications

* For sample calendar, see [TPAC 2023 calendar](https://github.com/w3c/tpac2023-breakouts/wiki/Meeting-Planner-Resources#calendar)
* For sample communications, see [TPAC 2023 communications](https://github.com/w3c/tpac2023-breakouts/wiki/Meeting-Planner-Resources#communications)

# Setting up the Breakouts Repo 

Based on our experience with [TPAC 2023 breakouts](https://github.com/w3c/tpac2023-breakouts/).

* Name: w3c/tpacYYYY-breakouts
* We started in Private mode to experiment

## Project

* We created a Project (global to W3C namespace), named "TPAC YYYY breakout sessions"
* Use the short description for important metadata about the meeting (for integration with the W3C calendar). Example metadata described in the code: meeting identifier (get this from Systems Team for a given meeting), date of the breakout sessions, timezone. See code for the up-to-date list of metadata.
* Status field settings
  * Delete the default status views (todo, in progress, done)
  * Create two new fields: room (type: single select), slot (type: single select)
  * Populate the field options with values (room names, time slots).
  * After saving an option, edit it to change label color. In the description of rooms, use the
    description field to provide the capacity (e.g., "Capacity: 30").

## Views

* Rename the default view "By view". 
  * Under "Board" set "Column by" to be Room. Sort by slot.
  * Make "Labels" a visible field; unselect "Room"
* Create a "By slot" view
  * Under "Board" set "Column by" to be Slot. Sort by Room.
  * Make "Labels" a visible field; select "Room" and "Labels"
* Create a "Flat list" view
  * Adjust column headings to show Title, Room, Slot, Labels
* Be sure to Save views  

### Using views to organize sessions

Due to GitHub:

* In the Room view, you can move sessions from room to room, but you cannot reorder the slot times.
* In the Slot view, you can move sessions from slot to slot, but you cannot change the room.

## Labels

Create labels in the repo (not the Project)

* Session. This is used to distinguish session proposals from any other issues people may raise in this repo. The Session label is added via the template.
* For tracks. Create a series of labels with this syntax: "track: <name>". 
* For data validation. Create a series of labels with this syntax: "error: <format>". This allows jobs to validate the data and to label fields that need attention.
* For preference validation. Create a series of labels with this syntax: "warning: <format>". This allows jobs to determine whether there are preferences (e.g., session slot preference) that are not respected in the data.
* Set label colors:
  * Tracks: Blue
  * Errors: Red
  * Warnings: Yellow

## Issue template