=======================
Security & setup checks
=======================

Nextcloud automatically checks for common setup issues that can affect
security, performance, or features such as file sync. Enabled apps may
provide additional checks.

Go to **Administration settings → Overview** to see the results. Address
errors first, then warnings. Review informational notices for suggestions
or for checks that were skipped or could not be completed.

.. TODO: Replace with up-to-date screenshot for v36+

.. figure:: ../images/security-setup-warning-1.png

You can also run the checks from the command line with ``occ setupchecks``
as your HTTP user (see :ref:`occ`).

.. note::
   Use the Overview page to verify changes that depend on the current web
   request, such as HTTPS detection, or on PHP settings used by the web
   server. The command uses PHP's CLI configuration and has no browser
   request to inspect.

This chapter groups selected checks by topic. Look up the check by name
and follow any relevant links shown in the result.

For app-specific checks, consult the app's documentation. If you still
need help, search or ask in the
`Nextcloud community help forum <https://help.nextcloud.com>`_.

.. sidebar:: Nextcloud Security Scanner

   The `Nextcloud Security Scan <https://scan.nextcloud.com>`_ is a separate
   external service recommended for publicly reachable instances. It supplements
   the built-in checks. See
   `Nextcloud releases security scanner to help protect private clouds <https://nextcloud.com/blog/nextcloud-releases-security-scanner-to-help-protect-private-clouds/>`_
   for additional details.

Security
--------

HTTPS access and URLs
^^^^^^^^^^^^^^^^^^^^^

Nextcloud checks both whether it detects the current web request as HTTPS and
whether it generates HTTPS URLs. Enable HTTPS and redirect HTTP traffic at
the web server or reverse proxy. See :ref:`use_https_label`,
:ref:`enabling_ssl_label` for Apache, or :doc:`../installation/nginx`.

If the browser already uses HTTPS but Nextcloud reports HTTP access or
generates HTTP URLs, verify that your reverse proxy is listed in
``trusted_proxies`` and sets ``X-Forwarded-Proto`` to the original request
scheme. If automatic detection still fails, see the ``overwriteprotocol``
and related settings in :doc:`reverse_proxy_configuration`. These settings
affect URL generation and protocol detection; they do not enable TLS.

Forwarded for headers
^^^^^^^^^^^^^^^^^^^^^

If Nextcloud reports incorrect reverse proxy headers, verify that
``trusted_proxies`` lists only your proxy addresses or ranges and that the
proxy sets the expected client IP header. Incorrect settings can let clients
spoof the IP address Nextcloud sees. See :doc:`reverse_proxy_configuration`.

HTTP headers
^^^^^^^^^^^^

The HTTP headers check lists headers that are missing or set incorrectly,
along with the expected values. In particular, it can report a missing or malformed
``Strict-Transport-Security`` header, or a ``max-age`` shorter than
``15552000`` seconds (180 days). Once HTTPS is working, configure HSTS at
the web server or proxy that serves HTTPS to clients. See
:ref:`enable-hsts-label`.

The built-in check sends a ``GET`` request to the heartbeat endpoint.
To inspect the same endpoint from outside your network, use
``curl -sS -D - -o /dev/null https://cloud.example.com/index.php/heartbeat``.
Adjust the URL for your installation, including any subdirectory. If the
check could not reach the server, see `Checks that cannot reach your server`_.

Random generator
^^^^^^^^^^^^^^^^

This error means PHP could not generate cryptographically secure random
data. Check the PHP error log and make sure the operating system's source
of randomness is available to the PHP process, including inside any
container or restricted environment.

Code integrity
^^^^^^^^^^^^^^

If files did not pass the integrity check, open **List of invalid files**
in the check result and follow :ref:`code_signing_fix_warning_label`.
After correcting the listed problems, use **Rescan**.

Network
-------

WebDAV endpoint
^^^^^^^^^^^^^^^

Nextcloud sends a ``PROPFIND`` request to ``/remote.php/webdav`` relative
to the installation URL. It accepts HTTP 207 (Multi-Status) or HTTP 401
(authentication required). A ``401`` passes this check but does not verify
authenticated file sync. If the check reports an unexpected response, verify
that the web server and reverse proxy route the request to Nextcloud and
allow ``PROPFIND``. Include the installation subdirectory, if any, when
testing the URL manually.

Service discovery (``.well-known`` URLs)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Nextcloud tests ``/.well-known/caldav``, ``/.well-known/carddav``,
``/.well-known/webfinger``, and ``/.well-known/nodeinfo`` at the root of the
host, even when Nextcloud is installed in a subdirectory. Use the path
reported by the check to find the relevant web server or proxy rule.
CalDAV and CardDAV should redirect to Nextcloud's ``remote.php/dav``
endpoint. WebFinger and NodeInfo must reach Nextcloud's handler; the check
looks for the ``X-NEXTCLOUD-WELL-KNOWN`` response header. See
:ref:`service-discovery-label`.

Checks that cannot reach your server
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The WebDAV, service discovery, and HTTP headers checks make requests from
the Nextcloud server to itself. A message saying that a check could not run
does not mean the public endpoint is broken. Verify that Nextcloud can
resolve and reach its own URL from the environment running PHP. Check
server-side DNS, firewall rules, and routing. Verify that the URL in
``overwrite.cli.url``, if set, points to this installation, and that
``trusted_domains`` includes the expected host. Test the public endpoint
separately.

If you configured an outbound ``proxy`` in ``config/config.php`` and it
cannot reach your Nextcloud instance, add the hostname of a directly
reachable instance URL to ``proxyexclude``. Keep the proxy configured for
other destinations, and add the hostname to any existing exclusions:

.. code-block:: php

   'proxyexclude' => ['cloud.example.com'],

See :doc:`config_sample_php_parameters` for details.

System
------

Memcache
^^^^^^^^

The "No memory cache has been configured" notice means ``memcache.local``
is not set. Installing a cache, or configuring only a distributed cache
or a cache for locking, does not clear this notice. For backend requirements
and configuration examples, see :doc:`caching_configuration`.

Transactional file locking
^^^^^^^^^^^^^^^^^^^^^^^^^^

Disabling transactional file locking is unsupported and can cause file
corruption. If you set ``'filelocking.enabled' => false`` in
``config/config.php``, remove that entry to restore the default. A notice
that the database is used for locking means locking is active; configuring
a locking memory cache can improve performance. See
:doc:`../configuration_files/files_locking_transactional`.

PHP
---

PHP getenv
^^^^^^^^^^

This check reports that ``getenv('PATH')`` returns an empty value in the
PHP environment running Nextcloud. If you use PHP-FPM, see
:ref:`php_fpm_tips_label` to pass ``PATH`` to the PHP-FPM pool.

Database
--------

Database transaction isolation level
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On databases other than SQLite, Nextcloud checks that its database
connection uses ``READ COMMITTED``. Other isolation levels can cause
problems when actions run in parallel. See :ref:`db-transaction-label`.

Database missing indices
^^^^^^^^^^^^^^^^^^^^^^^^

Nextcloud or an installed app can introduce optional indices to improve
performance. If the check reports missing indices, run
``occ db:add-missing-indices`` as your HTTP user. Adding indices can
temporarily reduce performance, so schedule the command for a quiet period
on busy installations. See :doc:`../occ_database`.
