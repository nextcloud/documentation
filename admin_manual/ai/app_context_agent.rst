==================================
App: Context Agent (context_agent)
==================================

.. _ai-app-context_agent:

The *context_agent* app is the app that provides AI agent functionality in Nextcloud's "Chat with AI" feature and acts as a backend for the :ref:`Nextcloud Assistant app<ai-app-assistant>`. Nextcloud can provide customer support upon request, please talk to your account manager for the possibilities.

When the Context Agent app is installed the AI Chat in Nextcloud Assistant will be able to interact with your Nextcloud apps via virtual integrations that are called "tools". They allow the Assistant to perform actions in your Nextcloud upon sending instructions in a chat message.
Tool groups are only available if their requirements are met. They can be en- and disabled in the AI admin settings.

Additionally, the app makes all tools available via an MCP server that you can connect third-party agents to (see below).

Currently implemented tools
---------------------------

Artificial intelligence tools
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Ask a question to context chat (requires :ref:`Context Chat<ai-app-context_chat>`)

  * Example prompt: *"What is the company's sick leave process?"*

* Search for documents in context chat without generating an answer (requires :ref:`Context Chat<ai-app-context_chat>`)

  * Example prompt: *"Find the documents that mention our travel expense policy."*

* List the content providers that context chat can search (requires :ref:`Context Chat<ai-app-context_chat>`)

  * Example prompt: *"Which sources can context chat search?"*

* Transcribe a media file (requires Transcribe audio task type enabled)

  * Example prompt: *"Can you transcribe the following file? https://mycloud.com/f/9825679"* (Can be selected via smart picker.)

* Generate documents (requires `Nextcloud Office <https://apps.nextcloud.com/apps/richdocuments>`_)

  * Example prompt: *"Can you generate me a slide deck for my presentation about cats?"*
  * Example prompt: *"Can you generate me a spreadsheet with some plausible numbers for countries and their population count?"*
  * Example prompt: *"Can you generate me a pdf with an outline about what to see in Berlin?"*

* Generate images (requires Image generation task type enabled)

  * Example prompt: *"Can you generate me an image of a cartoon drawing of a roman soldier typing something on a laptop?"*

* Edit an existing image or combine several images (requires Image-to-image task type enabled)

  * Example prompt: *"Remove the background from the image Photos/cat.jpg."*

Assistant scheduled tasks tools
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Scheduled tasks are carried out by the agent autonomously on a recurring schedule. The user still has to approve
sensitive actions.

* Create a scheduled task

  * Example prompt: *"Every morning at 8, summarize my unread mails and send the summary to me in Talk."*

* List scheduled tasks

  * Example prompt: *"Which scheduled tasks do I have?"*

* Update a scheduled task

  * Example prompt: *"Change my mail summary task to run at 9 instead."*

* Delete a scheduled task

  * Example prompt: *"Delete my mail summary task."*

Calendar tools
~~~~~~~~~~~~~~

* List the user's calendars

  * Example prompt: *"List my calendars"*

* Schedule an event in the user's calendar

  * Example prompt: *"Schedule an event with Andrew tomorrow at noon."*

* Find free times in users' calendar

  * Example prompt: *"Find a free 1-hour slot for a meeting with me and Marco next week."*

* Search the user's calendar events in a time range, optionally by search terms

  * Example prompt: *"Which dentist appointments do I have in the next three months?"*

Tasks tools
~~~~~~~~~~~

* Create a task

  * Example prompt: *"Create a task for grocery shopping with due date tomorrow."*

* List tasks

  * Example prompt: *"List my outstanding tasks"*

* Complete a task

  * Example prompt: *"Mark the grocery shopping task as completed."*

* Update a task's details

  * Example prompt: *"Change the priority of the grocery shopping task to the highest possible priority."*
  * Example prompt: *"Change the due date of my work report task to the beginning of next week."*

* Delete a task

  * Example prompt: *"Delete the grocery shopping task in my tasks."*


Circles/teams tools
~~~~~~~~~~~~~~~~~~~

* List circles

  * Example prompt: *"List all my teams."*

* Get the details of a circle

  * Example prompt: *"Show me the details of the Hiking group team."*

* List circle members

  * Example prompt: *"List all members of my Content Marketing team."*

