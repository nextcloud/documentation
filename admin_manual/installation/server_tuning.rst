=============
Server tuning
=============

This page collects configuration changes that can improve the performance of
your Nextcloud server. Most items only require editing a configuration file or
installing a package, while a few involve additional services. Start with the
ones that match your setup and revisit the rest as your instance grows.

Using cron to perform background jobs
-------------------------------------

See :doc:`../configuration_server/background_jobs_configuration` for a description and the
benefits.

Reducing system load
--------------------

High system load will slow down Nextcloud and may also lead to other unwanted
side effects. To reduce load, you should first identify the source of the problem.
Tools such as htop, iotop, `netdata <https://my-netdata.io>`_, or
`glances <https://nicolargo.github.io/glances/>`_
can help you identify the process or drive that slows down your system.
First, make sure that you have installed and assigned enough RAM. Minimize swap
usage as much as possible, as excessive swapping can severely degrade performance.
If you run your database inside a VM, use a dedicated block device for database storage
rather than storing it inside the VM's disk image file, to reduce latency caused by
multiple abstraction layers.

.. _caching:

Log Levels
----------

Verify the ``loglevel`` in your ``config.php`` file. The default log level is
set to ``2`` (WARN) in new installations. Sometimes this parameter is inadvertently
left at the DEBUG level (``0``) after troubleshooting. In some older installations, this
parameter may also be something other than the default. Use ``0`` (DEBUG)
when you have a problem to diagnose, and then reset your log level to a
less-verbose level. DEBUG outputs a lot of information, and can affect your
server performance.

Debug Mode
----------

Verify that ``debug`` is set to ``false`` in your ``config.php`` file. The default is ``false`` in new
installations (or when not specified). While similar to the DEBUG logging level, this option
also disables various optimizations (to facilitate easier debugging) and generates additional
debug output both at the browser level and server-side. It should not be enabled in production
environments except during isolated troubleshooting.

Caching
-------

Caching improves performance by storing data, code, and other objects in memory. Memory caching is not enabled by default because it requires optional extensions (such as APCu) and/or system components (e.g., Redis). Although these add-ons are generally not challenging to install and activate—at least in single-server deployments—you must install them before enabling their use in Nextcloud. See :doc:`../configuration_server/caching_configuration` for guidance.

Compression
-----------

Enabling compression in your web server for JavaScript, CSS, and SVG files improves performance
because less data is transferred to clients.

Replacing SQLite
----------------

SQLite is a suitable database for some use cases, but using MariaDB, MySQL, or PostgreSQL can be
more beneficial with Nextcloud.

If you do not select a database at installation time, SQLite is used by default because it does not require
any external components.

However, MySQL/MariaDB or PostgreSQL are generally recommended for Nextcloud because of the
`performance limitations of SQLite with highly concurrent applications
<https://www.sqlite.org/whentouse.html>`_, like Nextcloud.

If your installation is already running on
SQLite, you can convert to MySQL or MariaDB using the steps provided in
:doc:`../configuration_database/db_conversion`.

See the section :doc:`../configuration_database/linux_database_configuration` for instructions
on configuring Nextcloud for MySQL or MariaDB.

Tuning your database
--------------------

Databases are not plug-and-play. They benefit not only from basic configuration for compatibility
with Nextcloud, but also from tuning within the environment in which they are deployed. This
tuning should be based on your hardware, storage, usage patterns, underlying operating system,
priorities, and other factors.

For more details and help tuning your database:

- `MariaDB – Optimization and Tuning <https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/>`_
- `PostgreSQL – Resource Consumption <https://www.postgresql.org/docs/17/runtime-config-resource.html>`_
- `PostgreSQL – Tuning Your PostgreSQL Server <https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server>`_

Using Redis-based transactional file locking
--------------------------------------------

Transactional File Locking uses the database as the default backend. This places
additional load on your database. See the section
:doc:`../configuration_files/files_locking_transactional` for instructions on
configuring Nextcloud to use Redis-based Transactional File Locking.

