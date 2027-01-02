.. _new-apis:

===================
New in this release
===================

This pages covers new features of the platform.

..
    Add one section for each new feature.
    Every feature should just have a brief description. Details have to be documented on a dedicated, persistent page.
    After branch-off the contents below will be cleared.

App password scopes
-------------------

Users can limit an app password to some parts of their account. A limited app password
can only use your app if the user grants the whole app, or if you open single controller
methods with ``#[TokenScope]`` (``NCU\AppFramework\Http\Attribute\TokenScope``).
Apps list their scopes in Settings with ``OCP\Authentication\Token\ITokenScopeProvider``.
See :doc:`../digging_deeper/app_password_scopes`.

Native color scheme
-------------------

Each color theme now sets the native ``color-scheme`` property to ``light`` or ``dark``.
Form controls and scrollbars follow the theme the user picked, ``light-dark()`` can be used in CSS,
and ``isDarkTheme`` from ``@nextcloud/vue`` reads it. See :ref:`csscolorscheme` for details.

Email template blocks
---------------------

The email template (``\OCP\Mail\IEMailTemplate``) was redesigned with dark mode and
right-to-left support, and has new building blocks so emails no longer need hand-built HTML:

- ``addBodySender()`` shows who the email is about, with an initials circle.
- ``addBodyNote()`` shows a highlighted note from a user, or an info, warning or error message.
- ``addBodyDetails()`` shows a card with a title and labelled rows, built with ``\OCP\Mail\EMailDetails``.
- ``addBodyButtons()`` shows any number of buttons.
- ``setLanguage()`` sets the language of the email, which also mirrors the layout for right-to-left languages.

All values are escaped by the template. See :ref:`email` for details.

New ``\OCP\Files\IUserFolder`` API
----------------------------------

A new interface ``\OCP\Files\IUserFolder`` was added, extending ``\OCP\Files\Folder``.
This interface represents the user root folder similar to ``\OCP\Files\IRootFolder``.
``\OCP\Files\IRootFolder::getUserFolder`` now returns a ``\OCP\Files\IUserFolder`` instead of a ``\OCP\Files\Folder``.

Moreover ``\OCP\Files\IUserFolder::getUserQuota`` was added to read the used, free, total and configured quota space of a user.
As the new interface extends ``\OCP\Files\Folder`` this is not a breaking change for consumers.

See :doc:`../basics/storage/filesystem` for details.

Actor API
---------

The new ``\OCP\Actor`` namespace describes who performs an operation, also when that is not a logged-in user:
a local or federated user, an anonymous user such as a public share visitor, a bot, or a system component.
An ``\OCP\Actor\Actor`` holds the principal whose authority is claimed, and optionally a delegate acting on its behalf.

See :ref:`actor_api` for details.

Resource permissions API
------------------------

The new experimental ``\NCU\Resource`` namespace lets an app restrict what another app allows on its resources,
without code specific to that app. Apps that own resources declare their resource types and permissions,
tell which access an actor has to their resources,
ask ``\NCU\Resource\Permission\IPermissionManager`` which permissions are left for an ``\OCP\Actor\Actor``,
and enforce the result.
Apps that restrict permissions, for example based on a label or a team role,
implement ``\NCU\Resource\Permission\IRestrictionProvider``.
Owning apps dispatch ``\NCU\Resource\Events\ResourceDeletedEvent`` once a resource is deleted for good,
so that other apps can remove what they stored for it.
Files and folders are registered as the resource type ``files:node``.

See :ref:`resource_permissions` for details.

Resource labels
---------------

The new experimental ``\NCU\Governance\ILabelManager`` lets apps read, assign and remove the labels of the
governance app on their resources, for example sensitivity, retention or hold labels, and offer labels while a
resource is created. Apps can listen to ``\NCU\Governance\Events\LabelAssignedEvent`` and
``\NCU\Governance\Events\LabelRemovedEvent``. Resource types implement ``\NCU\Governance\IGovernanceResourceType``
to tell which label types their resources accept.

See :ref:`resource_labels` for details.

Partial archive downloads
-------------------------

When users download a folder, apps no longer have to deny the whole download because of a few restricted files.
They can leave out single files and folders instead. The archive then lists them with the reason in a
``missing_files.json`` file. ``\OCP\Files\Events\BeforeZipCreatedEvent`` has new methods for this:

- ``allowsPartialArchive()`` tells you if you may leave out single files. It returns ``true`` when the administrator
  enabled ``archive_report_missing_files`` in ``config.php``, which is the default.
- ``addNodeFilter()`` adds a callback that returns the reason for leaving out a file or folder, or ``null`` to keep it.
- ``getExclusionReason()`` returns the reason why a file or folder is left out, or ``null``.

Listeners that call ``setSuccessful(false)`` keep working, but they deny the whole download. When
``allowsPartialArchive()`` returns ``true``, use ``addNodeFilter()`` to leave out only the restricted files.

See :ref:`zip_download_restrictions` for details.
