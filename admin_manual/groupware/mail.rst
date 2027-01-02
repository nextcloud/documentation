====
Mail
====

Configuration
-------------

Anti-abuse alerts
^^^^^^^^^^^^^^^^^

The app can write alerts to the logs when users send messages to a high number of recipients or sends a high number of messages for a short period of time. These events might indicate that the account is abused for sending spam messages.

To enable anti-abuse alerts, you'll have to set a few configuration options :doc:`via occ  <../occ_command>` .

::

    # Turn alerts on
    occ config:app:set mail abuse_detection --value=on
    # Turn alerts off
    occ config:app:set mail abuse_detection --value=off

    # Alert when 50 or more recipients are used for one single message
    occ config:app:set mail abuse_number_of_recipients_per_message_threshold --value=50

    # Alerts can be configured for three intervals: 15m, 1h and 1d
    # Alert when more than 10 messages are sent in 15 minutes
    occ config:app:set mail abuse_number_of_messages_per_15m --value=10
    # Alert when more than 30 messages are sent in one hour
    occ config:app:set mail abuse_number_of_messages_per_1h --value=30
    # Alert when more than 100 messages are sent in one day
    occ config:app:set mail abuse_number_of_messages_per_1d --value=100

Attachment size limit
^^^^^^^^^^^^^^^^^^^^^

Admins can prevent users from attaching large attachments to their emails. Users will be asked to use link shares instead.

::

    'app.mail.attachment-size-limit' => 3*1024*1024,

The unit is bytes. The example about with limit to 3MB attachments. The default is 0 bytes which means no upload limit.

Background sync interval
^^^^^^^^^^^^^^^^^^^^^^^^

Configure how often Mail keeps users' mailboxes updated in the background in seconds. Defaults to 3600, minimum 300.

::

    'app.mail.background-sync-interval' => 7200,

Disable TLS verification for IMAP/SMTP
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Turn off TLS verification for IMAP/SMTP. This happens globally for all accounts and is only needed in edge cases like with email servers that have a self-signed certificate.

::

    'app.mail.verify-tls-peer' => false

Google OAuth
^^^^^^^^^^^^

This app can allow users to connect their Google accounts with OAuth. This makes it possible to use accounts without 2FA or app password.

1. `Create authorization credentials <https://developers.google.com/identity/protocols/oauth2/web-server#prerequisites>`_. You will receive a client ID and a client secret.
2. Open the Nextcloud settings page. Navigate to *Groupware* and scroll down to *Gmail integration*. Enter and save the client ID and client secret.

Local IMAP and SMTP servers
^^^^^^^^^^^^^^^^^^^^^^^^^^^

By default, Nextcloud does not allow local hostnames and IP addresses as remote servers. This includes IMAP, SMTP and Sieve servers
like ``localhost``, ``mx.local`` and ``10.0.0.3``. This check can be disabled with via ``config/config.php``.

::

    'allow_local_remote_servers' => true,

Timeouts
^^^^^^^^

Depending on your mail host, it may be necessary to increase your IMAP and/or SMTP timeout threshold.
Currently IMAP defaults to 5 seconds and SMTP defaults to 20 seconds. They can be changed as follows:

IMAP timeout
~~~~~~~~~~~~

::

    'app.mail.imap.timeout' => 5

SMTP timeout
~~~~~~~~~~~~

::

    'app.mail.smtp.timeout' => 20

Sieve timeout
~~~~~~~~~~~~~

::

    'app.mail.sieve.timeout' => 5

Use php-mail for sending mail
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. warning:: Support for using php-mail was removed in version 4.4 of the mail app!

You can use the php-mail function to send mails. This is needed for some web hosters (1&1 (1und1)).

::

    'app.mail.transport' => 'php-mail'

Account delegation
------------------

The Mail app supports account delegation if the delegation is handled by the mail server. That means the mail server has to accept emails sent from an alias address.

In mailcow, for example, the setting is called *Also allowed to send as user*.

.. warning:: Unless paired with shared *Sent* mailboxes or handled otherwise by the mail server, sent messages will be stored in the sender's personal *Sent* mailbox.


Snooze and scheduled sending
----------------------------

.. note:: If AJAX is selected for cron job execution in the admin settings, the snooze feature and scheduled sending are deactivated because of unreliable execution.


XOAUTH2 Authentication with Microsoft Azure AD
----------------------------------------------

.. versionadded:: 3.0.0

The Mail app supports XOAUTH2 authentication with hosted Microsoft Outlook accounts. An app has to be registered in the Microsoft Azure web interface and its credentials have to be supplied to the Nextcloud instance. You can find relevant settings in the Groupware section of the admin settings.

**Step 1: Open the Azure AD Dashboard**

