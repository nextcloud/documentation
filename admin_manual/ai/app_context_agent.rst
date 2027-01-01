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

* Transcribe a media file (requires Transcribe audio task type enabled)

  * Example prompt: *"Can you transcribe the following file? https://mycloud.com/f/9825679"* (Can be selected via smart picker.)

* Generate documents (requires `Nextcloud Office <https://apps.nextcloud.com/apps/richdocuments>`_)

  * Example prompt: *"Can you generate me a slide deck for my presentation about cats?"*
  * Example prompt: *"Can you generate me a spreadsheet with some plausible numbers for countries and their population count?"*
  * Example prompt: *"Can you generate me a pdf with an outline about what to see in Berlin?"*

* Generate images (requires Image generation task type enabled)

  * Example prompt: *"Can you generate me an image of a cartoon drawing of a roman soldier typing something on a laptop?"*

Calendar tools
~~~~~~~~~~~~~~

* List the user's calendars

  * Example prompt: *"List my calendars"*

* Schedule an event in the user's calendar

  * Example prompt: *"Schedule an event with Andrew tomorrow at noon."*

* Find free times in users' calendar

  * Example prompt: *"Find a free 1-hour slot for a meeting with me and Marco next week."*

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

* List the cards on a deck board

  * Example prompt: *"List the cards on my Personal deck board."*

* Add a new card

  * Example prompt: *"Can you add a card with title 'Repair kitchen sink' to my Personal deck board?"*

* Add a label to a card

  * Example prompt: *"Can you add the label 'Urgent' to the 'repair kitchen sink' card in my personal deck board?"*

* Assign a card to a user

  * Example prompt: *"Can you assign the 'Repair kitchen sink' card in my Personal deck board to Andrew?"*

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

* Retrieve folder tree

  * Example prompt: *"List my files."*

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


Miscellaneous tools
~~~~~~~~~~~~~~~~~~~

* Get coordinates for an Address from Open Street Maps Nomatim

  * Example prompt: *"What are the coordinates for Berlin, Germany?"*

* Get the URL for a map of a location using Open Street Maps

  * Example prompt: *"Can you show me a map of New York, please"*

* Get the current weather at a location

  * Example prompt: *"How is the weather in Berlin?"*

* Search for youtube videos

  * Example prompt: *"Show me the youtube video of the Nextcloud hub 10 launch."*

* Search Duckduckgo

  * Example prompt: *"Show me search results for quick pasta recipes, please."*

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

Custom Tools using MCP
-----------------------

Model Context Protocol (MCP) is a protocol that enables Large Language Models (LLMs) to interact with external data sources and tools.
The Context Agent app allows administrators to extend its capabilities by adding custom services via MCP. This can be configured in the admin settings under "MCP Config," where you can provide a JSON configuration in the following format:

.. code-block:: json

  {
    "service-name": {
      "url": "https://service-url.com/endpoint",
      "transport": "streamable_http"
    }
  }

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

Context Agent exposes an MCP server that can be used by other large language models or applications to access the tools
provided by Context Agent. The server is available at
``https://cloud.example.com/index.php/apps/app_api/proxy/context_agent/mcp``. If you deploy Context Agent with HaRP, it
is also available at ``https://cloud.example.com/exapps/context_agent/mcp``.

MCP clients can log in with an app password or with OAuth 2.0. In both cases, the client acts with the permissions of
the user who logs in. Only connect clients that you trust.

Log in with an app password
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Create an app password in the personal **Security** settings and configure the client to send it in the
``Authorization`` header: ``Authorization: Bearer <app-password>``.

.. _ai-app-context_agent-mcp-oauth:

Log in with OAuth 2.0
~~~~~~~~~~~~~~~~~~~~~

With OAuth 2.0, users log in to Nextcloud in their browser instead of copying an app password into the client. This
requires a Context Agent version later than 2.13.0 and the following steps by an administrator.

The examples assume that Nextcloud is available at ``https://cloud.example.com``, not in a subdirectory.

1. Set ``overwrite.cli.url`` in ``config.php`` to the public address of your Nextcloud. Clients send users to this
   address to log in:

   .. code-block:: php

      'overwrite.cli.url' => 'https://cloud.example.com',

2. Tell clients where the OAuth 2.0 endpoints of Nextcloud are. Nextcloud does not publish this information itself, so
   your web server has to. Create the file ``/var/www/oauth-metadata/oauth-authorization-server.json`` and replace
   ``https://cloud.example.com`` with your address:

   .. code-block:: json

      {
        "issuer": "https://cloud.example.com",
        "authorization_endpoint": "https://cloud.example.com/index.php/apps/oauth2/authorize",
        "token_endpoint": "https://cloud.example.com/index.php/apps/oauth2/api/v1/token",
        "response_types_supported": ["code"],
        "grant_types_supported": ["authorization_code", "refresh_token"],
        "token_endpoint_auth_methods_supported": ["client_secret_post", "client_secret_basic"],
        "code_challenge_methods_supported": ["S256"]
      }

   On Nextcloud 35 and earlier, leave out ``code_challenge_methods_supported`` and the comma before it, because these
   versions do not support PKCE. Clients that require PKCE cannot log in there.

   Then serve the file at ``https://cloud.example.com/.well-known/oauth-authorization-server``.

   For nginx, add this to the ``server`` block of Nextcloud:

   .. code-block:: nginx

      location = /.well-known/oauth-authorization-server {
          default_type application/json;
          alias /var/www/oauth-metadata/oauth-authorization-server.json;
      }

   For Apache, add this to the virtual host of Nextcloud:

   .. code-block:: apache

      Alias /.well-known/oauth-authorization-server /var/www/oauth-metadata/oauth-authorization-server.json
      <Directory /var/www/oauth-metadata>
          Require all granted
      </Directory>

   Reload the web server and open the address in a browser. It must show the content of the file.

3. Register the client as described in :doc:`../configuration_server/oauth2`. The documentation of the client tells you
   its redirect URL. Enter the client ID and the client secret in the client.

Then configure the client with one of the two addresses of the MCP server.

.. important::
   Enter the address exactly as shown at the beginning of this section: with ``/index.php`` for the first address, even
   if you use pretty URLs, and without a slash at the end. Clients compare it with the address that Context Agent
   reports and can otherwise refuse to log in.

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
* When multiple MCP services are configured that have tools with the same name undefined behavior will occur.
* Only remote MCP services are supported (streamable_http transport).
* MCP services that require different access tokens for each user are not currently supported.
