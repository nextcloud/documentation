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
