=======================
Upgrade to Nextcloud 36
=======================

System requirements
-------------------

- 32-bit servers are no longer officially supported by Nextcloud.
  Nextcloud servers must run on a 64-bit version of PHP.
  This **does not** affect client applications but only the server itself.
  For more information, see the `announcement <https://github.com/nextcloud/server/issues/63411>`_.
- PHP 8.6 is now officially supported by Nextcloud.
- The list of officially supported databases has been updated:

  - MariaDB 13.2 is released as a new LTS version and is now supported by Nextcloud.
  - PostgreSQL 14 is end-of-life and no longer supported by Nextcloud.
    The minimum supported version of PostgreSQL is now 15 which will be removed in Nextcloud 37.
  - PostgreSQL 19 is released as a new LTS version and is now supported by Nextcloud.

External storage
----------------

- Creating and editing Local storages through the web interface and the API is now disabled by
  default. Existing Local storages keep working, and ``occ files_external:create`` can still
  create new ones. To allow it in the web interface again, set
  ``'files_external_allow_create_new_local' => true`` in ``config.php``.

Folder downloads with missing files
-----------------------------------

The ``archive_report_missing_files`` parameter is now enabled by default. Users can download a folder even if Nextcloud
cannot add some of its files to the archive. For example, the person who shared a file did not allow downloads, or
Nextcloud cannot read the file. The archive then lists these files in a ``missing_files.json`` file.

Before, Nextcloud refused the whole download if it contained a file that the user was not allowed to download. To keep
this behaviour, set ``'archive_report_missing_files' => false`` in ``config.php``.

See :ref:`partial-archive-downloads` for details.

App passwords
-------------

- Users can limit what an app password reaches and pick when it expires. App passwords that exist before the upgrade
  keep their access and don't expire. See :ref:`authentication-app-password-access`.
- Administrators can cap the lifetime of new app passwords and other permanent tokens with
  ``token_auth_max_lifetime``. See :ref:`authentication-app-password-expiry`.
