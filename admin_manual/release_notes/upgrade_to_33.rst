=======================
Upgrade to Nextcloud 33
=======================

System requirements
-------------------

* PHP 8.5 is now supported.
* PHP 8.2 is now deprecated but still supported.
* PHP 8.1 is no longer supported.
* Oracle 11g is no longer supported.
* PostgreSQL 13 is no longer supported.

If you configured restrictions on which domains can be contacted on the internet, you need to add connectivity.nextcloud.com to the allowlist, as it’s now used by default to test internet connectivity instead of www.nextcloud.com. You can also configure any other URL to use in the configuration instead. See :ref:`connections_to_remote_servers`.

Previews
--------

The preview provider for MP3 files, which reads cover images embedded in the files, is disabled by default for performance and stability reasons.
See :doc:`../configuration_files/previews_configuration` for details on how to enable or disable the preview provider.

Snowflake IDs
-------------

This version of Nextcloud ships with `Snowflake IDs <https://en.wikipedia.org/wiki/Snowflake_ID>`_. Those IDs include the creation time of object, a sequence ID and a server ID.
The server ID should now be configured in your config.php file or using environment variables. See `serverid in the configuration parameters <https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/config_sample_php_parameters.html#serverid>`_ for more information.

OpenMetrics endpoint
--------------------

Nextcloud 33 introduces a ``/metrics`` endpoint that can be integrated into every OpenMetrics (Prometheus) system.
For security, it only answers on localhost by default.

See :doc:`../configuration_monitoring/openmetrics` for more information about it.


Default user agent for outgoing requests changed
------------------------------------------------

Starting with this release, the default user agent for requests done by the instance was changed from ``Nextcloud Server Crawler`` to ``Nextcloud-Server-Crawler/X.Y.Z``, where ``X.Y.Z`` is the current server version.

TaskProcessing worker command
-----------------------------

Previously we instructed admins to run `occ background-job:worker <JobClass>` to speed up AI task processing. This recommendation has changed to running `occ taskprocessing:worker`, which handles parallel execution better. Make sure to update your setup.

See :doc:`../ai/overview` for more information about this.

Folder downloads with missing files
-----------------------------------

Starting with Nextcloud 33.0.13, users can download a folder even if Nextcloud cannot add some of its files to the
archive. For example, the person who shared a file did not allow downloads, or Nextcloud cannot read the file. The
archive then lists these files in a ``missing_files.json`` file. To turn this on, set
``'archive_report_missing_files' => true`` in ``config.php``. It is disabled by default.

Also starting with Nextcloud 33.0.13, the archive stays valid when reading a file fails, even if the parameter is
disabled. The affected file is incomplete in the archive.

See :ref:`partial-archive-downloads` for details.
