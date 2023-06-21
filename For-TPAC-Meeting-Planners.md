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

# Calendar

* At least one month before TPAC
  * [Call for TPAC Breakouts](#Call-for-TPAC-Breakouts)
* 10 days before TPAC starts
  * Deadline for submitting initial list of proposals.
* 1 week before TPAC starts
  * Assign initial list to a grid and add to calendar.
* 6 days before TPAC starts
  * [Draft breakout schedule available](#Draft-breakout-schedule-available)
* First day of TPAC (Monday)
  * [Stable breakout schedule available](#Stable-breakout-schedule-available)
* Day of Breakouts
* After TPAC:
  * [Post-TPAC thank you and request for minutes](#Post-TPAC-thank-you-and-request-for-minutes)

Note: the templates below should be made more specific with links to TPAC pages or instructions about how session chairs can record information (depending on tools).

# Email/Communications templates

## Call for TPAC Breakouts
**Date**: One month before TPAC<br/>
**Subject**: Call for TPAC YYYY Breakout sessions<br/>
**To**: chairs@w3.org

See [2022 call for breakouts](https://lists.w3.org/Archives/Member/chairs/2022JulSep/0055.html)


## Draft breakout schedule available
**Subject**: Initial schedule for W3C TPAC breakout sessions<br/>
**To**: TPAC registrants registered to attend in person

Dear TPAC participants,

I'm pleased to announce an initial schedule for TPAC breakout sessions:<br/>
 &lt;URL&gt;

This schedule may still evolve per:<br/>
 https://github.com/w3c/tpac-breakouts/wiki/Policies#scheduling-and-and-room-assignments

With your W3C account, you can subscribe to sessions of interest in the W3C calendar. You will receive notifications of any scheduling or room changes. To subscribe to sessions of interest, see:<br/>
 &lt;URL&gt;

## Stable breakout schedule available
**Subject**: Getting ready for W3C TPAC breakouts next week<br/>
**To**: Session chairs

Dear TPAC Breakout Chairs,

First, thank you for proposing a session at this year's TPAC! I'm pleased to announce a stable schedule for sessions on Wednesday:<br/>
&lt;URL&gt;

We've endeavored to accommodate timing requests and to avoid conflicts; for more information, see:<br/>
 https://github.com/w3c/tpac-breakouts/wiki/Policies#scheduling-and-and-room-assignments

Anyone who wishes to subscribe to your session to receive notice of scheduling/room changes may do so in the W3C calendar:<br/>
&lt;URL&gt;

The sessions are also available on the TPAC web site:<br/>
&lt;URL&gt;

Please review that your session is correctly represented and that the proposed time will work for you. If not, please let us know.
Please be mindful that there are only limited adjustments that can be made given the time and space constraints.

PREPARATION

To help you prepare for your session, please see our training materials and good practice documentation:<br/>
https://github.com/w3c/tpac-breakouts/wiki/Good-Practices-for-Session-Chairs

If none of the proposers in your session will be physically present, please let me know to ensure someone local will be available to help with the logistics for the local participants.

If or when you have materials (e.g., slides) that can be linked from your session, please let me know so that I update your session entry accordingly.

DURING THE MEETING

Given the hybrid nature of the event, we strongly encourage you to make use of the IRC channel that is document in the entry for your session to make sure all participants are aligned within a single system. You're encouraged to use IRC for minutes taking, but if you aren't, please make sure to share the minutes of your session afterwards. For guidance on scribing, see:<br/>
https://github.com/w3c/tpac-breakouts/wiki/Good-Practices-for-Session-Chairs#training

I'll follow up with you after TPAC regarding minutes and next steps. 

Thanks again for leading a session!

## Post-TPAC thank you and request for minutes 
**Subject**: TPAC breakouts follow-up<br/>
**To**: Session chairs

Dear TPAC Breakout Chairs,

Thank you for recently running a TPAC breakout session! We would like to make it easy for the
people who participated in your breakout and the broader W3C community to find out how it went.
To that end:

* Please update your session description on GitHub with links to any minutes, notes, slides, or other materials. Alternatively, you can send them to me and I will update your session.

* If interest parties would like to follow up after your discussion, where should we direct them? You can update your session description with information in the field labeled "For follow-up:"

Thank you!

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