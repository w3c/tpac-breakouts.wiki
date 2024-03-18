# Topics

* Early Prep
  * Define/Refine [policies](Policies) (deadlines, late proposal policy, hybrid, public, no zoom links made public to avoid zoom-bombing, registration policy, fee policy)
  * Find volunteers to be session buddies for first time chairs (possibly starting from last year's pool of chairs).
  * Work with the systems team to create a breakout sessions in W3C Calendar for this year's TPAC (should appear under `https://www.w3.org/calendar/tpacYYYY/breakout-sessions/` with `YYYY` the current year)
  * [Create the GitHub repo and project](#setting-up-the-breakouts-repo-and-project) for this year's TPAC.
* Three months before TPAC:
  * Gather sessions
  * Train session organizers (chairing, tools, accessibility)
  * Strategy Team (or CG) should work so that hot topics are surfaced at TPAC.
* Close to TPAC:
  * Schedule sessions (rooms and sizes, slot lengths, tagging for themes, timing constraints, avoiding conflicts, mergers, ...)
  * Socialize breakouts to reach full w3c community (slack events channel? social media?)
  * Socialize draft schedule with staff to perceive any conflicts; ask them to sign up for sessions.
* During TPAC:
  * Last-minute management of sessions (scheduling or room changes)
  * Help those running sessions (IRC or other, minutes)
  * Strategy Team (or CG) should be aware of breakouts and attend critical ones.
* After TPAC:
  * Communicate (get feedback, gather minutes, "next steps" as GitHub discussion)
  * Strategy Team (or CG) should review breakouts
  * [Publish any recordings](https://github.com/w3c/tpac-breakouts/wiki/How-to-publish-recordings-of-breakout-sessions)
* Throughout:
  * Collaborate with meeting planners (space, communications)
  * Maintain tools (IRC bots, calendar)

# Calendar and Communications

* For sample calendar, see [TPAC 2023 meeting planners calendar](https://github.com/w3c/tpac2023-breakouts/wiki/Meeting-Planner-Resources#calendar)
* For sample communications, see [TPAC 2023 communications](https://github.com/w3c/tpac2023-breakouts/wiki/Meeting-Planner-Resources#communications)


# Setting up the Breakouts Repo and Project

Based on our experience with [TPAC 2023 breakouts](https://github.com/w3c/tpac2023-breakouts/).

The general idea is to create a dedicated GitHub repository and a project for this year's TPAC. The GitHub repository serves multiple purposes:

1. Gather breakout session proposals and encourage discussions on them. This is for everyone.
2. Validate breakout session proposals (topics, description format, constraints, preferences). This is for meeting planners.
3. Host automated and semi-automated jobs to validate session proposals, suggest a grid, fill out the breakout sessions W3C calendar, setup IRC bots, etc. This is also for meeting planners.

Through the project, meeting planners can assign breakout rooms and slots to session proposals, and visualize the resulting grid.

Follow these steps to set things up.

## Create the breakouts repo

Naming suggestion: `w3c/tpacYYYY-breakouts` with `YYYY` the current year.

Give [W3C TPAC Breakout sessions bot (**@tpac-breakout-bot**)](https://github.com/tpac-breakout-bot) write access to the repository.

## Create the project

* Create the project
  * Go to the [list of W3C projects](https://github.com/orgs/w3c/projects/)
  * Click on the "New project" button
  * Set `TPAC YYYY breakout sessions` as project name with `YYYY` the current year. Type of project does not matter much. "Table" project is fine.
* Adjust project settings
  * Go to the project's settings through the hamburger menu icon on the right.
  * Edit the project's short description. It must contain: `meeting: TPAC YYYY, date: YYYY-MM-DD, timezone: [timezone], calendar: [calendar]`, with `YYYY` the current year, `YYYY-MM-DD` the date when breakout sessions will take place, `[timezone]` TPAC's timezone, e.g., `Europe/Madrid` or `America/Los_Angeles`, and `[calendar]` the calendar entry status to use (one of `no`, `draft`, `tentative` or `confirmed`). This information is used by tools to manage the W3C calendar.
  * Make the project public through the "Danger zone".
  * Under "Manage access", give [**@tpac-breakout-bot**](https://github.com/tpac-breakout-bot) write access to the project.
  * Add a new `Room` field through the "+ New field" button, field type "Single select". List TPAC breakout room names as options with their capacity in parentheses, e.g., `Salon Ecija (30)`. The list of rooms can be provided or adjusted later on. For obvious reasons, rooms must be known before attempting to create a grid.
  * Add a new `Slot` field through the "+ New field" button, field type "Single select". List TPAC breakout session slots as options, following the format `HH:mm - HH:mm`, e.g., `11:00 - 12:00`. Duration of the slot will be computed automatically. The list of slots can also be provided or adjusted later on. As for rooms, slots must be known before attempting to create a grid.
  * Add a new `Error` field through the "+ New field" button, field type "Text".
  * Add a new `Warning` field through the "+ New field" button, field type "Text".
  * Add a new `Check` field through the "+ New field" button, field type "Text".
  * Add a new `Note` field through the "+ New field" button, field type "Text".
* Create views:
  * Rename the default view `By room`
    * Make sure layout is "Board"
    * Under "Configuration", set "Column by" to be `Room`. Sort by `Slot`
    * Make `Labels` a visible field; unselect `Room`
  * Create a `By slot` view
    * Make sure layout is "Board"
    * Under "Configuration", set "Column by" to be `Slot`. Sort by `Room`
    * Make `Labels` a visible field; select `Room` and `Labels`
  * Create a `Flat list` view
    * Make sure layout is "Table"
    * Adjust column headings to show `Title`, `Room`, `Slot`, `Labels`, `Error`, `Warning`, `Check`, `Note`
  * Note that you may use "Duplicate view" to speed up the creation of the last views a bit
  * Create an `Errors` view
    * Make sure layout is "Table"
    * Under "Configuration", set "Group by" to be "Error"
    * Adjust column headings to show `Title`, `Room`, `Slot`, `Labels`, `Error`, `Warning`, `Check`
  * Create a `Warnings` view
    * Make sure layout is "Table"
    * Under "Configuration", set "Group by" to be "Warning"
    * Adjust column headings to show `Title`, `Room`, `Slot`, `Labels`, `Error`, `Warning`, `Check`
  * Create a `Checks` view
    * Make sure layout is "Table"
    * Under "Configuration", set "Group by" to be "Check"
    * Adjust column headings to show `Title`, `Room`, `Slot`, `Labels`, `Error`, `Warning`, `Check`
  * Create a `Notes` view
    * Make sure layout is "Table"
    * Adjust column headings to show `Title`, `Room`, `Slot`, `Labels`, `Error`, `Warning`, `Check`, `Notes`
    * Fields: Title, Note, Warning
    * Under "Configuration", set "Sort by" to be "Note"

  * Be sure to Save views as you create them
 
### Using views to organize sessions

Due to GitHub:

* In the Room view, you can move sessions from room to room, but you cannot reorder the slot times.
* In the Slot view, you can move sessions from slot to slot, but you cannot change the room.

### Other notes on the project

* While the project will de facto be tied to the repository, projects are at the organizational level on GitHub.
* The project's `Status` field serves no purpose but it cannot be removed (you may still remove the options it contains)

## Copy the code to the repo

Latest version of the code should be in past year's repository. Get it from there. You should typically end up with the following structure:

* `.github`
  * `ISSUE_TEMPLATE`
    * `session.yml`
  * `workflows`
    * a bunch of `.yml` files
* `.gitignore`
* `README.md`
* `package-lock.json`
* `package.json`

Adjust the contents of the `README.md` file to match the event.

Adjust the contents of the issue template (the `session.yml` file) to match the event, but please note that substantive changes to the issue template probably require also adjusting underlying tools.

Note: Tools are shared among breakout year repos, and the source is in the tpac-breakouts repository.

## Associate project to repo

* Under the Projects tab, associate the repo to the project

## Copy wiki pages

Given the small number of wiki pages, we just copied last year's pages to this year's wiki. The resources of interest are:

* Breakout time slots
* Meeting planner resources, including a calendar for breakout-related activities and drafts of communications to the community.

## Setup action secrets and variables, labels

For both Secrets and Actions:

* Go to the repo "Settings"
* Under "Secrets and Variables", click on "Actions"

### Secrets tab

* Ask François ([**@tidoust**](https://github.com/tidoust)) to create a new repository secret named `GRAPHQL_TOKEN`, set to a valid [Personal Access Token (classic version)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic) with `repo` (`public_repo` is enough if repository is public, not if the repository is private) and `project` scopes, created on the [**@tpac-breakout-bot**](https://github.com/tpac-breakout-bot) account. This secret is used to retrieve information from GitHub and update information on GitHub. Most jobs will fail to run without that secret.
* Unless you prefer to run the tool that uploads breakout sessions info to the W3C calendar locally, create a new repository secret named `W3C_PASSWORD`, set to the W3C team password of the person, identified by the `W3C_LOGIN` variable defined below, on behalf of which the calendar entries will be edited. This step can be done at a later time, once you start integrating with the W3C calendar.

**Note:** We recommend attaching the Personal Access Token to [**@tpac-breakout-bot**](https://github.com/tpac-breakout-bot), and not to your own GitHub user account, so that it is clear to session proposers that validation operations get done by a bot, and are not the result of some manual processing. The [**@tpac-breakout-bot**](https://github.com/tpac-breakout-bot) account is currently managed by François ([**@tidoust**](https://github.com/tidoust)).

### Variables tab

* Create a new repository variable named `PROJECT_NUMBER` set to the number of the project you created. That number appears in the URL of the project's pages, e.g., `https://github.com/orgs/w3c/projects/xx`
* (Optional) Create a new repository variable named `PROJECT_OWNER` set to the name of the repository owner. Default value if this variable is not defined is `w3c` which should be what you need.
* Create a new repository variable named `CHAIR_W3CID` initially set to `{}`. That variable is to contain the mapping between GitHub identities or names of sessions chairs and their W3C IDs, when that mapping cannot be determined automatically, typically because the person did not associate their W3C account with their GitHub identity.
* Create a new repository variable named `ROOM_ZOOM` initially set to `{}`. That variable is to contain the mapping between room names and Zoom meeting coordinates. Zoom coordinates can either be a URL, or an object with `url`, `id` and `passcode` properties.
* Unless you prefer to run the tool that uploads breakout sessions info to the W3C calendar locally, create a new repository variable named `W3C_LOGIN` set to the W3C login of the person on behalf of which the calendar entries will be edited, e.g., `fd`. The `W3C_PASSWORD` secret must be set to the W3C password of the person identified by the `W3C_LOGIN` variable.

### Initialize labels

The person who sets up the secrets and variables also needs to set up the labels.

* Make sure that the `GRAPHQL_TOKEN` is set (see above)
* Go the repo's "Actions" tab
* Select the "Initialize labels" job
* Run the job (on the `main` branch) through the "Run workflow" menu to setup the list of labels in the repo used to flag issues as session proposals.

For info, the project only needs a `session` label, which is used to distinguish session proposals from any other issues people may raise in the repo. The `session` label is added via the template. You may create labels to manage tracks. These labels must start with `track: `, e.g., `track: media`. There must be a space between the ":" and the track name.

# Session validation

The description of a breakout session needs to follow a specific structure so that code can parse it. This structure is more or less enforced by the issue template, but nothing prevents proposers from further editing the issue description afterwards, and experience shows that they will do that. Proposers may also set a number of constraints (room capacity, sessions that would conflict with this one, instructions for meeting planners, etc.).

Jobs validate sessions and report errors, warnings and things to check. These reports are stored using the "Error", "Warning" and "Check" custom project fields, allowing meeting organizers to track what needs fixing. Possible values are described below.

You may use the "Note" custom project field to store meeting planner notes on the session.

## Errors

* **chair conflict**: Session scheduled at the same time as another session with an overlapping chair. Pick up another slot.
* **chairs**: Cannot retrieve the W3C account of a session chair. Adjust the `CHAIR_W3CID` variable accordingly.
* **conflict**: One of the issues listed as a conflicting session is not a breakout session proposal. Drop it from the list.
* **format**: Jobs cannot parse the issue due to some formatting issue. Fix the session description.
* **irc**: IRC channel conflicts with another session scheduled in the same time slot. Use different IRC channels.
* **scheduling**: Session scheduled in the same room and at the same time as another session. Pick up another slot or another room.

## Warnings

* **capacity**: Session room is smaller than requested capacity. Pick up another room if possible.
* **conflict**: Session scheduled at the same time as another session identified as conflicting. Pick up another slot if possible.
* **duration**: Session scheduled during a 30mn slot but 60mn was preferred. Pick up another slot if possible.
* **minutes**: No link to the minutes whereas session is past. Check with session chairs.
* **minutes origin**: Minutes are not stored on `www.w3.org` or `lists.w3.org`. Publish minutes on W3C's web site.
* **track**: Session scheduled at the same time as another session in the same track. Pick up another slot if possible.

Some warnings cannot be fixed: a session may have no minutes, there may be too many sessions in a track to avoid scheduling conflicts, there may be no room left to meet the requested capacity, etc. To tell the validation logic to stop reporting a warning, add a `-warning:[value]` instruction to the "Note" custom project field. For instance, to drop the "minutes" warning, add `-warning:minutes` to the "Note" field.

## Checks

* **instructions**: Proposal has instructions for meeting planners. Check and remove flag once addressed.
* **irc channel**: IRC channel name was generated from the title. Check and remove flag once addressed.

# Plenary meetings

To enable plenary meetings at the event (larger and broader audience, to raise awareness on a series of sessions):

1. Make sure that the `session.yml` file contains a `type` selection field that lets proposers choose between breakouts and plenary types, as [done for Breakouts day 2024](https://github.com/w3c/breakouts-day-2024/blob/92ae4b05e00d6d70a66b1152a23908ed1437f80a/.github/ISSUE_TEMPLATE/session.yml?plain=1#L32-L42)
1. If the name of the plenary room is different from "Plenary", add `plenary room: [room]` to the project's short description, e.g., `plenary room: BigGreatRoom`.
1. If the number of sessions in a plenary meeting is different from 5, add `plenary holds: [nb]` to the project's short description, e.g., `plenary holds: 6`.
1. If the IRC channel for plenary meetings is different from `#plenary`, add `plenary channel: [channel]` to the project's short description, e.g., `plenary channel: #brilliant-ideas`.

The scheduler will automatically assign a plenary meeting to an available slot and avoid scheduling breakout sessions in parallel with any other sessions. To force a specific slot, assign it to one of the sessions in the plenary before you run the scheduler.

The scheduler will create one calendar event per plenary meeting, linked from all sessions in the plenary meeting.

Sessions in a plenary meeting are listed in the agenda of the calendar event in the order of their issue number. To specify a different order, add `order: [pos]` instructions to the "Note" custom project field of each session in the plenary, where `order: 1` signals the first position (sessions without an explicit order are listed last, in the order of their issue number).

# Create a schedule

## Auto scheduling

* Copy GitHub repository variables to local config.json
* Run "npm ci" in the repo directory for the breakouts.
* Run "npx suggest-grid" (If you update the tool, run "npm update").

# Cancel a session

Not yet automated; see [issue 30](https://github.com/w3c/tpac-breakouts/issues/30#issuecomment-1707670283) for what needs to be done.