TLS / encryption app
--------------------

TLS (HTTPS) and file encryption/decryption can be offloaded to a processor's
AES-NI extension. This can both speed up these operations while lowering
processing overhead. This requires a processor with the `AES-NI instruction set
<https://wikipedia.org/wiki/AES_instruction_set>`_.

Here are some examples of how to check if your CPU/environment supports the
AES-NI extension:

* For each CPU core present: ``grep flags /proc/cpuinfo`` or as a summary for
  all cores: ``grep -m 1 '^flags' /proc/cpuinfo``. If the result contains
  ``aes``, the extension is present.

* For Intel processors, you can search the Intel ARK database to check if your CPU supports AES-NI. Use the `Intel Processor Feature Filter
  <https://ark.intel.com/MySearch.aspx?AESTech=true>`_, filtering by "AES New Instructions".

* For versions of openssl >= 1.0.1, AES-NI does not work via an engine and
  will not show up in the ``openssl engine`` command. It is active by default
  on supported hardware. You can check the OpenSSL version via ``openssl
  version -a``.

* If your processor supports AES-NI but it does not show up via ``grep`` or
  ``coreinfo``, it may be just be disabled in the BIOS. Check your BIOS settings.

* If your environment runs virtualized, check the virtualization vendor for
  support.

Enable HTTP/2 for faster loading
--------------------------------

HTTP/2 has `huge speed improvements <https://www.troyhunt.com/i-wanna-go-fast-https-massive-speed-advantage/>`_ over HTTP with multiple requests. Most `browsers already support HTTP/2 over TLS (HTTPS)`.

Tune PHP-FPM
------------

PHP-FPM is required for Nginx setups and is widely used with Apache as well. Its default
configuration is extremely conservative: the default pool has ``pm.max_children = 5``, which
limits Nextcloud to five simultaneous PHP requests and is a common cause of gateway timeouts,
slow page loads, and sync client errors under any real load.

Process manager modes
^^^^^^^^^^^^^^^^^^^^^

The ``pm`` directive controls how PHP-FPM manages its worker processes:

``dynamic``
  Keeps between ``pm.min_spare_servers`` and ``pm.max_spare_servers`` idle workers alive,
  up to a ceiling of ``pm.max_children``. Good default for most Nextcloud installations:
  balances RAM efficiency with burst capacity. Set ``pm.min_spare_servers`` high enough
  that sync-client poll bursts do not stall waiting for new processes to spawn.

``static``
  Always keeps exactly ``pm.max_children`` processes running. Highest memory use,
  lowest latency. Use on dedicated servers with predictable load. Always set
  ``pm.max_requests`` to recycle workers and prevent memory leaks.

``ondemand``
  Spawns a worker only when a request arrives; kills idle workers after
  ``pm.process_idle_timeout`` (default ``10s``). Lowest memory use but adds
  cold-start latency on every burst. Not recommended for Nextcloud: desktop and
  mobile clients poll every 30 seconds, repeatedly triggering cold starts.

Key parameters
^^^^^^^^^^^^^^

``pm.max_children``
  Maximum (or fixed, under ``static``) number of simultaneous worker processes.
  This is the most important value to tune. If all workers are busy, new requests
  queue up; a full queue produces 502/504 errors.

  Estimate it from available RAM::

    pm.max_children = floor(available_RAM_for_PHP / average_worker_RSS)

  Measure the average RSS of a running pool::

    ps --no-headers -o rss -C php-fpm | awk '{sum+=$1; count++} END {if (count>0) print sum/count/1024 " MiB"; else print "No php-fpm processes found"}'

  A typical Nextcloud worker uses **50–100 MiB** (more if Imagick or LDAP is loaded).
  Leave headroom for the OS, web server, database, and cache. Setting ``pm.max_children``
  too high causes swapping, which is worse than queuing.

``pm.start_servers`` *(dynamic only)*
  Workers started at FPM boot. Defaults to
  ``(pm.min_spare_servers + pm.max_spare_servers) / 2`` if not set.

