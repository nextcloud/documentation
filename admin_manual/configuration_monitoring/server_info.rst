==============================
Server Info storage statistics
==============================

The Monitoring app (``serverinfo``) caches the number of files and storages.
By default, a background job refreshes these counts at a three-hour interval (10,800 seconds).
The refresh depends on your :doc:`background job schedule <../configuration_server/background_jobs_configuration>`.

Change the refresh interval
---------------------------

Set ``job_interval_storage_stats`` in seconds. The following command sets a one-hour interval (3,600 seconds).

.. code-block:: bash

   sudo -E -u www-data php occ config:app:set serverinfo job_interval_storage_stats \
     --type=integer --value=3600

Each refresh queries the database, so shorter intervals can increase database load.
To refresh the counts immediately, see :ref:`serverinfo_storage_statistics_command`.