* Create new circle

  * Example prompt: *"Create a new team called 'Hiking group'."*

* Add members to circles

  * Example prompt: *"Add Ralph to the Hiking group team."*

* Remove members from circles

  * Example prompt: *"Remove ralph from the Hiking group team."*

* Change circle details

  * Example prompt: *"Change the name of the Hiking group team to 'Outdoor group'."*
  * Example prompt: *"Add the following description to the Hiking group team: We go hiking together once a month. Come join us."*

* Delete a circle

  * Example prompt: *"Delete the Hiking group team."*

* Share a file with a circle

  * Example prompt: *"Share my Hiking plans.md file with the Hiking group team."*


Collectives tools (require `Collectives <https://apps.nextcloud.com/apps/collectives>`_)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* List the user's collectives

  * Example prompt: *"List my collectives."*

* Create a new collective (this also creates a team of the same name for its members)

  * Example prompt: *"Create a collective called 'Project X' with the 📚 emoji."*

* Move a collective to the Collectives trash (only admins of the collective's team can do this)

  * Example prompt: *"Move my 'Project X' collective to the trash."*

* List the pages in a collective

  * Example prompt: *"List the pages in my Engineering collective."*

* Get metadata about a page in a collective

  * Example prompt: *"Show me the details of the 'Onboarding' page in my Engineering collective."*

* Get the markdown content of a page

  * Example prompt: *"Fetch the content of the 'Onboarding' page in my Engineering collective."*

* List trashed pages in a collective

  * Example prompt: *"List the trashed pages in my Engineering collective."*

* Create a new page in a collective under a given parent

  * Example prompt: *"Create a new 'Q3 retro' page in my Engineering collective under the 'Retros' page."*

* Replace the content of a page (a note saying the page was edited with the help of the AI Assistant is
  appended automatically)

  * Example prompt: *"Update the 'Q3 retro' page in my Engineering collective with the meeting notes."*

* Rename a page

  * Example prompt: *"Rename the 'Q3 retro' page in my Engineering collective to 'Q3 2026 retro'."*

* Move a page to a different parent

  * Example prompt: *"Move the 'Q3 2026 retro' page under the 'Archive' page in my Engineering collective."*

* Set the emoji icon of a page

  * Example prompt: *"Set the emoji of the 'Onboarding' page in my Engineering collective to 🚀."*

* Move a page to the collective's trash

  * Example prompt: *"Trash the 'Old draft' page in my Engineering collective."*

* Restore a page from the collective's trash

  * Example prompt: *"Restore the 'Old draft' page from the trash of my Engineering collective."*

* Permanently delete a page

  * Example prompt: *"Permanently delete the 'Old draft' page in my Engineering collective."*


Contacts tools
~~~~~~~~~~~~~~

* Find a contact

  * Example prompt: *"What is Anna's email address?"*

* Find a user's ID

  * Example prompt: *"What is Ralph's userID?"*

* Find the current user's details

  * Example prompt: *"Where do I live?"*

Cookbook tools
~~~~~~~~~~~~~~

* List recipes

  * Example prompt: *"List my recipes."*

* Search for recipes

  * Example prompt: *"Do I have any Spaghetti recipes?"*

* Get recipe details

  * Example prompt: *"Can you give me the details of my Spaghetti Carbonara recipe?"*

* Create a new recipe

  * Example prompt: *"Create a recipe for Guacamole in my cookbook."*

* Delete a recipe

  * Example prompt: *"Remove the Guacamole recipe from my cookbook."*

* List recipe categories

  * Example prompt: *"Which recipe categories do I have in my cookbook?"*

Deck tools (require `Deck <https://apps.nextcloud.com/apps/deck>`_)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* List deck boards

  * Example prompt: *"List the deck boards I have access to."*

* Create a new deck board

  * Example prompt: *"Create a new deck board called 'Home renovation'."*

* Share a deck board with a user

  * Example prompt: *"Share my Home renovation deck board with Andrew, but don't let him share it further."*

* Stop sharing a deck board with a user

  * Example prompt: *"Stop sharing my Home renovation deck board with Andrew."*

* Create a new stack on a deck board

  * Example prompt: *"Add a stack called 'In progress' to my Home renovation deck board."*

* Rename a stack

  * Example prompt: *"Rename the 'In progress' stack on my Home renovation deck board to 'Doing'."*

* Delete a stack together with all its cards

  * Example prompt: *"Delete the 'Ideas' stack from my Home renovation deck board."*

* List the cards on a deck board

  * Example prompt: *"List the cards on my Personal deck board."*

* Add a new card

  * Example prompt: *"Can you add a card with title 'Repair kitchen sink' to my Personal deck board?"*

* Update a card's title, description, due date or done status

  * Example prompt: *"Mark the 'Repair kitchen sink' card on my Personal deck board as done."*

* Move a card to another stack

  * Example prompt: *"Move the 'Repair kitchen sink' card on my Personal deck board to the 'Done' stack."*

* Archive or unarchive a card

  * Example prompt: *"Archive the 'Repair kitchen sink' card on my Personal deck board."*

* Add a label to a card

  * Example prompt: *"Can you add the label 'Urgent' to the 'repair kitchen sink' card in my personal deck board?"*

* Remove a label from a card

  * Example prompt: *"Remove the label 'Urgent' from the 'Repair kitchen sink' card in my Personal deck board."*

* Assign a card to a user

  * Example prompt: *"Can you assign the 'Repair kitchen sink' card in my Personal deck board to Andrew?"*

* Remove a user's assignment from a card

  * Example prompt: *"Unassign Andrew from the 'Repair kitchen sink' card in my Personal deck board."*

* Delete a card

  * Example prompt: *"Delete the 'Repair kitchen sink' card in my Personal deck board."*

* List the comments on a deck card

  * Example prompt: *"Show the comments on the 'Repair kitchen sink' card in my Personal deck board."*

* Add a comment to a deck card

  * Example prompt: *"Add a comment 'I'll handle this Friday' to 'Repair kitchen sink' in my Personal deck board."*

* Edit a comment on a deck card

  * Example prompt: *"Update my last comment on the 'Repair kitchen sink' card to say 'Moved to Saturday'."*

* Delete a comment on a deck card

  * Example prompt: *"Delete my last comment on the 'Repair kitchen sink' card in my Personal deck board."*

Files tools
~~~~~~~~~~~

* Get contents of a file

  * Example prompt: *"Can you fetch the following file in my documents? Design/Planning.md"*
  * Example prompt: *"Can you fetch the following file in my documents? https://mycloud.com/f/98543234"*

* Retrieve file tree, optionally with metadata like file IDs and modification times

  * Example prompt: *"List my files."*

* Retrieve folder tree

  * Example prompt: *"Which folders do I have?"*

* Look up the ID of a file by its path, or the path of a file by its ID

  * Example prompt: *"What is the file ID of Design/Planning.md?"*

* Convert a file to another format

  * Example prompt: *"Convert Reports/Q3.docx to PDF."*

* Create a public link for a file or folder

  * Example prompt: *"Create a public link for the following file: Design/Planning.md"*

* Create a new file

  * Example prompt: *"Create a new file Ideas.md in my files and fill it with ideas for hiking destinations in the black forest."*

* Create a new folder

  * Example prompt: *"Create a new folder 'Hiking plans' in my files."*

* Move a file

  * Example prompt: *"Move the Ideas.md file into the Hiking plans folder."*

* Copy a file

  * Example prompt: *"Copy the Ideas.md file into my Notes folder."*

* Delete a file

  * Example prompt: *"Delete the Ideas.md file."*

Forms tools
~~~~~~~~~~~

* List all forms

  * Example prompt: *"List all the forms I have access to."*

* Get details of a form

  * Example prompt: *"Can you give me all details about the Retreat signup form?"*

* Create a new form

  * Example prompt: *"Create a new form called 'Retreat signup'."*

* Add a question to a form

  * Example prompt: *"Add the following question to the retreat signup form: 'Number of days attending'."*

* Retrieve all responses of a form

  * Example prompt: *"List all responses to the Retreat signup form."*

* Update form settings

  * Example prompt: *"Make the Retreat signup form expire end of next week."*

* Delete a form

  * Example prompt: *"Delete the Retreat signup form."*

Bookmarks tools
~~~~~~~~~~~~~~~

* List all bookmarks

  * Example prompt: *"List all my bookmarks."*

* Search for bookmarks

  * Example prompt: *"Do I have any bookmarks about hiking?"*

* Add a bookmark

  * Example prompt: *"Add a bookmark for https://nextcloud.com with title 'Nextcloud homepage'."*

* Delete a bookmark

  * Example prompt: *"Delete the bookmark for https://nextcloud.com."*

* Update a bookmark

  * Example prompt: *"Change the title of the bookmark for https://nextcloud.com to 'Nextcloud official homepage'."*
  * Example prompt: *"Add the tag 'cloud' to the bookmark for https://nextcloud.com."*
  * Example prompt: *"Remove the tag 'cloud' from the bookmark for https://nextcloud.com."*
  * Example prompt: *"Put the bookmark for https://nextcloud.com into the 'work' folder."*

* List bookmark folders

  * Example prompt: *"Which bookmark folders do I have?"*

* Create a bookmark folder

  * Example prompt: *"Create a bookmark folder called 'work'."*

* List bookmark tags

  * Example prompt: *"Which bookmark tags do I have?"*

Search tools
~~~~~~~~~~~~
All search providers in Nextcloud are also automatically available as tools.

* Search for files

  * Example prompt: *"List all the powerpoint presentations in my files with file ending pptx."*

Share tools
~~~~~~~~~~~

* List shares

  * Example prompt: *"List all files that were shared with me."*
  * Example prompt: *"List the shares of the Design/Ideas.md file."*

* Share a file or folder with a user

  * Example prompt: *"Share the Design/Ideas.md file with the user martin."*

* Share a file or folder with a group

  * Example prompt: *"Share the Design/Ideas.md file with the group Designers."*

* Update a share's permissions

  * Example prompt: *"Only allow martin read only access on the share of the Design/Ideas.md file."*

* Delete a share

  * Example prompt: *"Remove the share of the Design/Ideas.md file with martin."*

* List user groups

  * Example prompt: *"Which user groups are there?"*

* Retrieve share details

 * Example prompt: *"Does martin have write access to the Design/Ideas.md file I shared with him?"*


Tables tools (require `Tables <https://apps.nextcloud.com/apps/tables>`_)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* List the user's tables

  * Example prompt: *"List my tables."*

* Create a new table, optionally from a template

  * Example prompt: *"Create a new table 'Project tasks' in my Tables with the todo template."*

* Update a table's title, emoji or archived state

  * Example prompt: *"Rename my 'Project tasks' table to 'Q3 project tasks'."*

* Delete a table

  * Example prompt: *"Delete the 'Q3 project tasks' table."*

* List the columns of a table

  * Example prompt: *"List the columns of the 'Project tasks' table."*

* Create a new column in a table

  * Example prompt: *"Add a 'Status' column to the 'Project tasks' table."*

* Update an existing column's properties

  * Example prompt: *"Rename the 'Status' column in 'Project tasks' to 'State'."*

* Delete a column from a table

  * Example prompt: *"Delete the 'Notes' column from the 'Project tasks' table."*

* List the rows of a table

  * Example prompt: *"Show the rows of the 'Project tasks' table."*

* Add a row to a table

  * Example prompt: *"Add a row to 'Project tasks' with title 'Buy materials' and status 'Open'."*

* Update a row in a table

  * Example prompt: *"Mark the 'Buy materials' row in 'Project tasks' as done."*

* Delete a row from a table

  * Example prompt: *"Delete the 'Buy materials' row from 'Project tasks'."*


Talk tools (require `Talk <https://apps.nextcloud.com/apps/spreed>`_)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* List the user's talk conversations

  * Example prompt: *"List my talk conversations"*

* List messages in a talk conversation

  * Example prompt: *"List the latest messages in my conversation with Andrew"*

* Send a message to a talk conversation

  * Example prompt: *"Can you send a joke to Andrew in talk?"*

* Create a public talk conversation

  * Example prompt: *"Can you create a new public talk conversation titled 'Press conference'?"*

* Reply to a specific message in a talk conversation

  * Example prompt: *"Reply to Andrew's last message in our talk conversation with 'Got it, thanks!'"*

* Add an emoji reaction to a message in a talk conversation

  * Example prompt: *"React with 👍 to Andrew's last message in our talk conversation"*

* Remove an emoji reaction from a message in a talk conversation

  * Example prompt: *"Remove my 👍 reaction from Andrew's last message"*

* List the reactions on a message in a talk conversation

  * Example prompt: *"Who reacted to Andrew's last message in our talk conversation?"*

* Create a poll in a talk conversation

  * Example prompt: *"Create a poll in the 'Team standup' conversation asking 'Which day works for the offsite?'
    with options Monday, Tuesday, Wednesday"*

* Get the question, options, and current results of a poll in a talk conversation

  * Example prompt: *"Show the current results of the offsite poll in the 'Team standup' conversation"*

* Cast a vote on a poll in a talk conversation

  * Example prompt: *"Vote for Tuesday on the offsite poll in the 'Team standup' conversation"*

* Close a poll in a talk conversation

  * Example prompt: *"Close the offsite poll in the 'Team standup' conversation"*

* Share a Nextcloud Files item to a talk conversation

  * Example prompt: *"Share the file 'Q3 plan.pdf' to my conversation with Andrew"*

* List items of a given type (e.g. file, location, poll) that were shared in a talk conversation

  * Example prompt: *"List the files shared in my conversation with Andrew"*

* Get an overview of items shared in a talk conversation across all types

  * Example prompt: *"Give me an overview of what's been shared in my conversation with Andrew"*


Mail tools (require `Mail <https://apps.nextcloud.com/apps/mail>`_)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Send an email via Nextcloud Mail

  * Example prompt: *"Send a test email from my carry@company.com account to Andrew@company.com"*

* List all connected mail accounts

  * Example prompt: *"List my mail accounts"*

* List all mail folders of an email account

  * Example prompt: *"List the folders of my carry@company.com account"*

* List the mails in a mail folder

  * Example prompt: *"List the last 5 mails in the inbox of my carry@company.com account"*

* Get a single mail including its full text

  * Example prompt: *"Show me the full text of the latest mail from Andrew in my carry@company.com inbox"*


Memories tools
~~~~~~~~~~~~~~

The agent can remember information across conversations. Memories are stored as Markdown files in the user's
Assistant folder.

* Store a memory, or update an existing one

  * Example prompt: *"Remember that I prefer meetings in the morning."*

* List the stored memories

  * Example prompt: *"What do you remember about me?"*

* Load a memory

  * Example prompt: *"What did I tell you about my meeting preferences?"*

* Search the stored memories (requires :ref:`Context Chat<ai-app-context_chat>`)

  * Example prompt: *"Do you remember anything about my travel plans?"*

* Delete a memory or a folder of memories

  * Example prompt: *"Forget what I told you about my meeting preferences."*


Skills tools (require Nextcloud Assistant 3.5.0 or higher)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Skills are reusable instructions that teach the agent how to perform a particular task, for example a procedure,
a checklist or a style guide. The names and descriptions of all skills are shown to the agent in every
conversation, so it can load the full instructions of a skill when they are relevant.

* Load a skill

  * Example prompt: *"Write the release announcement following our announcement skill."*

* Create or update a skill

  * Example prompt: *"Save the steps we just went through as a skill for onboarding new employees."*


Miscellaneous tools
~~~~~~~~~~~~~~~~~~~

* Get coordinates for an Address from Open Street Maps Nomatim

  * Example prompt: *"What are the coordinates for Berlin, Germany?"*

* Get the URL for a map of a location using Open Street Maps

  * Example prompt: *"Can you show me a map of New York, please"*

* Get a route between two locations by foot, bike or car using Open Street Maps

  * Example prompt: *"How long does it take to cycle from Würzburg Hauptbahnhof to the Residenz?"*

* Get the current weather at a location

  * Example prompt: *"How is the weather in Berlin?"*

* Search for youtube videos

  * Example prompt: *"Show me the youtube video of the Nextcloud hub 10 launch."*

* Search Duckduckgo

  * Example prompt: *"Show me search results for quick pasta recipes, please."*

* Fetch the content of a web page (only addresses on the public internet can be reached)

  * Example prompt: *"Summarize the article at https://nextcloud.com/blog/"*

* Get the current date and time in the user's timezone

  * Example prompt: *"What day is it today?"*

* Find out which app and item a Nextcloud link points to, to use it with the other tools

  * Example prompt: *"Summarize the comments on this card: https://mycloud.com/apps/deck/board/3/card/42"*

* Determine public transport routes (requires a `HERE <https://www.here.com/>`_ API key configured in the admin settings)

  * Example prompt: *"How can I get from Würzburg Hauptbahnhof to Berlin Hauptbahnhof?"*

* List all projects in OpenProject (requires the `OpenProject integration <https://apps.nextcloud.com/apps/integration_openproject>`_)

  * Example prompt: *"List all my projects in OpenProject, please"*

* List all available assignees of a project in OpenProject (requires the `OpenProject integration <https://apps.nextcloud.com/apps/integration_openproject>`_)

  * Example prompt: *"List all available assignees for the 'Product launch' project in OpenProject"*

* Create a new work package in a given project in OpenProject (requires the `OpenProject integration <https://apps.nextcloud.com/apps/integration_openproject>`_)
  * Example prompt: *"Create a work package called 'Publish release video' in the 'Product launch' project in OpenProject"*


Combining tools
---------------

These tools can also be combined by the agent to fulfil tasks like the following:

* *"How is the weather where Andrew lives?"*

  * Uses contacts to look up Andrew's address and then checks the weather

* *"How is the weather where I live?"*

  * Look up the current user's address and then checks the weather

* *"Send an email from carry@company.com to Andrew"*

  * Uses contacts to look up Andrew's email and then sends an email

* *"Which of my files are from Anna?"*

  * Looks up Anna's userID and searches for files that belong to her

* *"Send the content of my draft.md file to Andrew in Talk"*

  * Gets the content of the file and sends it in a 1-1 Talk conversation with Andrew

Tools for other apps from their OpenAPI descriptions
----------------------------------------------------

Since version 2.12.0, Context Agent can also use the APIs of Nextcloud apps that it has no dedicated tools for.
Many Nextcloud apps publish an OpenAPI description of their API. Context Agent reads these descriptions and offers
each endpoint of an app as a tool of its own.

To use this feature:

1. Install the `OCS API Viewer <https://apps.nextcloud.com/apps/ocs_api_viewer>`_ app. Context Agent uses it to
   find the apps that are enabled for a user and to load their OpenAPI descriptions.
2. Let users use Context Agent as usual. Apps are detected while users chat with the agent, so an app only appears
   in the settings once a user it is enabled for has used Context Agent.
3. In the Context Agent admin settings, under **Offer the APIs of these apps as tools**, check the apps whose APIs the
   agent should use. Newly detected apps start out unchecked.

Keep the following in mind:

* Every endpoint of a checked app becomes a tool, and the descriptions of all tools count towards the
  **Maximum size of a request to the language model**. Check only the apps you need.
* Only the regular user-facing API of an app is offered. The administration, federation and other API scopes, the
  Nextcloud core API, and apps that Context Agent already has dedicated tools for are left out.
* Endpoints that only read data are treated as read-only tools. The agent always asks the user for confirmation
  before it calls any other endpoint, because an OpenAPI description does not say who a call affects or whether it can
  be undone.

Custom tools using MCP
----------------------

Model Context Protocol (MCP) is a protocol that enables Large Language Models (LLMs) to interact with external data sources and tools.
Context Agent can connect to MCP servers and offer their tools to the agent. Both administrators and, if allowed, users
can add MCP servers.

MCP servers added by the administrator
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

MCP servers added by the administrator are available to all users. They can be configured in the admin settings under
"MCP Config," where you can provide a JSON configuration in the following format:

.. code-block:: json

  {
    "service-name": {
      "url": "https://service-url.com/endpoint",
      "transport": "streamable_http"
    }
  }

Context Agent cannot tell what an MCP tool does, so by default it asks the user to confirm every call to one.
Add ``"trust_annotations": true`` to a service to let the read-only and destructive hints that the service declares
for its tools decide when to ask for confirmation. Alternatively, list the names of trusted tools under
**MCP tools that never need confirmation**, or enter ``*`` to allow all MCP tools. Only do this for services you trust.

MCP servers added by users
~~~~~~~~~~~~~~~~~~~~~~~~~~

Since Context Agent 2.12.0 and :ref:`Nextcloud Assistant<ai-app-assistant>` 4.2.0, users can connect their own MCP
servers to "Chat with AI". This allows them to use services that need a personal access token for each user.

To allow this, enable **Allow users to connect their own MCP servers to "Chat with AI" in their personal settings**
in the Assistant admin settings. Users can then add MCP servers in their personal Assistant settings under
**MCP servers** by entering a name, the URL of the server's streamable HTTP endpoint, and optionally HTTP headers,
for example an ``Authorization`` header with a personal token. Header values are stored encrypted.

The following restrictions apply to MCP servers added by users:

* The agent always asks the user to confirm every call to one of their tools, regardless of the hints the tools
  declare. The trust settings for the administrator's MCP servers do not apply to them.
* Only servers on the public internet that use HTTPS are allowed. Context Agent connects to them directly, without
  the proxy configured for it.
* Each user can add up to 5 servers, and up to 50 tools are used from each server. Tools with very large input
  schemas are left out, and long tool descriptions are shortened.
* The tools of a user's server are named ``mcp_user_<server name>__<tool name>``. A tool with the same name as a tool
  of one of the administrator's MCP servers is left out.
* The tools of these servers act with the user's access to Nextcloud and see what the user shares with the agent.
  Users should only connect services they trust.

If the administrator disables the setting again, the agent stops using the servers of all users. Users can still
remove the servers from their settings.

Requirements
------------

* This app is built as an External App and thus depends on AppAPI v3.1.0 or higher
* Nextcloud AIO is supported
* No GPU is necessary for Context Agent but one might be useful if you use it with a self-hosted provider like llm2

* CPU Sizing

   * At least 1GB of system RAM

Installation
------------


0. Make sure the :ref:`Nextcloud Assistant app<ai-app-assistant>` is installed
1. :ref:`Install AppAPI and setup a Deploy Demon<ai-app_api>`
2. Install the "Context Agent" ExApp via the "Apps" page in the Nextcloud web admin user interface
3. If you want to use the agent in the Nextcloud UI, install a text generation backend like :ref:`llm2 <ai-app-llm2>` or :ref:`integration_openai <ai-ai_as_a_service>` via the "Apps" page in Nextcloud; if you only want to use the MCP server you don't need these.


Model requirements
~~~~~~~~~~~~~~~~~~

This app requires underlying Large language models to support tool calling. The default model in *llm2* does support tool calling since version 2.4.0.
Other models that may give good results are:

* Google Gemma 3 12B or higher
* Mistral 3 small 24B
* Qwen 2.5 8B or higher (May not work well with languages other than English)

See :ref:`llm2 documentation <ai-app-llm2>` on how to configure alternate models.

Using Nextcloud MCP Server
--------------------------

Context Agent exposes an MCP server that can be used by other large language models or applications to access the tools provided by Context Agent.
The server will be available at `https://your-nextcloud-domain.com/index.php/apps/app_api/proxy/context_agent/mcp/`, and
it requires authentication via an app password passed in the `Authorization` header. Ex: `Authorization: Bearer <app-password>`.

Scaling
-------

It is currently not possible to scale this app, we are working on this.

App store
---------

You can also find the app in our app store, where you can write a review: `<https://apps.nextcloud.com/apps/context_agent>`_

Repository
----------

You can find the app's code repository on GitHub where you can report bugs and contribute fixes and features: `<https://github.com/nextcloud/context_agent>`_

Nextcloud customers should file bugs directly with our Support system.

Known Limitations
-----------------
* Make sure to test the language model you are using in concert with this app for whether they meet the use-case's quality requirements
* Most models have difficulties with languages other than English. Some models sometimes answer in a different language than the one used by the user.
* Customer support is available upon request, however we can't solve false or problematic output, most performance issues, or other problems caused by the underlying model.
  Support is thus limited only to bugs directly caused by the implementation of the app (connectors, API, front-end, AppAPI). We still try to optimize this as far as possible, so if you encounter any false or problematic output, you can report it `in a dedicated Github issue <https://github.com/nextcloud/context_agent/issues/51>`_ to help us improve this app.
* When multiple MCP services configured by the administrator have tools with the same name undefined behavior
  will occur.
* Only remote MCP services are supported (streamable_http transport).