``pm.min_spare_servers`` / ``pm.max_spare_servers`` *(dynamic only)*
  Range of idle workers kept warm. For Nextcloud, keep ``pm.min_spare_servers``
  high enough to absorb a sync-client burst without spawning new processes::

    pm.min_spare_servers = 4    # adjust upward for many connected clients
    pm.max_spare_servers = 16

``pm.max_requests``
  Recycle a worker after this many requests. ``0`` means never recycle.
  Setting a value of ``500``–``1000`` guards against slow memory growth from
  leaky extensions (Imagick, LDAP, SAML XML parsers). Essential under ``static``
  mode.

``pm.process_idle_timeout`` *(ondemand only)*
  How long an idle worker lives before being killed. Default: ``10s``.

Example configuration
^^^^^^^^^^^^^^^^^^^^^

A starting point for ``dynamic`` mode on a server with 2 GB of RAM dedicated to PHP
(adjust ``pm.max_children`` based on your measured worker RSS):

.. code-block:: ini

   pm = dynamic
   pm.max_children = 30
   pm.start_servers = 8
   pm.min_spare_servers = 4
   pm.max_spare_servers = 16
   pm.max_requests = 500

Use the `PHP-FPM process calculator <https://spot13.com/pmcalculator/>`_ as a
cross-check for your values.

Slow log
^^^^^^^^

Enable the slow log to identify PHP scripts that are taking too long:

.. code-block:: ini

   slowlog = /var/log/php-fpm-slow.log
   request_slowlog_timeout = 5s

Each entry records the full PHP backtrace of the slow request. This is the
fastest way to find the root cause of gateway timeouts and sluggish pages.

Troubleshooting
^^^^^^^^^^^^^^^

**502 Bad Gateway**
  All ``pm.max_children`` workers are busy. Increase ``pm.max_children`` if RAM
  allows. Enable the slow log to check whether a slow query is tying up workers.
  Also check that a ``request_terminate_timeout`` is not killing workers mid-request.

**504 Gateway Timeout**
  A worker is running but not responding within the web server's upstream timeout
  (nginx ``fastcgi_read_timeout``, Apache ``ProxyTimeout``). Common Nextcloud causes:
  large file operations, slow database queries during sync, or PROPFIND over large
  directory trees. Use the slow log to identify the bottleneck.

**Memory grows over time**
  Memory leaks can occur in worker processes. Common culprits include libraries that manage external resources (like Imagick for image processing). Use the slow log and RSS monitoring to identify which requests cause growth.
  Set ``pm.max_requests = 500`` to recycle them before they grow too large.

**Slow first request after idle**
  ``pm = ondemand`` or ``pm.min_spare_servers`` too low. Switch to ``pm = dynamic``
  and raise ``pm.min_spare_servers``.

After any configuration change, reload PHP-FPM — changes do not take effect until you do:

.. code-block:: bash

   sudo systemctl reload php8.3-fpm   # Debian/Ubuntu — adjust version as needed
   sudo systemctl reload php-fpm      # RHEL/Fedora

For pool configuration details (environment variables, upload sizes, Unix socket vs TCP),
see :ref:`php_fpm_tips_label` in the installation guide.

Enable PHP OPcache
------------------

The `OPcache <https://www.php.net/manual/en/book.opcache.php>`_ improves the performance of PHP applications by caching precompiled bytecode.

Revalidation
^^^^^^^^^^^^

OPcache revalidation in PHP handles changes made to PHP application code stored on disk. Code changes occur whenever:

- Nextcloud or a Nextcloud app is upgraded
- a configuration change is made (e.g. when ``config.php`` is modified)

Nextcloud, as much as possible, handles cache revalidation internally when required. However, this is not foolproof. In a default PHP environment, revalidation is enabled, and cached scripts are checked for changes on disk every ``2`` seconds. In many environments, these default values are reasonable and may never need to be changed.

However, the revalidation frequency can be adjusted and may *potentially* enhance performance. We make no recommendations here about appropriate values for revalidation (other than the PHP defaults).

