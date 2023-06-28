# How to Propose a Session

Starting in 2023, Session Chairs will propose sessions as issues in a GitHub repo created for that year's TPAC.

To propose a session, create a new issue in that year's GitHub repo, following the session template instructions (see below for expected [session information](#session-info)). You can update your session description at any time, including after TPAC (e.g,. to include links to minutes). TPAC attendees can use issue comments for discussion of the session.

We have adopted this approach so that Session Chairs can edit nearly all of their session description at any time. However, the following information will **not** be editable by session chairs and will only be editable by the meeting planners:

* Session room
* Session time slot 
* Track(s) the session is part of

The meeting planners anticipate using the data provided to generate additional views for meeting attendees, including:

* A W3C calendar of TPAC breakouts
* A grid view (likely integrated into the TPAC Web site).

**FAQ**: When should I close my session issue? The answer is "never" unless you wish to withdraw your session proposal.

## <a id="session-info">Session Information</a>

The template will guide Chairs to provide the following information:

* Session details
  * Title
  * Description. Please use simple markdown (inline formatting, no headings). **Note**: Please ensure that the session is [in scope for a TPAC breakout](https://github.com/w3c/tpac-breakouts/wiki/Policies#session-scope).
  * Goal for the session.
  * Chairs. The person proposing the session is assumed to be a Chair. For any other chairs, provide their GitHub identities.
  * IRC channel
  * Whether the session is open to public participation (the default expectation).
* Session preferences
  * 60- or 30-minute slot
  * Any scheduling constraints (e.g., required time of day or time slot to avoid; sessions not to schedule at same time)
  * Estimated number of attendees
* Meeting materials 
  * Links for agenda, slides, etc.
  * Link to minutes

### How we use GitHub labels

Once you create a session description, you may see a number of GitHub labels attached to your issue. These are for use by the meeting planners and are not settable by TPAC participants.

The meeting planners use these GitHub labels as follows:

* The "Session" label simply means this is a TPAC breakout session (as opposed to a real "issue").
* We use labels to assign sessions to one or more tracks (established by the meeting planners).
* We have tools to validate session data and detect scheduling conflicts. These tools generate errors and warnings that are reflected in labels.

## How to Update a Session

A template form is available at issue creation time. For subsequent updates, please use comments on the issue and
avoid editing the markdown directly except to add links. For example:
   * To give more information about the session
   * To add a link to the agenda

Please:

* Do not break the formatting of the issue established by the template.
* Do not add Zoom information to your session description. Zoom information for breakout rooms is managed by the meeting planners and will be available via the TPAC breakout calendar.

## How to Withdraw a Session

If, at any time prior to the day of breakouts, the Chair wishes to retract their session, they simply close the issue (optionally leaving rationale in the issue discussion).

# How the Session Information is Used

* We use the information available in each session description to generate entries in a TPAC calendar. 
* In addition, the information will be used to generate a grid view of the sessions.

# Preparation for the session
## Training
* Familiarize yourself with [participation policies](https://github.com/w3c/tpac-breakouts/wiki/Policies#participation).
* [Inclusive Facilitation Training](https://www.w3.org/2021/10/TPAC/demos/inclusive-facilitation.html)
* To encourage international participation / managing language barriers, please prepare to:
   * Summarize from time to time, check for understanding, clarify when necessary.
   * Takes notes in real time (e.g., on IRC) or use transcriptions (e.g., in Zoom)
   * Speak slowly and clearly, avoid idioms and jargon
   * Invite people to participate
* For scribes:
   * [How to scribe at TPAC](https://bocoup.com/blog/how-to-scribe-at-tpac)
   * [Using IRC at W3C](https://www.w3.org/Project/IRC/)

## Remote Participation
* Do not share Zoom links publicly to avoid disruptions.


# Running the session
## At the beginning of the session
* Remind people of participation policies:
   * [Code of Ethics and Professional Conduct](https://www.w3.org/Consortium/cepc/)
   * [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)
* Give context
   * What is the nature of your session (presentation or discussion or other)?
   * What are your goals?
   * What minimal background must people know in order to follow the discussion?
* Find a scribe (not required to be W3C staff)
   * The scribe should (but is not required to) take minutes in the IRC channel named in your session description.
   * The TPAC meeting planners intend to have scribe bots up and running at the start of your session. See [RRSAgent instructions](http://www.w3.org/2002/03/RRSAgent) for more.
   * Record names of participants (e.g., by having them "sign in" on IRC: present+ name_surname)
## At the end of the session
* End 5 minutes before the following session.
   * that allows for travel time to the next session.
* Discuss a summary before the discussion ends
   * Create public minutes (e.g., in IRC "rrsagent, make logs public" and at the end of the session "rssagent, make minutes"); or you can add a summary directly as part of your session proposal. 
      * Notes: your minutes will be linked roughly every hour in the breakout session grid.
   * It is preferable that others beyond the W3C staff have editing privileges for the meeting record.
   * What to cover:
      * Main points of discussion, consensus, or disagreement?
      * What are the next steps (possibly none)?
      * Who is responsible for carrying them out? (Could be a person from the session, or a group where work is ongoing, a new community group, the staff, etc.)

# After the session

Please use issue comments for links to materials and information, such as:
   * Minutes
   * Slides
   * Where conversation about the topic will continue

@@TODO: structure this information and provide documentation or an example for how to edit.

Please also see [policies about session deliverables](https://github.com/w3c/tpac-breakouts/wiki/Policies#session-deliverables).

# FAQ

## Why does each TPAC have its own GitHub repo?

We expect time slots, room names, and track labels to change each year.