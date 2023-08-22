# How to Propose a Session

Starting in 2023, Session Chairs will propose sessions as issues in a GitHub repo created for that year's TPAC.

To propose a session, create a new issue in that year's GitHub repo, following the session template instructions (see below for expected [session information](#session-info)). You can update your session description at any time, including after TPAC (e.g,. to include links to minutes). TPAC attendees can express support through emojis and use issue comments for discussion of the session.

We have adopted this approach so that Session Chairs can edit nearly all of their session description at any time. However, the following information will **not** be editable by session chairs and will only be editable by the meeting planners:

* Session room
* Session time slot 
* Track(s) the session is part of

The meeting planners anticipate using the data provided to generate additional views for meeting attendees, including:

* A W3C calendar of TPAC breakouts
* A grid view (likely integrated into the TPAC Web site).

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

# Preparation for the session
## Training
* Familiarize yourself with [participation policies](https://github.com/w3c/tpac-breakouts/wiki/Policies#participation).
* If you wish to record the session, review the [policy on recording sessions](https://github.com/w3c/tpac-breakouts/wiki/Policies#recording-sessions).
* [Making Events Accessible](https://www.w3.org/WAI/teach-advocate/accessible-presentations/): Checklist for meetings, conferences, training, and presentations that are remote/virtual, in-person, or hybrid
* [Making Audio and Video Media Accessible](https://www.w3.org/WAI/media/av/)
* [Meeting Facilitation Training](https://www.w3.org/events/happenings/2023/meeting-facilitation-training/)
* [Inclusive Facilitation Training](https://www.w3.org/2021/10/TPAC/demos/inclusive-facilitation.html)
* To encourage international participation / managing language barriers, please prepare to:
   * Summarize from time to time, check for understanding, clarify when necessary.
   * Takes notes in real time (e.g., on IRC) or use transcriptions (e.g., in Zoom)
   * Speak slowly and clearly, avoid idioms and jargon
   * Invite people to participate
* <a id="scribes">For scribes</a>:
   * [How to scribe at TPAC](https://bocoup.com/blog/how-to-scribe-at-tpac)
   * [Using IRC at W3C](https://www.w3.org/Project/IRC/)

## Remote Participation
* Do not share Zoom links publicly to avoid disruptions.

# Running the session
## At the beginning of the session
* Remind people of participation policies:
   * [Code of Ethics and Professional Conduct](https://www.w3.org/Consortium/cepc/)
   * [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)
* If recording the session, be sure to follow the [policy on recording sessions](https://github.com/w3c/tpac-breakouts/wiki/Policies#recording-sessions).
* Find a scribe (not required to be W3C staff)
   * The scribe should (but is not required to) take minutes in the IRC channel named in your session description.
   * The TPAC meeting planners intend to have scribe bots up and running at the start of your session. See [information for scribes](#scribes).
   * Record names of participants (e.g., by having them "sign in" on IRC: present+ name_surname)
* When opening the meeting, provide context:
   * What is the nature of your session (presentation or discussion or other)?
   * What are your goals?
   * What minimal background must people know in order to follow the discussion?
## At the end of the session
* Discuss a summary before the discussion ends
   * Main points of discussion, consensus, or disagreement?
   * What are the next steps (possibly none)?
   * Who is responsible for carrying them out? (Could be a person from the session, or a group where work is ongoing, a new community group, the staff, etc.)
* Save the minutes ("rrsagent, make minutes"). If your session is public, the minutes will be public. If your session is not public, the minutes will be W3C Member-only.

# After the session

* The meeting planners will add a link to IRC minutes after the session (unless you beat us to it). If you did not in reality use IRC for minutes, please replace the link we provide with the correct link.
* Use issue comments to provide a meeting summary and next steps (e.g., where discussion continues)

Please also see [policies about session deliverables](https://github.com/w3c/tpac-breakouts/wiki/Policies#session-deliverables).

# FAQ

## Issue labels suggest there is a problem. Do I have to take action?

No. These labels are for the meeting planners. They will reach out to you if they have any questions. (In the future we may change the implementation of hints for meeting planners to avoid labels that are causing confusion.)

## When should I close my session issue? 

Never, unless you wish to withdraw your session proposal.

## Why does each TPAC have its own GitHub repo?

We expect time slots, room names, and track labels to change each year.