.. danger::
    Increasing the time between revalidations (or disabling it completely) means that changes to scripts, including ``config.php``, will take longer to become active (or may never do so if revalidation is disabled completely). Increasing the interval also raises the risk of transient server and application upgrade problems and prevents the proper toggling of maintenance mode.

.. warning::
    If you adjust these parameters, you are more likely to need to restart/reload your web server (``mod_php``) or PHP-FPM after making configuration changes or performing upgrades. If you forget to do so, you may experience unusual behavior due to a mismatch between what is on disk and what is in memory. These may appear to be bugs, but will go away as soon as you restart/reload ``mod_php`` / fpm.

To change the default from ``2`` and check for changes on disk at most every ``60`` seconds, add the following setting to your ``php.ini`` file:

.. code:: ini

  opcache.revalidate_freq = 60

Any Server/app upgrades or changes to ``config.php`` will then require restarting PHP (or otherwise manually clearing the cache or invalidating this particular script).

.. warning::
   Please do not report bugs or odd behavior after upgrading Nextcloud or Nextcloud apps until after you've
   restarted mod_php/fpm (to confirm the issue is not caused by local revalidation configuration).

Sizing
^^^^^^

If any OPcache size limit exceeds 90% of its allocated size, the admin panel will show a related warning and suggest changes.

For more details, check the `official PHP documentation <https://php.net/manual/en/opcache.configuration.php>`_. To monitor OPcache usage and clear individual or all cache entries, you can use `opcache-gui <https://github.com/amnuts/opcache-gui>`_.

.. _opcache_preloading_label:

Preloading
^^^^^^^^^^

.. versionadded:: 36.0.0

PHP can load the core classes of Nextcloud once when it starts, instead of in every request. This saves processor
time in every request that is handled by PHP-FPM. Preloading is optional. Only use it if you can restart PHP-FPM after
every change of the Nextcloud code.

Nextcloud ships a script for this. Add it to the PHP configuration of **PHP-FPM only**, not to the one of the command
line. On Debian and Ubuntu this is for example ``/etc/php/8.3/fpm/conf.d/99-nextcloud-preload.ini``. Adjust the path and
the user name to your system:

.. code-block:: ini

  opcache.preload = /var/www/nextcloud/lib/preload.php
  opcache.preload_user = www-data
  opcache.memory_consumption = 256
  opcache.interned_strings_buffer = 32

``opcache.preload_user`` is required if PHP-FPM is started as ``root``, which is the default on most systems. The
preloaded classes need about 40 MiB of the OPcache memory. The values above are a starting point, see `Sizing`_. Leave
out the last two lines if you already use higher values, because this file overrides them.

On Red Hat Enterprise Linux, PHP-FPM and the command line share the files in ``/etc/php.d``. Also add
``opcache.enable_cli = 0`` to your file there. Otherwise every ``php`` command loads the script. This makes the command
slower, and it fails if its user cannot read the files of Nextcloud. The settings have no effect in the pool
configuration, for example ``/etc/php-fpm.d/www.conf``.

Restart PHP-FPM to apply the change::

  sudo systemctl restart php8.3-fpm

.. warning::
   Preloaded classes stay in memory until PHP-FPM is restarted or reloaded. OPcache does not check them for changes, and
   clearing the cache does not remove them. Restart PHP-FPM each time after the files of Nextcloud were replaced, and
   before you continue with the web based upgrade.

   If PHP still has the classes of another version, Nextcloud answers all web requests with the status code ``503`` and
   asks for a restart. The setup checks in the **Overview** page of the administration settings show a warning if the
   code was changed without a new version, for example by a patch.

Please note:

- All pools of a PHP-FPM service share the preloaded classes. Use a separate PHP-FPM service for each Nextcloud
  installation, and for other PHP applications. A second Nextcloud installation in the same service answers all web
  requests with the status code ``503``, even after a restart.
- Do not use preloading if the PHP-FPM pool uses ``chroot``, for example on OpenBSD. PHP then sees the files of
  Nextcloud under another path, so all web requests are answered with the status code ``503``, even after a restart.