Visit the `Azure portal <https://portal.azure.com>`_ and navigate to the Azure AD dashboard.

.. figure:: images/azure_xoauth2/1.png

**Step 2: Create a new app registration**

.. figure:: images/azure_xoauth2/2.png

Chose a name, allow organizational and personal Microsoft accounts. Configure a web app and copy the redirect URI from the groupware settings of your Nextcloud instance. Have a look at step 8 on where to find the redirect URI. Finally, click on register to proceed.

.. figure:: images/azure_xoauth2/3.png

**Step 3: Copy the client ID**

This ID will be needed later for the Nextcloud settings.

.. figure:: images/azure_xoauth2/4.png

**Step 4: Create a new client secret**

.. figure:: images/azure_xoauth2/5.png

Chose a descriptive name for the secret and set the an appropriate expiration date. Click on add to create the secret.

.. figure:: images/azure_xoauth2/6.png

**Step 5: Copy the client secret**

Copy the client secret manually or by clicking on the copy button. You can find it in the value column. The secret will also be needed later for the Nextcloud settings.

.. figure:: images/azure_xoauth2/7.png

**Step 6: Configure Nextcloud**

Open the groupware settings in the Nextcloud admin settings and fill in the client ID and client secret. Leave the tenant ID as is (common). You can also find the redirect URI here. Click on save to proceed.

.. warning:: Using a custom tenant ID is not covered by this guide. Only configure it if you are an expert and changed the supported account types in step 2.

.. figure:: images/azure_xoauth2/8.png

**Step 7: Connect Microsoft Outlook accounts**

Congratulations! You are now able to use hosted Microsoft Outlook accounts in the Mail app. Use your Microsoft account email and any password when adding your account. The password will be discarded and you will be prompted with a Microsoft consent popup to log in to your account.

.. figure:: images/azure_xoauth2/9.png

.. figure:: images/azure_xoauth2/10.png

Generic OpenID Connect (XOAUTH2) integration
--------------------------------------------

.. versionadded:: 6.0

In addition to the built-in Google and Microsoft integrations, the Mail app can authenticate
individual mail accounts over XOAUTH2 against any OpenID Connect provider, for example
Keycloak, Authentik or Stalwart. An administrator registers one or more providers, each
matched to accounts by the user's email domain.

**Step 1: Register an OAuth client with your identity provider**