- Apps are not preloaded, so preloading does not require a restart of PHP-FPM after you install, update or disable an
  app. If you changed the `Revalidation`_ settings, you still need to restart it.
- If a class cannot be preloaded, PHP writes a warning and loads the class when it is needed. If PHP-FPM does not start,
  for example because the script does not exist, remove ``opcache.preload`` until the problem is solved. You find both
  messages in the system journal, not in the log of PHP-FPM. To read it on Debian and Ubuntu, run for example
  ``journalctl -u php8.3-fpm``.
- If an app contains its own copy of a preloaded library, PHP uses the copy of the server. If an app only fails while
  preloading is enabled, remove ``opcache.preload`` and report the problem to the developers of the app.
- Preloading can be combined with the `JIT`_ compiler.

Comments
^^^^^^^^

.. NOTE: This is more a troubleshooting item than a tuning one IMO

Nextcloud strictly requires code comments to be preserved in opcode, which is the default. If your PHP settings have changed, ensure the following is set in your ``php.ini``:

.. code:: ini

  opcache.save_comments = 1

JIT
^^^

PHP ships with a JIT compiler that can be enabled on x86 platforms to benefit any CPU-intensive apps you might be running. To enable a tracing JIT with all optimizations, add to your ``php.ini``:

.. code:: ini

  opcache.jit = 1255
  opcache.jit_buffer_size = 8M

.. note::

    Most Nextcloud instances use less than 2 MiB of the configured JIT buffer size, so 8 MiB is generally sufficient.
    The overall OPcache usage, however, increases by a larger margin. The PHP parameter ``opcache.memory_consumption``
    might need to be raised in some cases. JIT buffer usage can be monitored with
    `opcache-gui <https://github.com/amnuts/opcache-gui>`_ as well.

Previews
--------

It is possible to speed up preview generation using an
external microservice: `Imaginary <https://github.com/h2non/imaginary>`_.

.. warning::

   Imaginary is currently incompatible with server-side encryption.
   See https://github.com/nextcloud/server/issues/34262

We strongly recommend running our custom Docker image, which is more up to date than the official image.
You can find the image at `<https://ghcr.io/nextcloud-releases/aio-imaginary>`_. When running it, map a port by adding `-p <port>:9000` to the `docker run` command (or Compose equivalent), e.g.

.. code::

  docker run -d -p 9000:9000 --name nextcloud_imaginary --restart always ghcr.io/nextcloud-releases/aio-imaginary:latest

Ensure the service is only accessible from your internal servers. Then, configure
Nextcloud to use Imaginary by editing your ``config.php`` file:

.. code:: php

    'enabledPreviewProviders' => [
        'OC\Preview\TXT',
        'OC\Preview\MarkDown',
        'OC\Preview\OpenDocument',
        'OC\Preview\Krita',
        'OC\Preview\Imaginary',
    ],
    'preview_imaginary_url' => 'http://<url of imaginary>:<port>',

.. warning::

   Make sure to start Imaginary with the ``-return-size`` command line parameter. Otherwise, there will be a
   minor performance impact. The flag requires a recent version of Imaginary (newer than v1.2.4).
   Also, if running Imaginary in Docker, ensure to add the Docker container capability ``SYS_NICE``
   via ``--cap-add=sys_nice`` (Docker CLI) or ``cap_add: - SYS_NICE`` (Docker Compose), as it is
   required by Imaginary to generate HEIC previews. This is not applicable when running Imaginary
   outside of Docker.

.. note::

    For large instances, follow `Imaginary's scalability recommendation <https://github.com/h2non/imaginary#scalability>`_.

Settings
^^^^^^^^

To set the preview format for Imaginary (default is jpeg), add to your ``config.php``:

::

    'preview_format' => 'webp',

To set an API key for Imaginary:

::

    'preview_imaginary_key' => 'secret',

The default WebP quality setting for preview images is '80'. Change this with:

::

  occ config:app:set preview webp_quality --value="30"