Create a confidential (web) OAuth client with your identity provider and authorize the
redirect URL shown in the provider form, ``https://<your-nextcloud>/index.php/apps/mail/integration/oidc-auth``.
Grant it the scopes needed to issue mail and refresh tokens (``openid email offline_access``
by default), and make sure the access tokens it issues are accepted by your IMAP/SMTP server
for XOAUTH2. Mail uses the full email address as the IMAP and SMTP username, so the server
must map the token to that login (for example via Dovecot's ``username_attribute``).

**Step 2: Configure the provider in Nextcloud**

Open the groupware admin settings and find *OpenID Connect integration*. Click *Add OIDC
provider* and fill in:

- **Display name** -- a free-text label.
- **Email domain** -- accounts whose address is in this domain use this provider.
- **IMAP** and **SMTP** -- host, port and encryption for the mail servers. The two may differ.
- **Discovery endpoint** -- the provider's ``.well-known/openid-configuration`` URL.
  Providers that don't publish one can instead have their authorization, token and
  (optional) introspection endpoints entered manually.
- **Client ID** / **Client secret** -- the credentials of the OAuth client from step 1. The
  secret is stored encrypted.
- **Scopes** -- defaults to ``openid email offline_access``. Without ``offline_access`` no
  refresh token is issued, and users have to reconnect every time the access token expires.

.. note:: Matching is by email domain, case-insensitive but otherwise exact. There can only
   be one provider per domain.

.. warning:: The IMAP and SMTP settings are copied into an account when it is created, so
   later changes to a provider do not affect existing accounts. Deleting a provider or changing
   its email domain stops token refresh for accounts that are already connected.

**Step 3: Users add their account**

When a user adds a mail account whose address is in a configured domain, Mail pre-fills the
mail servers and opens a consent popup at the identity provider instead of asking for a
password. No password is stored for the account.

Refresh tokens keep the account syncing in the background. If a refresh is rejected, Mail asks
the identity provider via token introspection (RFC 7662) whether the token is still active.
Only when the provider confirms it is inactive is the account flagged, and the user is asked to
reconnect through the same consent popup the next time they open Mail. Without an introspection
endpoint, a failed refresh is always treated as a temporary error.

Mailbox Share
-------------
Users can share mailboxes with each other. So far, there is no UI for users to change the ACL in the Mail app, but if you want to use it, you need to enable it on the IMAP sever and configure the shares there.

.. _mail_ui_defaults:

User Interface Preference Defaults
----------------------------------

.. versionadded:: 5.2 Nextcloud 30 or newer

The Mail app allows administrators to set default user interface preferences for all users, these preferences can be changed by the user afterwards. This can be useful to ensure a consistent experience across the application.

.. figure:: images/settings_mail-ui-defaults.png
   :alt: User Interface Preference Defaults

.. _mail_llm_processing:

LLM Processing
--------------

The Mail app can optionally use large language models to process emails and offer assistance features like thread summaries, smart replies, event agendas and follow-up reminders.

.. note:: The supported languages depend on the used large language model.

.. note:: A fast text processing integration like `<https://apps.nextcloud.com/apps/integration_openai>`_ is required for best results.

The feature can be enabled in the Mail administration settings.

Administration settings > Groupware > Mail app > Enable text processing through LLMs

.. _mail_thread_summary:

Thread Summary
--------------

.. versionchanged:: 3.6.0 Nextcloud 26 or newer
    This configuration option was merged into :ref:`mail_llm_processing`

The mail app supports summarizing message threads that contain 3 or more messages.

.. warning:: `A text generation AI integration <https://apps.nextcloud.com/apps/integration_openai>`_ should be already in place to enable this feature.

The feature is opt-in, it is disabled by default and can be enabled in mail administration settings.

Administration settings > Groupware > Mail app > Enable thread summary

Follow-up reminders
-------------------

.. versionadded:: 4.0 Nextcloud 30 or newer

The Mail app will automatically remind users when their outgoing emails remain unanswered for
multiple days.
Each sent email will be analyzed by an AI to check whether a reply is expected.

The feature can be enabled through the global :ref:`mail_llm_processing` setting.

Translation
-----------

.. versionadded:: 4.2 Nextcloud 30 or newer

The mail app can optionally provide translations for messages if the :ref:`translation API <machine_translation>` is enabled.

User migration
--------------

.. versionadded:: 5.13 Nextcloud 32 or newer

.. important::
   The `User Migration App <https://apps.nextcloud.com/apps/user_migration>`_ must be installed and enabled on both
   instances.

To migrate user data from one Nextcloud instance to another, use the User Migration App via the
``occ user:export`` or ``occ user:import`` command line tool.

The Mail app can migrate the following data:

- Manually added mail accounts and their respective account settings (e.g., display name, signature, quick actions, ...)
- Configured internal addresses
- Configured trusted senders
- S/MIME certificates and private keys
- General app settings like the order of mail accounts

.. note:: Import/Export of JMAP accounts is not supported at the moment and will be added in a later version.

.. note:: Provisioned mail accounts are not migrated, as they are expected to be re-provisioned on the new instance.

.. note:: The User Migration App is **not** a backup solution, as existing data is not being removed before the import process.

See the `User Migration App <https://apps.nextcloud.com/apps/user_migration>`_ on the Nextcloud App Store for more
information.

.. _mail_audit_log:

Audit log
---------

.. versionadded:: 6.1

When the **admin_audit** app is enabled, the Mail app writes entries to the audit log. To enable it, see
:ref:`Admin audit log configuration<config-admin-audit>`.

Always recorded:

- Mail accounts created, changed in the *Mail server* section of the account settings, and deleted, also with
  ``occ``. Accounts created by provisioning and by the user migration import are recorded too.
- Native account delegations granted and revoked
- Sieve server settings, filters (with the addresses they redirect mail to) and scripts saved in the Sieve script
  editor (without redirect addresses)
- S/MIME certificates uploaded and deleted
- Text blocks shared and unshared
- Folders deleted or emptied
- Administration settings: provisioning configurations and applying them, Google and Microsoft OAuth, OpenID Connect
  providers, anti-spam addresses, LLM processing, and whether users may add their own accounts

Recorded only when a delegate acts on behalf of the account owner: changes to other account settings, signatures,
aliases and folders, and actions on messages, threads, drafts and the outbox, including sending.

Not recorded: out-of-office changes and delegations removed together with a deleted user. Provisioned accounts
removed in bulk get no entry of their own; deleting a provisioning configuration writes one entry for its accounts.

In entries of delegate actions, ``user`` is the delegate and ``message`` names the account owner. Entries refer to
accounts, folders and messages by their ID and contain no passwords, OAuth client secrets, private keys or message
content.

From Nextcloud 36, entries also have ``data.operation`` and ``data.params``, see
:doc:`../configuration_monitoring/audit_log`. ``data.operation`` has the form ``mail.<entity>.<action>``, for
example ``mail.account.created``, or ``mail.mailbox.deleted`` for a deleted folder. For actions recorded only for
delegates, it starts with ``mail.delegated_``.
