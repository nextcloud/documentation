========================
Configuration Parameters
========================

Introduction
------------

Nextcloud uses ``config/config.php`` as its main configuration file. This file controls
various fundamental aspects of server operations. It is typically modified as part of initial
deployment, when troubleshooting, and when making adjustments to surrounding infrastructure.

This is a required file for all Nextcloud deployments and thus it is critical for Nextcloud
administrators to be familiar with managing it.

This section of the *Administration Manual* documents how to adjust this essential file,
certain special characteristics of the ``config/`` directory, and all of the supported
parameters that can be specified in a ``config/config.php`` file.

.. note:: While ``config/config.php`` is a required file, many Nextcloud or Nextcloud app
   settings are managed elsewhere and thus not included in it. These settings are typically
   managed via individual apps.

Loading
-------

Configuration files located in ``config/`` are parsed automatically when Nextcloud
starts up. They are also checked for changes periodically (approximately every two seconds
in a standard PHP environment running with default *OPcache* settings; approximately every
sixty seconds in many pre-packaged Nextcloud installation methods).

The ``config/config.php`` file may be supplemented by additional ``*.config.php`` files
placed in the ``config/`` directory (if appropriately named and formatted).

.. danger:: Be cautious when naming or creating backup copies of your active
   ``config/config.php``. If a backup is located within ``config/`` and is named
   ``(ANYTHING).config.php``, it will be loaded as part of your live configuration
   and override your ``config/config.php`` values!

.. tip:: If your configuration changes don't seem to be taking effect, check: (a) your PHP opcache
   configuration; (b) for additional ``*.config.php`` files located in ``config/``; (c) the documentation
   for your Nextcloud installation method/package; (d) the output of ``occ config:list system``.

Format
------

The short answer is that ``config/`` files are plain text files with some special formatting
requirements for different types of parameters and values. This makes it extensible and easy for
Nextcloud to interact with. It also makes it easy for administrators to view with any text viewer
and from the command-line.

Technically these configuration files are PHP files containing a special (to Nextcloud) PHP array
called ``$CONFIG``. This array consists of various Nextcloud specific "key-value" pairs (in some cases
arrays themselves). Each pair has the form ``key => value`` and is comma-separated.

Types of Values
^^^^^^^^^^^^^^^

Strings:

* ``"thisIsAnImportantValue"``
* Note: These must be either single or double quoted - i.e. ``"string"`` or ``'string'``.
* Note: IP addresses are considered strings.
* Examples:
   - ``'logo_url' => 'https://example.org',``
   - ``'versions_retention_obligation' => 'auto, D',``
   - ``'logtimezone' => 'Europe/Berlin',``

Boolean:

* ``true`` or ``false``
* Note: These should **not** be surrounded by quote marks within the configuration file itself.
* Examples:
   - ``'session_keepalive' => true,``
   - ``'hide_login_form' => false,``

Numerical:

* ``12``
* This includes both integers and floating point numbers.
* Note: These should **not** be surrounded by quote marks within the configuration file itself.
* Examples:
   - ``'loglevel' => 2,``
   - ``'session_lifetime' => 60 * 60 * 24,``

Arrays of any of the above types:

* ``[ 'value1', 'value2' ]``
* All value types (including other arrays) can be included in arrays.
* Note: Only some parameters support array style values.
* Examples:
   - ``'connectivity_check_domains' => [ 'www.nextcloud.com', 'www.eff.org', ],``
   - ``'enabledPreviewProviders' => [ 'OC\Preview\BMP', 'OC\Preview\GIF', 'OC\Preview\JPEG', ],``

.. tip:: Nextcloud attempts to remedy some value type/formatting mistakes, but this is not foolproof.
   Use the correct formatting (for the type of value in question) to avoid unexpected results arising
   from values being cast in unexpected ways.

Modifying
---------

Parameters may be modified in a standard text editor (i.e. via the command-line or externally
then re-uploaded). They may also, in most cases, be modified using the commands in
the ``occ config:system:*`` namespace.

.. tip:: Incorrectly formatted ``key => value`` entries (or incorrectly specified values) may
   not generate immediate errors or problems (such as parsing / syntax errors), but may still
   lead to unexpected and undesirable results. Review your fully parsed (by PHP) configuration
   by using the command ``occ config:list system`` and/or ``occ config:list system --private``
   to identify anything unexpected.

Defaults
--------

Nextcloud creates a base ``config/config.php`` file at installation time containing the most
essential parameters for operations. These values are a mixture of auto-generated and drawn from
information provided by the administrator at installation time.

The file ``config/config.sample.php`` lists all the parameters within Nextcloud that can be
specified in ``config/`` files, along with example and default values for each. The content of
that sample configuration file is included :ref:`below<config-php-sample>` for ease of reference
and alongside additional context.

.. tip:: Only add parameters to ``config/config.php`` that you wish to modify.

.. danger:: Do not copy everything from ``config/config.sample.php`` into your own
   ``config/config.php``! Besides being unnecessary, it will break things and possibly even
   require re-installation.

Multiple/Merged Configuration Files
-----------------------------------

Nextcloud supports loading configuration parameters from multiple files. You can add arbitrary
files ending with ``.config.php*`` (i.e. ``*.config.php``) in the ``config/`` directory. The values
in these files take precedence over ``config/config.php``. This allows you to easily create and
manage custom configurations, or to divide a large complex configuration file into a set of smaller files.
These custom files are not overwritten by Nextcloud.

For example, you could place your email server configuration in ``config/email.config.php`` and
whatever parameters you specify in it will be merged with your ``config/config.php``.

.. note:: The values in these additional configuration files **always** take precedence over
   ``config/config.php``.

.. tip:: To view your fully merged configuration (i.e. incorporating all config files), use
   ``occ config:list system`` and/or ``occ config:list system --private``.

.. danger:: Be cautious when naming or creating backup copies of your active
   ``config/config.php``. If a backup config file is located within ``config/`` and happens to be
   named ``(ANYTHING).config.php``, it will be loaded as part of your live configuration and override
   your ``config/config.php`` values!

Environment Variables
---------------------

The ``NEXTCLOUD_CONFIG_DIR`` environment variable overrides the default config directory path.
When set, Nextcloud loads ``config.php`` (and any ``*.config.php`` files) from that path instead
of the ``config/`` directory inside the webroot.

.. code-block:: bash

   NEXTCLOUD_CONFIG_DIR=/etc/nextcloud php /var/www/nextcloud/cron.php

This is useful for:

- Moving ``config.php`` outside the webroot as a hardening measure — credentials are not
  accessible via HTTP even if directory listing is enabled or misconfigured.
- Running multiple Nextcloud instances that share a single codebase but require separate
  config directories.

.. note:: ``NEXTCLOUD_CONFIG_DIR`` must be set for **both** the web server process and any CLI
   invocations (``occ``, cron jobs). Set it in your web server virtual host configuration and
   in the shell environment used for CLI work.

.. seealso:: :ref:`harden_config_dir` in the hardening guide for a deployment recommendation.

Examples
--------

These are some examples of the content of typical ``config/config.php`` files immediately after
a basic installation of Nextcloud.

When you use SQLite as your Nextcloud database, your ``config.php`` looks like
this after installation. The SQLite database is stored in your Nextcloud
``data/`` directory::

  <?php
  $CONFIG = array (
    'instanceid' => 'occ6f7365735',
    'passwordsalt' => '2c5778476346786306303',
    'trusted_domains' =>
    array (
      0 => 'localhost',
      1 => 'studio',
    ),
    'datadirectory' => '/var/www/nextcloud/data',
    'dbtype' => 'sqlite3',
    'version' => '7.0.2.1',
    'installed' => true,
  );

.. note:: SQLite is a simple, lightweight embedded database that is fine for testing
   and simple installations, but production environments you should use MySQL/MariaDB,
   Oracle, or PosgreSQL.

This example is from a new Nextcloud installation using MariaDB::

  <?php
  $CONFIG = array (
    'instanceid' => 'oc8c0fd71e03',
    'passwordsalt' => '515a13302a6b3950a9d0fdb970191a',
    'trusted_domains' =>
    array (
      0 => 'localhost',
      1 => 'studio',
      2 => '192.168.10.155'
    ),
    'datadirectory' => '/var/www/nextcloud/data',
    'dbtype' => 'mysql',
     'version' => '7.0.2.1',
    'dbname' => 'nextcloud',
    'dbhost' => 'localhost',
    'dbtableprefix' => 'oc_',
    'dbuser' => 'oc_carla',
    'dbpassword' => '67336bcdf7630dd80b2b81a413d07',
    'installed' => true,
  );


.. The following section is auto-generated from
.. https://github.com/nextcloud/server/blob/master/config/config.sample.php
.. Do not edit this file; edit the source file in core
.. DEFAULT_SECTION_START


Default Parameters
------------------

These parameters are configured by the Nextcloud installer, and are required
for your Nextcloud server to operate.


instanceid
^^^^^^^^^^


::

    'instanceid' => '',

This is a unique identifier for your Nextcloud installation, created
automatically by the installer. This example is for documentation only,
and you should never use it because it will not work. A valid ``instanceid``
is created when you install Nextcloud.

serverid
^^^^^^^^


::

    'serverid' => -1,

This is a unique identifier for your server.

It is useful when your Nextcloud instance is using different PHP servers.
Once it's set it shouldn't be changed.

Value must be an integer, comprised between 0 and 511.

When config.php is shared between different servers, this value should be overridden with "NC_serverid=<int>" on each server.
Note that it must be overridden for CLI and for your webserver.

Example for CLI: NC_serverid=42 occ config:list system

passwordsalt
^^^^^^^^^^^^


::

    'passwordsalt' => '',

The salt used to hash all passwords, auto-generated by the Nextcloud
installer. (There are also per-user salts.) If you lose this salt, you lose
all your passwords. This example is for documentation only, and you should
never use it.

.. deprecated:: 9.0.0 This salt is deprecated and only used for legacy-compatibility, developers should *NOT* use this value for anything nowadays.

secret
^^^^^^


::

    'secret' => '',

Secret used by Nextcloud for various purposes, e.g., to encrypt data. If you
lose this string, there will be data corruption.

trusted_domains
^^^^^^^^^^^^^^^


::

    'trusted_domains' => [
            'demo.example.org',
            'otherdomain.example.org',
            '10.111.112.113',
            '[2001:db8::1]'
        ],

Your list of trusted domains that users can log into. Specifying trusted
domains prevents host header poisoning. Do not remove this, as it performs
necessary security checks.

You can specify:

- The exact hostname of your host or virtual host, e.g. ``demo.example.org``.
- The exact hostname with permitted port, e.g. ``demo.example.org:443``. This disallows all other ports on this host
- Use ``*`` as a wildcard, e.g., ``ubos-raspberry-pi*.local`` will allow ``ubos-raspberry-pi.local`` and ``ubos-raspberry-pi-2.local``
- The IP address with or without permitted port, e.g. ``[2001:db8::1]:8080`` Using TLS certificates where ``commonName=<IP address>`` is deprecated

cookie_domain
^^^^^^^^^^^^^


::

    'cookie_domain' => '',

The validity domain for cookies, for example ``''`` (cookies will be sent only
the domain that defined it, e.g. ``'demo.example.org'``), ``'demo.example.org'``
(cookies will be valid for the domain and all subdomains), ...

Defaults to ``''`` (safe option)

datadirectory
^^^^^^^^^^^^^


::

    'datadirectory' => '/var/www/nextcloud/data',

Where user files are stored. The SQLite database is also stored here, when
you use SQLite.

Default to ``data/`` in the Nextcloud directory.

version
^^^^^^^


::

    'version' => '',

The current version number of your Nextcloud installation. This is set up
during installation and update, so you shouldn't need to change it.

dbtype
^^^^^^


::

    'dbtype' => 'sqlite3',

Identifies the database used with this installation. See also config option
``supportedDatabases``

Available:
 - sqlite3 (SQLite3)
 - mysql (MySQL/MariaDB)
 - pgsql (PostgreSQL)

Defaults to ``sqlite3``

dbhost
^^^^^^


::

    'dbhost' => '',

Your host server name, for example ``localhost``, ``hostname``,
``hostname.example.com``, or the IP address.

To specify a port, use ``hostname:####``; for IPv6 addresses, use the URI notation ``[ip]:port``.
To specify a Unix socket, use ``localhost:/path/to/directory/containing/socket`` or
``:/path/to/directory/containing/socket``, e.g., ``localhost:/run/postgresql/``.

dbname
^^^^^^


::

    'dbname' => 'nextcloud',

The name of the Nextcloud database, which is set during installation. You
should not need to change this.

dbuser
^^^^^^


::

    'dbuser' => '',

The user that Nextcloud uses to write to the database. This must be unique
across Nextcloud instances using the same SQL database. This is set up during
installation, so you shouldn't need to change it.

dbpassword
^^^^^^^^^^


::

    'dbpassword' => '',

The password for the database user. This is set up during installation, so
you shouldn't need to change it.

dbtableprefix
^^^^^^^^^^^^^


::

    'dbtableprefix' => 'oc_',

Prefix for the Nextcloud tables in the database.

Default to ``oc_``

dbpersistent
^^^^^^^^^^^^


::

    'dbpersistent' => '',

Enable persistent connections to the database.

This setting uses the ``persistent`` option from Doctrine DBAL, which in turn
uses the PDO::ATTR_PERSISTENT option from the PDO driver.

dbreplica
^^^^^^^^^


::

    'dbreplica' => [
            ['user' => 'nextcloud', 'password' => 'password1', 'host' => 'replica1', 'dbname' => ''],
            ['user' => 'nextcloud', 'password' => 'password2', 'host' => 'replica2', 'dbname' => ''],
        ],

Specify read-only replicas to be used by Nextcloud when querying the database

db.log_request_id
^^^^^^^^^^^^^^^^^


::

    'db.log_request_id' => false,

Add request ID to the database query in a comment.

This can be enabled to assist in mapping database logs to Nextcloud logs.

installed
^^^^^^^^^


::

    'installed' => false,

Indicates whether the Nextcloud instance was installed successfully; ``true``
indicates a successful installation, and ``false`` indicates an unsuccessful
installation.

Defaults to ``false``

.. DEFAULT_SECTION_END
.. Generated content above. Don't change this.

.. _config-php-sample:

.. Generated content below. Don't change this.
.. ALL_OTHER_SECTIONS_START


User Experience
---------------

These optional parameters control some aspects of the user interface. Default
values, where present, are shown.


default_language
^^^^^^^^^^^^^^^^


::

    'default_language' => 'en',

This sets the default language on your Nextcloud server, using ISO_639-1
language codes such as ``en`` for English, ``de`` for German, and ``fr`` for
French. The default_language parameter is only used when the browser does
not send any language, and the user hasn’t configured their own language
preferences.

Nextcloud has two distinguished language codes for German, ``de`` and ``de_DE``.
``de`` is used for informal German and ``de_DE`` for formal German. By setting
this value to ``de_DE``, you can enforce the formal version of German unless
the user has chosen something different explicitly.

Defaults to ``en``

force_language
^^^^^^^^^^^^^^


::

    'force_language' => 'en',

With this setting, a language can be forced for all users. If a language is
forced, the users are also unable to change their language in the personal
settings. If users shall be unable to change their language, but users have
different languages, this value can be set to ``true`` instead of a language
code.

Defaults to ``false``

default_locale
^^^^^^^^^^^^^^


::

    'default_locale' => 'en_US',

This sets the default locale on your Nextcloud server, using ISO_639
language codes such as ``en`` for English, ``de`` for German, and ``fr`` for
French, and ISO-3166 country codes such as ``GB``, ``US``, ``CA``, as defined
in RFC 5646. It overrides automatic locale detection on public pages like
login or shared items. User's locale preferences configured under "personal
-> locale" override this setting after they have logged in.

Defaults to ``en``

reduce_to_languages
^^^^^^^^^^^^^^^^^^^


::

    'reduce_to_languages' => [],

With this setting, it is possible to reduce the languages available in the
language chooser. The languages have to be set as array values using ISO_639-1
language codes such as ``en`` for English, ``de`` for German, etc.

For example: Set to ``['de', 'fr']`` to only allow German and French languages.

default_phone_region
^^^^^^^^^^^^^^^^^^^^


::

    'default_phone_region' => 'GB',

This sets the default region for phone numbers on your Nextcloud server,
using ISO 3166-1 country codes such as ``DE`` for Germany, ``FR`` for France, …
It is required to allow inserting phone numbers in the user profiles starting
without the country code (e.g., +49 for Germany).

No default value!

force_locale
^^^^^^^^^^^^


::

    'force_locale' => 'en_US',

With this setting, a locale can be forced for all users. If a locale is
forced, the users are also unable to change their locale in the personal
settings. If users shall be unable to change their locale, but users have
different languages, this value can be set to ``true`` instead of a locale
code.

Defaults to ``false``

default_timezone
^^^^^^^^^^^^^^^^


::

    'default_timezone' => 'Europe/Berlin',

This sets the default timezone on your Nextcloud server, using IANA
identifiers like ``Europe/Berlin`` or ``Pacific/Auckland``. The default
timezone parameter is only used when the timezone of the user cannot be
determined.

Defaults to ``UTC``

knowledgebaseenabled
^^^^^^^^^^^^^^^^^^^^


::

    'knowledgebaseenabled' => true,

Controls the visibility of the "Help & privacy" navigation entry for
signed-in users. Set to ``false`` to hide it.

Defaults to ``true``

knowledgebase.embedded
^^^^^^^^^^^^^^^^^^^^^^


::

    'knowledgebase.embedded' => false,

Determines how documentation is displayed on the "Help & privacy" page.

- ``true``: Embeds bundled documentation within an iframe.
- ``false``: Displays links to external documentation and other help and
  privacy resources.

Custom themes may override the external documentation URLs.

Defaults to ``false``

allow_user_to_change_display_name
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'allow_user_to_change_display_name' => true,

``true`` allows users to change their display names (on their Personal
pages), and ``false`` prevents them from changing their display names.

allow_user_to_change_email
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'allow_user_to_change_email' => true,

``true`` allows users to change their email address (on their Personal
pages), and ``false`` prevents them from changing their email address.

Falls back to ``allow_user_to_change_display_name`` if not set.

Defaults to ``true``

auth_can_create_app_token
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth_can_create_app_token' => true,

``true`` allows users to create app passwords (tokens) in their personal
security settings. Set to ``false`` to prevent users from generating app
passwords, for example when SSO is enforced and app passwords would
bypass it.

Defaults to ``true``

auth_onetime_token_validity
^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth_onetime_token_validity' => 120,

Validity period (in seconds) for one-time authentication tokens, such as
those used for email-based login or share link authentication.

The minimum value is ``120``.

Defaults to ``120``

skeletondirectory
^^^^^^^^^^^^^^^^^


::

    'skeletondirectory' => '/path/to/nextcloud/core/skeleton',

The directory containing initial content copied to a user's personal files
during their first login. This content can include ordinary files and
folders, such as welcome documents, example files, or organization-wide
reusable documents and folder structures.

The path may include the optional ``{lang}`` placeholder to select
language-specific content. The placeholder is replaced with the user's
language code. For example, when this is set to
``/path/to/skeleton/{lang}`` and a user's language is ``de_DE``, Nextcloud
first looks for ``/path/to/skeleton/de_DE``. If that directory does not
exist, Nextcloud falls back to the base language code (``de`` in this
example), looking for ``/path/to/skeleton/de``. If that directory also does
not exist, Nextcloud looks for ``/path/to/skeleton/default``.

If the path does not include ``{lang}``, Nextcloud uses the configured
directory directly. Only one matching directory is used; content from
fallback directories is not merged. If no matching directory exists, no
content is copied.

Set to an empty string (``''``) to disable copying skeleton content.



.. note::

  Copying skeleton content also triggers automatic initialization of the
  user's template directory (see ``templatedirectory``). Setting this
  parameter to an empty string therefore prevents template initialization on
  first login. Users can still initialize a template directory later through
  the Files UI, which uses the OCS API, but doing so does not copy skeleton
  content. The template source directory itself is configured separately and is
  not derived from this directory.

Defaults to ``core/skeleton`` relative to the Nextcloud installation root.

templatedirectory
^^^^^^^^^^^^^^^^^


::

    'templatedirectory' => '/path/to/nextcloud/templates',

The directory containing template content that can be copied to a user's
template directory. Template files are ordinary files that users can select
as reusable templates when creating supported file types in the Files app.

Like ``skeletondirectory``, this path may contain the optional ``{lang}``
placeholder. Nextcloud resolves it using the same language, base-language,
and ``default`` fallback order described for ``skeletondirectory``. The
placeholder is resolved independently for this setting.

If the path does not include ``{lang}``, Nextcloud uses the configured
directory directly. Only one matching directory is used; content from
fallback directories is not merged. If no matching directory exists, no
template content is copied.

This setting is independent of ``skeletondirectory``. Its default value is
``core/skeleton/Templates`` relative to the Nextcloud installation root.
Changing ``skeletondirectory`` does not change that value. If a custom
skeleton directory contains a ``Templates`` subdirectory, Nextcloud copies
it as ordinary skeleton content; it does not automatically use it as the
user's template directory.

Template content is copied only when the target template folder is empty.

Set to an empty string (``''``) to disable copying template content from
this source. During automatic first-login initialization, Nextcloud may
still create or reuse the default template folder, but it will not copy
content from this source or configure that folder as the user's template
directory.

Defaults to ``core/skeleton/Templates`` relative to the Nextcloud
installation root, regardless of the ``skeletondirectory`` value.

User session
------------


remember_login_cookie_lifetime
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'remember_login_cookie_lifetime' => 60 * 60 * 24 * 15,

Lifetime of logins where the user selected "Remember me", in seconds.

A value > ``0`` means "Remember me" is available.
To make "Remember me" unavailable to users, set to ``0``.

To avoid unexpected expiry, set this higher than ``session_lifetime``.

Despite the key name, this also affects server-side expiration of remembered
login tokens. Clearing browser cookies removes remembered login on that
browser, but does not itself revoke server-side remember tokens.

Defaults to ``60*60*24*15`` seconds (15 days).

session_lifetime
^^^^^^^^^^^^^^^^


::

    'session_lifetime' => 60 * 60 * 24,

Lifetime of authenticated sessions after inactivity, in seconds.

When "Remember me" is enabled, users may be transparently
re-authenticated after session expiry/logout while the remember-login
cookie remains valid.

To avoid earlier-than-expected remembered-login expiry, set
``remember_login_cookie_lifetime`` higher than this value.

Effective behavior also depends on related settings:
- ``session_keepalive`` can extend active Web UI sessions via heartbeat requests.
- ``session_relaxed_expiry`` may allow sessions to persist longer than this value.
- ``auto_logout`` can enforce logout behavior in the Web UI.

The effective maximum retention also depends on PHP settings and external
session-backend cleanup policies, including (but not limited to) PHP's
``session.gc_maxlifetime`` and environment-specific cleanup behavior (e.g., distro
cron/tmpfiles policies and handler-specific GC behavior). These may override this
value.

Defaults to ``60*60*24`` seconds (24 hours).

davstorage.request_timeout
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'davstorage.request_timeout' => 30,

The timeout in seconds for requests to servers made by the DAV component (e.g., needed for federated shares).

davstorage_allow_local_address
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'davstorage_allow_local_address' => false,

Allow WebDAV based storages to connect to servers with local addresses
(e.g., a NAS on the local network). This applies to WebDAV and Nextcloud
external storages and to the file access of federated shares, without
allowing local addresses globally as ``allow_local_remote_servers`` does.

Users who can create personal external storages can then make the server
send requests to hosts on the local network.

Defaults to ``false``

carddav_sync_request_timeout
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'carddav_sync_request_timeout' => 30,

The timeout in seconds for synchronizing address books, e.g., federated system address books (as run by ``occ federation:sync-addressbooks``).

Defaults to ``30`` seconds

carddav_sync_request_truncation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'carddav_sync_request_truncation' => 2500,

The limit applied to the synchronization report request, e.g. federated system address books (as run by ``occ federation:sync-addressbooks``).

session_relaxed_expiry
^^^^^^^^^^^^^^^^^^^^^^


::

    'session_relaxed_expiry' => false,

``true`` enables a relaxed session timeout, where the session timeout would no longer be
handled by Nextcloud but by either the PHP garbage collection or the expiration of
potential other session backends like Redis.

This may lead to sessions being available for longer than what ``session_lifetime`` uses but
comes with performance benefits as sessions are no longer a locking operation for concurrent
requests.

session_keepalive
^^^^^^^^^^^^^^^^^


::

    'session_keepalive' => true,

Enable or disable session keep-alive when a user is logged in to the Web UI.

Enabling this sends a "heartbeat" to the server to keep it from timing out.

Defaults to ``true``

archive_report_missing_files
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'archive_report_missing_files' => true,

When enabled, this flag allows the download of a directory to proceed
even if some files or subdirectories are marked as non-downloadable.

If files are corrupted, missing, or the server encounter temporary errors
they are logged in a `missing_files[_unique_id].json` within the archive,
along with the cause. When disabled, the download is denied if any file
or subdirectory is marked as non-downloadable. Files that cannot be read
while the archive is being streamed are left out or incomplete, and only
logged in the server log.

auto_logout
^^^^^^^^^^^


::

    'auto_logout' => false,

Enable or disable the automatic logout after session_lifetime, even if session
keepalive is enabled. This will make sure that an inactive browser will log itself out
even if requests to the server might extend the session lifetime.



.. note::

  The logout is handled on the client side. This is not a way to
  limit the duration of potentially compromised sessions.

Defaults to ``false``

token_auth_enforced
^^^^^^^^^^^^^^^^^^^


::

    'token_auth_enforced' => false,

Enforce token authentication for clients, which blocks requests using the user
password for enhanced security. Users need to generate tokens in personal settings
which can be used as passwords on their clients.

Defaults to ``false``

twofactor_enforced
^^^^^^^^^^^^^^^^^^


::

    'twofactor_enforced' => 'false',

Enforce two-factor authentication for all users, or for members of specific
groups. Managed via ``occ twofactorauth:enforce``.

Defaults to ``'false'`` (stored as string)

twofactor_enforced_groups
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'twofactor_enforced_groups' => [],

When ``twofactor_enforced`` is ``'true'``, restrict enforcement to these
groups. All other users are not affected. Empty array enforces for all users.

Defaults to ``[]``

twofactor_enforced_excluded_groups
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'twofactor_enforced_excluded_groups' => [],

Exclude specific groups from two-factor authentication enforcement.

Only relevant when ``twofactor_enforced`` is ``'true'``.

Defaults to ``[]``

token_auth_activity_update
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'token_auth_activity_update' => 60,

The interval at which token activity should be updated.

Increasing this value means that the last activity on the security page gets
more outdated.

Tokens are still checked every 5 minutes for validity
max value: 300

Defaults to ``60``

token_auth_token_retention
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'token_auth_token_retention' => 60 * 60 * 24 * 365,

Delete app passwords and other permanent tokens that have not been used for
this many seconds. Each use moves the date forward, so a client that keeps
syncing keeps its token. To cap the lifetime from the creation date
instead, use ``token_auth_max_lifetime``.

Defaults to ``31536000`` (365 days)

token_auth_max_lifetime
^^^^^^^^^^^^^^^^^^^^^^^


::

    'token_auth_max_lifetime' => 0,

Maximum lifetime in seconds of app passwords and other permanent tokens,
like the ones clients get through Login Flow v2 or OAuth2, counted from
their creation. Once expired, the token is rejected and the client has to
log in again, however often it is used. ``0`` means no limit.

Unlike ``token_auth_token_retention``, activity does not extend it, and
OAuth2 refresh tokens can't renew it either. Users get a notification
7 days and 24 hours before the expiration, and once it has expired. A
warning is skipped when the lifetime is not longer than its period.

Only tokens created after setting this value are affected, existing tokens
keep their current expiration date.

Expired tokens stay listed for ``token_auth_expired_token_retention``, so
users can still regenerate them in their security settings.

Defaults to ``0``

token_auth_expired_token_retention
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'token_auth_expired_token_retention' => 60 * 60 * 24 * 7,

Keep tokens past their expiration date for this many seconds before
deleting them. This covers tokens capped by ``token_auth_max_lifetime``
as well as OAuth2 and other tokens with an expiration date.

During that time a client still sending the token is rejected without
counting as a failed login, users still see the token and can regenerate
it. Once deleted, the token is treated like a wrong password and counts
towards brute force protection, so keep this at least as long as devices
usually stay offline.

Defaults to ``604800`` (7 days)

auth.bruteforce.protection.enabled
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth.bruteforce.protection.enabled' => true,

Whether the brute force protection shipped with Nextcloud should be enabled or not.



.. warning::

  Disabling this is discouraged for security reasons.

Defaults to ``true``

auth.bruteforce.protection.force.database
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth.bruteforce.protection.force.database' => false,

Whether the brute force protection should write into the database even when a memory cache is available

Using the database is most likely worse for performance, but makes investigating
issues a lot easier as it's possible to look directly at the table to see all
logged remote addresses and actions.

Defaults to ``false``

auth.bruteforce.protection.testing
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth.bruteforce.protection.testing' => false,

Whether the brute force protection shipped with Nextcloud should be set to testing mode.

In testing mode, brute force attempts are still recorded, but the requests do
not sleep/wait for the specified time. They will still abort with
"429 Too Many Requests" when the maximum delay is reached.
Enabling this is discouraged for security reasons
and should only be done for debugging and on CI when running tests.

Defaults to ``false``

auth.bruteforce.max-attempts
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth.bruteforce.max-attempts' => 10,

Brute force protection: maximum number of attempts before blocking

When more than max-attempts login requests are sent to Nextcloud, requests
will abort with "429 Too Many Requests".
For security reasons, change it only if you know what you are doing.

Defaults to ``10``

ratelimit.protection.enabled
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'ratelimit.protection.enabled' => true,

Whether the rate limit protection shipped with Nextcloud should be enabled or not.



.. warning::

  Disabling this is discouraged for security reasons.

Defaults to ``true``

ratelimit_overwrite
^^^^^^^^^^^^^^^^^^^


::

    'ratelimit_overwrite' => [
            'profile.profilepage.index' => [
                'user' => ['limit' => 300, 'period' => 3600],
                'anon' => ['limit' => 1, 'period' => 300],
            ]
        ],

Overwrite the individual rate limit for a specific route

From time to time it can be necessary to extend the rate limit of a specific route,
depending on your usage pattern or when you script some actions.
Instead of completely disabling the rate limit or excluding an IP address from the
rate limit, the following config allows to overwrite the rate limit duration and period.

The first level key is the name of the route. You can find the route name from a URL
using the ``occ router:list`` command of your server.

You can also specify different limits for logged-in users with the ``user`` key
and not-logged-in users with the ``anon`` key. However, if there is no specific ``user`` limit,
the ``anon`` limit is also applied for logged-in users.

Defaults to empty array ``[]``

security.ipv6_normalized_subnet_size
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'security.ipv6_normalized_subnet_size' => 56,

Size of subnet used to normalize IPv6

For Brute Force Protection and Rate Limiting, IPv6 addresses are truncated using subnet size.
It defaults to /56, but you can set it between /32 and /64

Defaults to ``56``

auth.webauthn.enabled
^^^^^^^^^^^^^^^^^^^^^


::

    'auth.webauthn.enabled' => true,

By default, WebAuthn is available, but it can be explicitly disabled by admins

auth.storeCryptedPassword
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'auth.storeCryptedPassword' => true,

Whether recoverable login passwords should be stored in authentication-token
records.

When enabled and the login password is available to Nextcloud, a separate,
reversibly encrypted copy of the password is stored in the server-side records
associated with the user's authentication tokens. This is separate from the
one-way password hash used for account authentication.

The recoverable password copy is used for features that require the original
login credentials, such as connecting to external storage, autoconfiguring
accounts in the Mail app, and periodically checking whether a password remains
valid.

A recoverable password is encrypted using an RSA key pair associated with its
authentication-token record. Passwords longer than 214 bytes require a larger
RSA key, which increases token-generation overhead.

Administrators may wish to disable this option when users routinely use very
long passwords (215 to 469 bytes), when one-time login credentials should not
be stored, or when deployed authentication flows do not require password
recovery. Disabling it prevents the recoverable password copy from being stored
and avoids password-length-related RSA key-size increases. However, operations
that require Nextcloud to have access to the original login password will no
longer work.



.. note::

  Nextcloud enforces a maximum account password length of 469 bytes whether
  this option is enabled or disabled.



.. warning::

  If disabled, password changes made directly in an external user
  backend, such as LDAP, no longer automatically invalidate connected clients.
  Users can still disconnect clients by deleting their app tokens from the
  security settings.

Defaults to ``true``.

hide_login_form
^^^^^^^^^^^^^^^


::

    'hide_login_form' => false,

By default, the login form is always available. There are cases (SSO) where an
admin wants to avoid users entering their credentials to the system if the SSO
app is unavailable.

This will show an error. But the direct login still works with adding ``?direct=1``

lost_password_link
^^^^^^^^^^^^^^^^^^


::

    'lost_password_link' => 'https://example.org/link/to/password/reset',

If your user backend does not allow password resets (e.g., when it's a
read-only user backend like LDAP), you can specify a custom link, where the
user is redirected to, when clicking the "Reset password" link after a failed
login attempt.

In case you do not want to provide any link, replace the URL with ``'disabled'``

logo_url
^^^^^^^^


::

    'logo_url' => 'https://example.org',

URL to use as target for the logo link in the header (top-left logo)

Defaults to the base URL of your Nextcloud instance

Mail Parameters
---------------

These configure the email settings for Nextcloud notifications and password
resets.


mail_domain
^^^^^^^^^^^


::

    'mail_domain' => 'example.com',

The return address that you want to appear on emails sent by the Nextcloud
server, for example ``nc-admin@example.com``, substituting your own domain,
of course.

mail_from_address
^^^^^^^^^^^^^^^^^


::

    'mail_from_address' => 'nextcloud',

FROM address that overrides the built-in ``sharing-noreply`` and
``lostpassword-noreply`` FROM addresses.

Defaults to different FROM addresses depending on the feature.

mail_smtpdebug
^^^^^^^^^^^^^^


::

    'mail_smtpdebug' => false,

Enable SMTP class debugging.



.. note::

  ``loglevel`` will likely need to be adjusted too. See docs:
    https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/email_configuration.html#enabling-debug-mode

Defaults to ``false``

mail_smtpmode
^^^^^^^^^^^^^


::

    'mail_smtpmode' => 'smtp',

Which mode to use for sending mail: ``sendmail``, ``smtp``, ``qmail``, or ``null``.

If you are using local or remote SMTP, set this to ``smtp``.

For the ``sendmail`` option, you need an installed and working email system on
the server, with ``/usr/sbin/sendmail`` installed on your Unix system.

For ``qmail``, the binary is /var/qmail/bin/sendmail, and it must be installed
on your Unix system.

Use the string ``null`` to send no mails (disable mail delivery). This can be
useful if mails should be sent via APIs and rendering messages is not necessary.

Defaults to ``smtp``

mail_smtphost
^^^^^^^^^^^^^


::

    'mail_smtphost' => '127.0.0.1',

This depends on ``mail_smtpmode``. Specify the IP address of your mail
server host. This may contain multiple hosts separated by a semicolon. If
you need to specify the port number, append it to the IP address separated by
a colon, like this: ``127.0.0.1:24``.

Defaults to ``127.0.0.1``

mail_smtpport
^^^^^^^^^^^^^


::

    'mail_smtpport' => 25,

This depends on ``mail_smtpmode``. Specify the port for sending mail.

Defaults to ``25``

mail_smtptimeout
^^^^^^^^^^^^^^^^


::

    'mail_smtptimeout' => 10,

This depends on ``mail_smtpmode``. This sets the SMTP server timeout, in
seconds. You may need to increase this if you are running an anti-malware or
spam scanner.

Defaults to ``10`` seconds

mail_smtpsecure
^^^^^^^^^^^^^^^


::

    'mail_smtpsecure' => '',

This depends on ``mail_smtpmode``. Specify ``ssl`` when you are using SSL/TLS. Any other value will be ignored.

If the server advertises STARTTLS capabilities, they might be used, but they cannot be enforced by
this config option.

Defaults to ``''`` (empty string)

mail_smtpauth
^^^^^^^^^^^^^


::

    'mail_smtpauth' => false,

This depends on ``mail_smtpmode``. Change this to ``true`` if your mail
server requires authentication.

Defaults to ``false``

mail_smtpname
^^^^^^^^^^^^^


::

    'mail_smtpname' => '',

This depends on ``mail_smtpauth``. Specify the username for authenticating to
the SMTP server.

Defaults to ``''`` (empty string)

mail_smtppassword
^^^^^^^^^^^^^^^^^


::

    'mail_smtppassword' => '',

This depends on ``mail_smtpauth``. Specify the password for authenticating to
the SMTP server.

Default to ``''`` (empty string)

mail_template_class
^^^^^^^^^^^^^^^^^^^


::

    'mail_template_class' => '\OC\Mail\EMailTemplate',

Replaces the default mail template layout. This can be utilized if the
options to modify the mail texts with the theming app are not enough.

The class must extend ``\OC\Mail\EMailTemplate``

mail_send_plaintext_only
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'mail_send_plaintext_only' => false,

Email will be sent by default with an HTML and a plain text body. This option
allows sending only plain text emails.

mail_smtpstreamoptions
^^^^^^^^^^^^^^^^^^^^^^


::

    'mail_smtpstreamoptions' => [],

This depends on ``mail_smtpmode``. Array of additional streams options that
will be passed to underlying Swift mailer implementation.

Defaults to an empty array.

mail_sendmailmode
^^^^^^^^^^^^^^^^^


::

    'mail_sendmailmode' => 'smtp',

Which mode is used for sendmail/qmail: ``smtp`` or ``pipe``.

For ``smtp``, the sendmail binary is started with the parameter ``-bs``:
  - Use the SMTP protocol on standard input and output.

For ``pipe``, the binary is started with the parameters ``-t``:
  - Read message from STDIN and extract recipients.

Defaults to ``smtp``

Proxy Configurations
--------------------


overwritehost
^^^^^^^^^^^^^


::

    'overwritehost' => '',

The automatic hostname detection of Nextcloud can fail in certain reverse
proxy and CLI/cron situations. This option allows you to manually override
the automatic detection; for example, ``www.example.com``, or specify the port
``www.example.com:8080``.

overwriteprotocol
^^^^^^^^^^^^^^^^^


::

    'overwriteprotocol' => '',

When generating URLs, Nextcloud attempts to detect whether the server is
accessed via ``https`` or ``http``. However, if Nextcloud is behind a proxy
and the proxy handles the ``https`` calls, Nextcloud would not know that
``ssl`` is in use, which would result in incorrect URLs being generated.

Valid values are ``http`` and ``https``.

overwritewebroot
^^^^^^^^^^^^^^^^


::

    'overwritewebroot' => '',

Nextcloud attempts to detect the webroot for generating URLs automatically.

For example, if ``www.example.com/nextcloud`` is the URL pointing to the
Nextcloud instance, the webroot is ``/nextcloud``. When proxies are in use,
it may be difficult for Nextcloud to detect this parameter, resulting in
invalid URLs.

overwritecondaddr
^^^^^^^^^^^^^^^^^


::

    'overwritecondaddr' => '',

This option allows you to define a manual override condition as a regular
expression for the remote IP address. For example, defining a range of IP
addresses starting with ``10.0.0.`` and ending with 1 to 3:
``^10\.0\.0\.[1-3]$``

Defaults to ``''`` (empty string)

overwrite.cli.url
^^^^^^^^^^^^^^^^^


::

    'overwrite.cli.url' => '',

Set the canonical base URL Nextcloud should use when generating URLs outside
a normal web request, such as in background jobs or at the command-line.

The value should be the full base URL including the web root, for example:
``https://www.example.com/nextcloud``

In most setups, this should match the URL your users normally use to access
Nextcloud. If it is incorrect, URL generation may be wrong in cron jobs,
``occ``, notifications, and similar contexts.



.. note::

  During installation, Nextcloud seeds this value from the installer’s
  current access context. If it was not preseeded (for example, via
  ``autoconfig.php``), the inferred value may not match the public URL that
  users normally use to access Nextcloud and may need adjustment.

Defaults to ``''`` (empty string)

htaccess.RewriteBase
^^^^^^^^^^^^^^^^^^^^


::

    'htaccess.RewriteBase' => '/',

To have clean URLs without ``/index.php``, this parameter needs to be configured.

This parameter will be written as "RewriteBase" on update and installation of
Nextcloud to your ``.htaccess`` file. While this value is often simply the URL
path of the Nextcloud installation, it cannot be set automatically properly in
every scenario and needs thus some manual configuration.

In a standard Apache setup, this usually equals the folder that Nextcloud is
accessible at. So if Nextcloud is accessible via ``https://mycloud.org/nextcloud``,
the correct value would most likely be ``/nextcloud``. If Nextcloud is running
under ``https://mycloud.org/``, then it would be ``/``.

Note that the above rule is not valid in every case, as there are some rare setup
cases where this may not apply. However, to avoid any update problems, this
configuration value is explicitly opt-in.

After setting this value, run ``occ maintenance:update:htaccess``. Now, when the
following conditions are met, Nextcloud URLs won't contain ``index.php``:

- ``mod_rewrite`` is installed
- ``mod_env`` is installed

Defaults to ``''`` (empty string)

htaccess.IgnoreFrontController
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'htaccess.IgnoreFrontController' => false,

For server setups that don't have ``mod_env`` enabled or restricted (e.g., suEXEC),
this parameter has to be set to true and will assume mod_rewrite.

Please check if ``mod_rewrite`` is active and functional before setting this
parameter, and you updated your .htaccess with ``occ maintenance:update:htaccess``.
Otherwise, your Nextcloud installation might not be reachable any more.
For example, try accessing resources by leaving out ``index.php`` in the URL.

proxy
^^^^^


::

    'proxy' => '',

The URL of your proxy server, for example, ``proxy.example.com:8081``.



.. note::

  Guzzle (the HTTP library used by Nextcloud) reads the environment
  variables ``HTTP_PROXY`` (only for CLI requests), ``HTTPS_PROXY``, and ``NO_PROXY`` by default.

If you configure a proxy with Nextcloud, any default configuration by Guzzle
is overwritten. Make sure to set ``proxyexclude`` accordingly if necessary.

Defaults to ``''`` (empty string)

proxyuserpwd
^^^^^^^^^^^^


::

    'proxyuserpwd' => '',

The optional authentication for the proxy to use to connect to the internet.

The format is: ``username:password``.

Defaults to ``''`` (empty string)

proxyexclude
^^^^^^^^^^^^


::

    'proxyexclude' => [],

List of hostnames that should not be proxied to.

For example: ``['.mit.edu', 'foo.com']``.

Hint: Use something like ``explode(',', getenv('NO_PROXY'))`` to sync this
value with the global ``NO_PROXY`` option.

Defaults to empty array.

allow_local_remote_servers
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'allow_local_remote_servers' => true,

Allow remote servers with local addresses, e.g., in federated shares, webcal services, and more

Defaults to ``false``

dns_pinning
^^^^^^^^^^^


::

    'dns_pinning' => true,

Enable DNS pinning for outbound HTTP requests. When enabled, Nextcloud
resolves the hostname of a request target once and rejects the connection
if the resolved IP changes during the request. This prevents DNS rebinding
attacks at the cost of slightly increased latency on the first request.

Defaults to ``true``

http_client_add_user_agent_url
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'http_client_add_user_agent_url' => false,

Add the URL of the Nextcloud server in User-Agent headers HTTP calls.

This helps service providers identifying calls from your server,
which can be helpful for them, but can be a privacy issue on small
Nextcloud servers.

Defaults to ``false``

Deleted Items (trash bin)
-------------------------

These parameters control the Deleted files app.


trashbin_retention_obligation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'trashbin_retention_obligation' => 'auto',

If the trash bin app is enabled (default), this setting defines the policy
for when files and folders in the trash bin will be permanently deleted.

If the user quota limit is exceeded due to deleted files in the trash bin,
retention settings will be ignored and files will be cleaned up until
the quota requirements are met.

The app allows for two settings, a minimum time for trash bin retention,
and a maximum time for trash bin retention.

Minimum time is the number of days a file will be kept, after which it
*may be* deleted. A file may be deleted after the minimum number of days
has expired if space is needed. The file will not be deleted if space is
not needed.

Whether "space is needed" depends on whether a user quota is defined or not:

 * If no user quota is defined, the available space on the Nextcloud data
   partition sets the limit for the trashbin
   (issues: see https://github.com/nextcloud/server/issues/28451).
 * If a user quota is defined, 50% of the user's remaining quota space sets
   the limit for the trashbin.

Maximum time is the number of days at which it is *guaranteed
to be* deleted. There is no further dependency on the available space.

Both minimum and maximum times can be set together to explicitly define
file and folder deletion. For migration purposes, this setting is installed
initially set to "auto", which is equivalent to the default setting in
Nextcloud.

Available values (D1 and D2 are configurable numbers):

* ``auto``
    | Default setting. Keeps files and folders in the trash bin for at least **30** days.
    | Then, **if space is needed**, deletes trashed files anytime after that.
* ``D1, auto``
    | Keeps files and folders in the trash bin for at least **D1** days.
    | Then, **if space is needed**, deletes trashed files anytime after that.
* ``auto, D2``
    | **If space is needed**, deletes trashed files anytime.
    | After **D2** days, delete all trashed files automatically
* ``D1, D2``
    | Keeps files and folders in the trash bin for at least **D1** days.
    | Then, after **D2** days, delete all trashed files automatically.
* ``disabled``
    | Trash bin auto clean is disabled, files and folders will be kept forever.

Defaults to ``auto``

File versions
-------------

These parameters control the Versions app.


versions_retention_obligation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'versions_retention_obligation' => 'auto',

If the versions app is enabled (default), this setting defines the policy
for when versions will be permanently deleted.

The app allows for two settings, a minimum time for version retention,
and a maximum time for version retention.
Minimum time is the number of days a version will be kept, after which it
may be deleted. Maximum time is the number of days at which it is guaranteed
to be deleted.
Both minimum and maximum times can be set together to explicitly define
version deletion. For migration purposes, this setting is installed
initially set to "auto", which is equivalent to the default setting in
Nextcloud.

Available values:

* ``auto``
    default setting. Automatically expire versions according to expire
    rules. Please refer to :doc:`../configuration_files/file_versioning` for
    more information.
* ``D, auto``
    keep versions at least for D days, apply expiration rules to all versions
    that are older than D days
* ``auto, D``
    delete all versions that are older than D days automatically, delete
    other versions according to expire rules
* ``D1, D2``
    keep versions for at least D1 days and delete when exceeds D2 days
* ``disabled``
    versions auto clean disabled, versions will be kept forever

Defaults to ``auto``

Nextcloud Verifications
-----------------------

Nextcloud performs several verification checks. There are two options,
``true`` and ``false``.


appcodechecker
^^^^^^^^^^^^^^


::

    'appcodechecker' => true,

Checks an app before install whether it uses private APIs instead of the
proper public APIs. If this is set to true, it will only allow installing or
enabling apps that pass this check.

Defaults to ``false``

updatechecker
^^^^^^^^^^^^^


::

    'updatechecker' => true,

Check if Nextcloud is up-to-date and shows a notification if a new version is
available. It sends current version, PHP version, installation and last update
time, and release channel to the updater server which responds with the latest
available version based on those metrics.

Defaults to ``true``

integrity.check.scheduled
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'integrity.check.scheduled' => true,

Re-run the code integrity check once a day in a background job and notify
admins when its result changes, for example when a file inside the Nextcloud
or app folders is modified or added.

Defaults to ``true``

updater.server.url
^^^^^^^^^^^^^^^^^^


::

    'updater.server.url' => 'https://updates.nextcloud.com/updater_server/',

URL that Nextcloud should use to look for updates

Defaults to ``https://updates.nextcloud.com/updater_server/``

updater.release.channel
^^^^^^^^^^^^^^^^^^^^^^^


::

    'updater.release.channel' => 'stable',

The channel that Nextcloud should use to look for updates

Supported values:

- ``daily``
- ``beta``
- ``stable``

has_internet_connection
^^^^^^^^^^^^^^^^^^^^^^^


::

    'has_internet_connection' => true,

Is Nextcloud connected to the Internet or running in a closed network?

Defaults to ``true``

connectivity_check_domains
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'connectivity_check_domains' => [
            'https://www.nextcloud.com',
            'https://www.startpage.com',
            'https://www.eff.org',
            'https://www.edri.org'
        ],

Which domains to request to determine the availability of an Internet
connection. If none of these hosts are reachable, the administration panel
will show a warning. Set to an empty list to not do any such checks (warning
will still be shown).

If no protocol is provided, both http and https will be tested.
For example, ``http://www.nextcloud.com`` and ``https://www.nextcloud.com``
will be tested for ``www.nextcloud.com``
If a protocol is provided, only this one will be tested.

Defaults to the following domains:

 - https://www.nextcloud.com
 - https://www.startpage.com
 - https://www.eff.org
 - https://www.edri.org

check_for_working_wellknown_setup
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'check_for_working_wellknown_setup' => true,

Allows Nextcloud to verify a working .well-known URL redirects. This is done
by attempting to make a request from JS to
``https://example.tld/.well-known/caldav/``

Defaults to ``true``

check_for_working_htaccess
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'check_for_working_htaccess' => true,

This is a crucial security check on Apache servers that should always be set
to ``true``. This verifies that the ``.htaccess`` file is writable and works.

If it is not, then any options controlled by ``.htaccess``, such as large
file uploads, will not work. It also runs checks on the ``data/`` directory,
which verifies that it can't be accessed directly through the Web server.

Defaults to ``true``

check_data_directory_permissions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'check_data_directory_permissions' => true,

In rare setups (e.g., on OpenShift or Docker on Windows), the permissions check
might block the installation while the underlying system offers no means to
"correct" the permissions. In this case, set the value to false.

In regular cases, if issues with permissions are encountered, they should be
adjusted accordingly. Changing the flag is discouraged.

Defaults to ``true``

config_is_read_only
^^^^^^^^^^^^^^^^^^^


::

    'config_is_read_only' => false,

In certain environments, it is desired to have a read-only configuration file.

When this switch is set to ``true``, writing to the config file will be
forbidden. Therefore, it will not be possible to configure all options via
the Web interface. Furthermore, when updating Nextcloud, it is required to
make the configuration file writable again and to set this switch to ``false``
for the update process.

Defaults to ``false``

Logging
-------


log_type
^^^^^^^^


::

    'log_type' => 'file',

This parameter determines where the Nextcloud logs are sent.

- ``file``: the logs are written to file ``nextcloud.log`` in the default Nextcloud data directory. The log file can be changed with parameter ``logfile``.
- ``syslog``: the logs are sent to the system log. This requires a syslog daemon to be active.
- ``errorlog``: the logs are sent to the PHP ``error_log`` function.
- ``systemd``: the logs are sent to the Systemd journal. This requires a system that runs Systemd and the Systemd journal. The PHP extension ``systemd`` must be installed and active.

Defaults to ``file``

log_type_audit
^^^^^^^^^^^^^^


::

    'log_type_audit' => 'file',

This parameter determines where the audit logs are sent. See ``log_type`` for more information.

Defaults to ``file``

logfile
^^^^^^^


::

    'logfile' => '/var/log/nextcloud.log',

Name of the file to which the Nextcloud logs are written if parameter
``log_type`` is set to ``file``.

Defaults to ``[datadirectory]/nextcloud.log``

logfile_audit
^^^^^^^^^^^^^


::

    'logfile_audit' => '/var/log/audit.log',

Name of the file to which the audit logs are written if parameter
``log_type`` is set to ``file``.

Defaults to ``[datadirectory]/audit.log``

logfilemode
^^^^^^^^^^^


::

    'logfilemode' => 0640,

Log file mode for the Nextcloud logging type in octal notation.

Defaults to ``0640`` (writable by user, readable by group).

loglevel
^^^^^^^^


::

    'loglevel' => 2,

Loglevel to start logging at. Valid values are:

- ``0`` = Debug
- ``1`` = Info
- ``2`` = Warning
- ``3`` = Error
- ``4`` = Fatal.


Defaults to ``2`` (Warning)

loglevel_frontend
^^^^^^^^^^^^^^^^^


::

    'loglevel_frontend' => 2,

Loglevel used by the frontend to start logging at. The same values as
for ``loglevel`` can be used. If not set, it defaults to the value
configured for ``loglevel`` or Warning if that is not set either.

Defaults to ``2``

loglevel_dirty_database_queries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'loglevel_dirty_database_queries' => 0,

Loglevel used by the dirty database query detection. Useful to identify
potential database bugs in production. Set this to loglevel or higher to
see dirty queries in the logs.

Defaults to ``0`` (debug)

syslog_tag
^^^^^^^^^^


::

    'syslog_tag' => 'Nextcloud',

If you maintain different instances and aggregate the logs, you may want
to distinguish between them. ``syslog_tag`` can be set per instance
with a unique ID. Only available if ``log_type`` is set to ``syslog`` or
``systemd``.

The default value is ``Nextcloud``.

syslog_tag_audit
^^^^^^^^^^^^^^^^


::

    'syslog_tag_audit' => 'Nextcloud',

If you maintain different instances and aggregate the logs, you may want
to distinguish between them. ``syslog_tag_audit`` can be set per instance
with a unique ID. Only available if ``log_type`` is set to ``syslog`` or
``systemd``.

The default value is the value of ``syslog_tag``.

log.condition
^^^^^^^^^^^^^


::

    'log.condition' => [
            'shared_secret' => '57b58edb6637fe3059b3595cf9c41b9',
            'users' => ['sample-user'],
            'apps' => ['files'],
            'matches' => [
                [
                    'shared_secret' => '57b58edb6637fe3059b3595cf9c41b9',
                    'users' => ['sample-user'],
                    'apps' => ['files'],
                    'loglevel' => 1,
                    'message' => 'contains substring'
                ],
            ],
        ],

Log condition for log level increase based on conditions. Once one of these
conditions is met, the required log level is set to debug. This allows
debugging specific requests, users, or apps

Supported conditions:
 - ``shared_secret``: if a request parameter with the name `log_secret` is set to
               this value, the condition is met
 - ``users``:  if the current request is done by one of the specified users,
               this condition is met
 - ``apps``:   if the log message is invoked by one of the specified apps,
               this condition is met
 - ``matches``: if all the conditions inside a group match,
               this condition is met. This allows logging only entries to an app
               by a few users.

Defaults to an empty array.

log.backtrace
^^^^^^^^^^^^^


::

    'log.backtrace' => false,

Enables logging a backtrace with each log line. Normally, only Exceptions
carry backtrace information, which are logged automatically. This
switch turns them on for any log message. Enabling this option will lead
to increased log data size.

Defaults to ``false``.

logdateformat
^^^^^^^^^^^^^


::

    'logdateformat' => 'F d, Y H:i:s',

This uses PHP.date formatting; see https://www.php.net/manual/en/function.date.php

Defaults to ISO 8601 ``2005-08-15T15:52:01+00:00``, see ``\DateTime::ATOM``
https://www.php.net/manual/en/class.datetimeinterface.php#datetimeinterface.constants.atom

logtimezone
^^^^^^^^^^^


::

    'logtimezone' => 'Europe/Berlin',

The timezone for logfiles. See https://www.php.net/manual/en/timezones.php

Defaults to ``UTC``

log_query
^^^^^^^^^


::

    'log_query' => false,

Append all database queries and parameters to the log file. Use this only for
debugging, as your logfile will become huge.

log_rotate_size
^^^^^^^^^^^^^^^


::

    'log_rotate_size' => 100 * 1024 * 1024,

Enables log rotation and limits the total size of logfiles. Set it to 0 for
no rotation. Specify a size in bytes, for example, 104857600 (100 megabytes
= 100 * 1024 * 1024 bytes). A new logfile is created with a new name when the
old logfile reaches your limit. If a rotated log file is already present, it
will be overwritten.

Defaults to 100 MB

profiler
^^^^^^^^


::

    'profiler' => false,

Enable built-in profiler. Helpful when trying to debug performance
issues.

Note that this has a performance impact and shouldn't be enabled
on production.

profiling.request
^^^^^^^^^^^^^^^^^


::

    'profiling.request' => false,

Enable profiling for individual requests if profiling single requests is enabled or the secret is passed.

This requires the excimer extension to be installed. Be careful with this, as it can generate a lot of data.

The profile data will be stored as a JSON file in the profiling.path directory that can be analyzed with speedscope.

Defaults to ``false``

profiling.request.rate
^^^^^^^^^^^^^^^^^^^^^^


::

    'profiling.request.rate' => 0.001,

The rate at which profiling data is collected for individual requests.

A lower value means more data points but higher overhead.

Defaults to ``0.001``

profiling.secret
^^^^^^^^^^^^^^^^


::

    'profiling.secret' => '',

A secret token that can be passed via ?profile_secret=<secret> to enable profiling for a specific request.

This allows profiling specific requests in production without enabling it globally.

No default value.

profiling.sample
^^^^^^^^^^^^^^^^


::

    'profiling.sample' => false,

Enable sampling-based profiling. This collects profiling data periodically rather than per-request.

This requires the excimer extension to be installed. Be careful with this, as it can generate a lot of data.

The profile data will be stored as a plain text file in the profiling.path directory that can be analyzed with speedscope.

Defaults to ``false``

profiling.sample.rate
^^^^^^^^^^^^^^^^^^^^^


::

    'profiling.sample.rate' => 1,

The rate at which sampling profiling data is collected in seconds.

A lower value means more frequent samples but higher overhead.

Defaults to ``1``

profiling.sample.rotation
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'profiling.sample.rotation' => 60,

How often (in minutes) the sample log files are rotated.

Defaults to ``60``

profiling.path
^^^^^^^^^^^^^^


::

    'profiling.path' => '/tmp',

The directory where profiling data is stored.

Note that this directory must be writable by the web server user and will not be cleaned up automatically.

Alternate Code Locations
------------------------

Some Nextcloud code may be stored in alternate locations.


customclient_desktop
^^^^^^^^^^^^^^^^^^^^


::

    'customclient_desktop'
            => 'https://nextcloud.com/install/#install-clients',
        'customclient_android'
            => 'https://play.google.com/store/apps/details?id=com.nextcloud.client',
        'customclient_ios'
            => 'https://itunes.apple.com/us/app/nextcloud/id1125420102?mt=8',
        'customclient_ios_appid'
            => '1125420102',
        'customclient_fdroid'
            => 'https://f-droid.org/packages/com.nextcloud.client/',

This section is for configuring the download links for Nextcloud clients, as
seen in the first-run wizard and on Personal pages.

Defaults to:

- Desktop client: ``https://nextcloud.com/install/#install-clients``
- Android client: ``https://play.google.com/store/apps/details?id=com.nextcloud.client``
- iOS client: ``https://itunes.apple.com/us/app/nextcloud/id1125420102?mt=8``
- iOS client app ID: ``1125420102``
- F-Droid client: ``https://f-droid.org/packages/com.nextcloud.client/``

registration_link
^^^^^^^^^^^^^^^^^


::

    'registration_link' => 'https://nextcloud.com/register',

URL shown as a sign-up / registration link on the login page. Set to a
custom URL to point users to your own registration flow.

Set to empty string ``''`` to hide the link entirely.

Defaults to ``'https://nextcloud.com/register'``

Activity
--------

Options for the activity app.


activity_expire_days
^^^^^^^^^^^^^^^^^^^^


::

    'activity_expire_days' => 365,

Retention of activities.

A daily cron job deletes all activities for all users which are older than
the number of days specified here.

Defaults to ``365``

activity_use_cached_mountpoints
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'activity_use_cached_mountpoints' => false,

Activities in Team Folders and External Storages.

By default, activities in team folders or external storages are only generated
for the current user. This is due to a limitations in current implementations.
This config flag makes activities in group folders and external storages work
like in normal shares (when set to ``true``). Setting this flag does not allow
past activities to be displayed (no retroactivity).



.. warning::

  Enabling this comes with some CRITICAL trade-offs:

  - If team folder "Advanced Permissions" (ACLs) are used, activities do not
    respect the permissions and therefore all users see all activities, even
    for files and directories they do not have access to.
  - Users who had access to a team folder, share, or external storage can see
    activities in their stream and emails that happen after they are removed
    until they log in again.
  - Users who are newly added to a team folder, share, or external storage
    cannot see activities in their stream or emails that happen after they
    are added until they log in again.

Defaults to ``false``

Dedicated database connection for the Activity app.
---------------------------------------------------

On busy installations the ``*_activity`` table is often the fastest-growing
table in the database. Offloading it to a separate database server or
instance reduces I/O contention on the main database.

When any of the ``activity_db*`` keys below is present, the Activity app
opens a second connection using those values, falling back to the
corresponding main-connection value for any key that is omitted.  The
database type (``dbtype``) and table prefix (``dbtableprefix``) are always
inherited from the main connection and cannot be overridden.

All four keys must point to a database that already contains the activity
tables; run ``occ db:migrate activity`` after setting up the new database.


Hostname (and optional port) of the dedicated Activity database server.
-----------------------------------------------------------------------

Port can be appended with a colon, e.g. ``db-activity.example.com:3306``.
Defaults to the value of ``dbhost``.


Name of the dedicated Activity database.
----------------------------------------

Defaults to the value of ``dbname``.


Username for the dedicated Activity database connection.
--------------------------------------------------------

Defaults to the value of ``dbuser``.


Password for the dedicated Activity database connection.
--------------------------------------------------------

Defaults to the value of ``dbpassword``.


Low-level PDO driver options for the dedicated Activity database connection,
e.g. TLS/SSL parameters for MySQL.
---------------------------------------------------------------------------------------------------------------

Defaults to the value of ``dbdriveroptions``.

Example for MySQL with TLS::

    'activity_dbdriveroptions' => [
        PDO::MYSQL_ATTR_SSL_CA  => '/etc/ssl/certs/ca-certificates.crt',
        PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT => true,
    ],


Apps
----

Options for the Apps folder, Apps store, and App code checker.


defaultapp
^^^^^^^^^^


::

    'defaultapp' => 'dashboard,files',

Set the default app to open on login. The entry IDs can be retrieved from
the Navigations OCS API endpoint: https://docs.nextcloud.com/server/latest/developer_manual/_static/openapi.html#/operations/core-navigation-get-apps-navigation.

You can use a comma-separated list of app names, so if the first
app is not enabled for a user, then Nextcloud will try the second one, and so
on. If no enabled apps are found, it defaults to the dashboard app.

Defaults to ``dashboard,files``

pollinterval
^^^^^^^^^^^^


::

    'pollinterval' => 60,

Interval (in seconds) at which sync clients poll the server for changes.

Lowering this value increases server load; increasing it reduces update
frequency for connected clients.

Defaults to ``60``

webdav-root
^^^^^^^^^^^


::

    'webdav-root' => 'remote.php/webdav',

WebDAV root path advertised to sync clients via the capabilities API.

Clients use this value to construct the WebDAV URL; changing it does not
remap the server's routing. Only set this if you have configured a custom
WebDAV path at the web server level and need clients to use that path.

Defaults to ``'remote.php/webdav'``

appstoreenabled
^^^^^^^^^^^^^^^


::

    'appstoreenabled' => true,

When enabled, admins may install apps from the Nextcloud app store.

Defaults to ``true``

app_install_overwrite
^^^^^^^^^^^^^^^^^^^^^


::

    'app_install_overwrite' => [],

Allow installing apps that declare a maximum version requirement lower than
the current Nextcloud version. List the app IDs to override.

Apps force-enabled via ``occ app:enable --force`` are added here automatically.

Use with care: apps may be incompatible with the current server version.

Defaults to ``[]``

appstoreurl
^^^^^^^^^^^


::

    'appstoreurl' => 'https://apps.nextcloud.com/api/v1',

Enables the installation of apps from a self-hosted apps store.

Requires that at least one of the configured apps directories is writable.

Defaults to ``https://apps.nextcloud.com/api/v1``

appsallowlist
^^^^^^^^^^^^^


::

    'appsallowlist' => [],

Filters allowed installable apps from the appstore.

Empty array will prevent all apps from the store to be found.

apps_paths
^^^^^^^^^^


::

    'apps_paths' => [
            [
                'path' => '/var/www/nextcloud/apps',
                'url' => '/apps',
                'writable' => true,
            ],
        ],

Use the ``apps_paths`` parameter to set the location of the Apps directory,
which should be scanned for available apps, and where user-specific apps
should be installed from the Apps store. The ``path`` defines the absolute
file system path to the app folder. The key ``url`` defines the HTTP Web path
to that folder, starting from the Nextcloud webroot. The key ``writable``
indicates if a Web server can write files to that folder.





Previews
--------

Nextcloud supports generating previews for various file types, such as images, audio files, and text files.
These options control enabling and disabling previews, and thumbnail size.


enable_avatars
^^^^^^^^^^^^^^


::

    'enable_avatars' => true,

``true`` enables avatar support. Set to ``false`` to disable avatars
server-wide, which also removes the avatar section from personal settings.

Defaults to ``true``

enable_previews
^^^^^^^^^^^^^^^


::

    'enable_previews' => true,

By default, Nextcloud can generate previews for the following filetypes:

- Image files
- Text documents

Valid values are ``true``, to enable previews, or
``false``, to disable previews

Defaults to ``true``

preview_concurrency_all
^^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_concurrency_all' => 8,

Number of all preview requests being processed concurrently,
including previews that need to be newly generated, and those that have
been generated.

This should be greater than ``preview_concurrency_new``.
If unspecified, defaults to twice the value of ``preview_concurrency_new``.

preview_concurrency_new
^^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_concurrency_new' => 4,

Number of new previews that are being concurrently generated.

Depending on the max preview size set by ``preview_max_x`` and ``preview_max_y``,
the generation process can consume considerable CPU and memory resources.
It's recommended to limit this to be no greater than the number of CPU cores.
If unspecified, defaults to the number of CPU cores, or 4 if that cannot
be determined.

preview_max_x
^^^^^^^^^^^^^


::

    'preview_max_x' => 4096,

The maximum width, in pixels, of a preview. A value of ``null`` means there
is no limit.

Previews of files that are not images (e.g. PDFs, office documents and videos) are
additionally limited to 1024 pixels.

Defaults to ``4096``

preview_max_y
^^^^^^^^^^^^^


::

    'preview_max_y' => 4096,

The maximum height, in pixels, of a preview. A value of ``null`` means there
is no limit.

Previews of files that are not images (e.g. PDFs, office documents and videos) are
additionally limited to 1024 pixels.

Defaults to ``4096``

preview_max_filesize_image
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_max_filesize_image' => 50,

Max file size for generating image previews with imagegd (default behavior).

If the image is bigger, it'll try other preview generators, but will most
likely either show the default mimetype icon or not display the image at all.
Set to ``-1`` for no limit and try to generate image previews on all file sizes.

Defaults to ``50`` megabytes

preview_max_memory
^^^^^^^^^^^^^^^^^^


::

    'preview_max_memory' => 256,

Max memory for generating image previews with imagegd (default behavior)
Reads the image dimensions from the header and assumes 32 bits per pixel.

If creating the image would allocate more memory, preview generation will
be disabled and the default mimetype icon is shown. Set to ``-1`` for no limit.

Defaults to ``256`` megabytes

preview_libreoffice_path
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_libreoffice_path' => '/usr/bin/libreoffice',

Custom path for LibreOffice/OpenOffice binary

Defaults to ``''`` (empty string)

preview_ffmpeg_path
^^^^^^^^^^^^^^^^^^^


::

    'preview_ffmpeg_path' => '/usr/bin/ffmpeg',

Custom path for ffmpeg binary

Defaults to ``null`` and falls back to searching ``ffmpeg``
in the configured ``PATH`` environment

preview_ffprobe_path
^^^^^^^^^^^^^^^^^^^^


::

    'preview_ffprobe_path' => '/usr/bin/ffprobe',

Custom path for ffprobe binary

Defaults to ``null`` and falls back to using the same path as ffmpeg.
ffprobe is typically packaged with ffmpeg and is required for
enhanced preview generation for HDR videos.

preview_imaginary_url
^^^^^^^^^^^^^^^^^^^^^


::

    'preview_imaginary_url' => 'http://previews_hpb:8088/',

Set the URL of the Imaginary service to send image previews to.

Also requires the ``OC\Preview\Imaginary`` provider to be enabled in the
``enabledPreviewProviders`` array, to create previews for these mimetypes: bmp,
x-bitmap, png, jpeg, gif, heic, heif, svg+xml, tiff, webp, and illustrator.

If you want Imaginary to also create preview images from PDF documents, you
have to add the ``OC\Preview\ImaginaryPDF`` provider as well.

See https://github.com/h2non/imaginary

preview_format
^^^^^^^^^^^^^^


::

    'preview_format' => 'jpeg',

Image format used when generating preview thumbnails via the Imaginary
service. Applies only when ``preview_imaginary_url`` is configured.

Accepted values: ``jpeg``, ``webp``, ``png``.

``webp`` produces smaller files at comparable quality. ``jpeg`` has the
broadest client compatibility.

Defaults to ``'jpeg'``

preview_imaginary_key
^^^^^^^^^^^^^^^^^^^^^


::

    'preview_imaginary_key' => 'secret',

If you want to set an API key for Imaginary.

preview_ffmpeg_address
^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_ffmpeg_address' => 'ffmpeg-over-ip:5050',

Set the address of an ffmpeg-over-ip server to generate video previews on,
as ``host:port``, ``tls://host:port`` or ``unix:/path/to/socket``. This is
not an HTTP URL. Also requires the ``OC\Preview\MovieRemote`` provider to
be enabled in the ``enabledPreviewProviders`` array. Neither ffmpeg nor the
ffmpeg-over-ip client is needed on the Nextcloud server in that case.

The server reads the videos from Nextcloud over the same connection, so
it needs no access to the data directory. ffmpeg-over-ip itself does not
encrypt the connection and does not authenticate the server, so anyone
answering on this address can read the videos. Either only use it within
a trusted network, or put a TLS terminating proxy (e.g. stunnel) in front
of the server and use a ``tls://`` address. Like for other outgoing
connections of Nextcloud, its certificate is verified against Nextcloud's
certificate bundle, so a certificate of an internal CA has to be imported
with ``occ security:certificates:import``.

Like with ``OC\Preview\Movie``, the server can only read up to 20 MB of
videos on storages that are not local (e.g. S3 or external storage), and
only the first 10 MB of videos on storages that cannot seek (e.g. WebDAV
or FTP external storage).

If ``OC\Preview\Movie`` is enabled as well, the server is tried first and
the local ffmpeg is only used if the server could not generate a preview.

See https://github.com/steelbrain/ffmpeg-over-ip

preview_ffmpeg_key
^^^^^^^^^^^^^^^^^^


::

    'preview_ffmpeg_key' => 'secret',

The ``authSecret`` configured on the ffmpeg-over-ip server.

preview_ffmpeg_timeout
^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_ffmpeg_timeout' => 120,

Seconds generating a single video preview on the ffmpeg-over-ip server
may take in total. Values below 1 use the default.

Defaults to ``120``

enabledPreviewProviders
^^^^^^^^^^^^^^^^^^^^^^^


::

    'enabledPreviewProviders' => [
            'OC\Preview\PNG',
            'OC\Preview\JPEG',
            'OC\Preview\GIF',
            'OC\Preview\BMP',
            'OC\Preview\XBitmap',
            'OC\Preview\Krita',
            'OC\Preview\WebP',
            'OC\Preview\AVIF',
            'OC\Preview\MarkDown',
            'OC\Preview\TXT',
            'OC\Preview\OpenDocument',
        ],

Only register providers that have been explicitly enabled

The following providers are disabled by default due to performance or privacy
concerns:

 - ``OC\Preview\AVIFImagick``
 - ``OC\Preview\EMF``
 - ``OC\Preview\Font``
 - ``OC\Preview\HEIC``
 - ``OC\Preview\Illustrator``
 - ``OC\Preview\JP2``
 - ``OC\Preview\Movie``
 - ``OC\Preview\MovieRemote``
 - ``OC\Preview\MP3``
 - ``OC\Preview\MSOffice2003``
 - ``OC\Preview\MSOffice2007``
 - ``OC\Preview\MSOfficeDoc``
 - ``OC\Preview\PDF``
 - ``OC\Preview\Photoshop``
 - ``OC\Preview\Postscript``
 - ``OC\Preview\SGI``
 - ``OC\Preview\StarOffice``
 - ``OC\Preview\SVG``
 - ``OC\Preview\TGA``
 - ``OC\Preview\TIFF``

The following providers are disabled by default, because they provide an alternative to the built-in providers:
  - ``OC\Preview\Imaginary``
  - ``OC\Preview\ImaginaryPDF``

AVIF has two providers for the same mimetype. ``OC\Preview\AVIF`` is enabled
by default and decodes with GD, which handles AVIF only when PHP was built
against a libgd that supports it. ``OC\Preview\AVIFImagick`` covers the
builds where it was not, and registers only when ImageMagick reports an
AVIF delegate. Enabling it alongside the default is the useful case: GD is
tried first, and ImageMagick is tried after it if GD returns nothing.

Defaults to the following providers:

 - ``OC\Preview\PNG``
 - ``OC\Preview\JPEG``
 - ``OC\Preview\GIF``
 - ``OC\Preview\BMP``
 - ``OC\Preview\XBitmap``
 - ``OC\Preview\Krita``
 - ``OC\Preview\WebP``
 - ``OC\Preview\AVIF``
 - ``OC\Preview\MarkDown``
 - ``OC\Preview\TXT``
 - ``OC\Preview\OpenDocument``

metadata_max_filesize
^^^^^^^^^^^^^^^^^^^^^


::

    'metadata_max_filesize' => 256,

Maximum file size for file metadata generation.

Files larger than this limit will be skipped.

This limit helps bound resource usage during metadata generation. Actual
resource usage depends on the active metadata providers and how they
process files. As a rough guide, memory usage may scale with file size.

Default: 256 MiB.

max_file_conversion_filesize
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'max_file_conversion_filesize' => 100,

Maximum file size for file conversion.

Files larger than this limit will be skipped.

Raising this limit may increase conversion time, resource usage, and the
risk of timeouts or conversion failures depending on the provider.

Default: 100 MiB.

LDAP
----

Global settings used by LDAP User and Group Backend


ldapUserCleanupInterval
^^^^^^^^^^^^^^^^^^^^^^^


::

    'ldapUserCleanupInterval' => 51,

Defines the interval in minutes for the background job that checks user
existence and marks them as ready to be cleaned up. The number is always
minutes. Setting it to 0 disables the feature.

See command line (occ) methods ``ldap:show-remnants`` and ``user:delete``

Defaults to ``51`` minutes

sort_groups_by_name
^^^^^^^^^^^^^^^^^^^


::

    'sort_groups_by_name' => false,

Sort groups in the user settings by name instead of the user count

By enabling this, the user count beside the group name is disabled as well.

.. deprecated:: 29.0.0 Use the frontend instead or set the app config value ``group.sortBy`` for ``core`` to ``2``

Comments
--------

Global settings for the Comments infrastructure


comments.managerFactory
^^^^^^^^^^^^^^^^^^^^^^^


::

    'comments.managerFactory' => '\OC\Comments\ManagerFactory',

Replaces the default Comments Manager Factory. This can be utilized if an
own or 3rd-party CommentsManager should be used that – for instance – uses the
filesystem instead of the database to keep the comments.

Defaults to ``\OC\Comments\ManagerFactory``

Maintenance
-----------

These options are for halting user activity when you are performing server
maintenance.


maintenance
^^^^^^^^^^^


::

    'maintenance' => false,

Enable maintenance mode to disable Nextcloud

If you want to prevent users from logging in to Nextcloud before you start
doing some maintenance work, you need to set the value of the maintenance
parameter to true. Please keep in mind that users who are already logged in
are kicked out of Nextcloud instantly.

Defaults to ``false``

maintenance_window_start
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'maintenance_window_start' => 1,

UTC Hour for maintenance windows

Some background jobs only run once a day. When an hour is defined for this config,
the background jobs which advertise themselves as not time sensitive will be
delayed during the "working" hours and only run in the 4 hours after the given time.
This is, e.g., used for activity expiration, suspicious login training, and update checks.

A value of 1, e.g., will only run these background jobs between 01:00am UTC and 05:00am UTC.

Defaults to ``100`` which disables the feature

excluded_jobs
^^^^^^^^^^^^^


::

    'excluded_jobs' => [
            'OCA\\Files\\BackgroundJob\\DeleteOrphanedItems',
        ],

Background job classes that are never picked up by cron, webcron, AJAX
or ``occ background-job:worker``. The jobs stay registered and can still
be run manually with ``occ background-job:execute``.

Use the fully qualified class names as listed by ``occ background-job:list``.

Defaults to an empty array

ldap_log_file
^^^^^^^^^^^^^


::

    'ldap_log_file' => '',

Log all LDAP requests into a file

Warning: This heavily decreases the performance of the server and is only
meant to debug/profile the LDAP interaction manually.
Also, it might log sensitive data into a plain text file.

SSL
---


openssl
^^^^^^^


::

    'openssl' => [
            'config' => '/absolute/location/of/openssl.cnf',
        ],

Extra SSL options to be used for configuration.

Defaults to an empty array.

Memory caching backend configuration
------------------------------------

Available cache backends:

* ``\OC\Memcache\APCu``       APC user backend
* ``\OC\Memcache\ArrayCache`` In-memory array-based backend (not recommended)
* ``\OC\Memcache\Memcached``  Memcached backend
* ``\OC\Memcache\Redis``      Redis backend

Advice on choosing between the various backends:

* APCu should be easiest to install. Almost all distributions have packages.
  Use this for single user environment for all caches.
* Use Redis or Memcached for distributed environments.
  For the local cache (you can configure two) take APCu.


memcache.local
^^^^^^^^^^^^^^


::

    'memcache.local' => '\\OC\\Memcache\\APCu',

Memory caching backend for locally stored data

* Used for host-specific data, e.g., file paths

Defaults to ``none``

memcache.distributed
^^^^^^^^^^^^^^^^^^^^


::

    'memcache.distributed' => '\\OC\\Memcache\\Memcached',

Memory caching backend for distributed data

* Used for installation-specific data, e.g., database caching
* If unset, defaults to the value of memcache.local

Defaults to ``none``

memcache_customprefix
^^^^^^^^^^^^^^^^^^^^^


::

    'memcache_customprefix' => 'mycustomprefix',

Cache Key Prefix for Redis or Memcached

* Used for avoiding collisions in the cache system
* May be used for ACL restrictions in Redis

Defaults to ``''`` (empty string)

memcache.kvstore
^^^^^^^^^^^^^^^^


::

    'memcache.kvstore' => [

Connection details for the Key-Value store used for in-memory caching,
for example when using Valkey or Redis.

This is the brand-independent version of the ``redis`` and
``redis.cluster`` options below without depending on ``php-redis``
meaning no additional PHP extension needs to be installed.
Redis and Valkey 4.0 up to 8.0 are supported, for SSL support Redis v6 or higher is required,
Valkey 9 is supported but without support for numbered databased when using cluster mode.

Warning: If the cache server is not hosted on the same machine as Nextcloud,
this can have a network overhead compared to the ``php-redis`` based backend below.

Three topologies are supported:
a single server, a Sentinel managed replication set, and a
server cluster. Configure exactly one of ``server``, ``sentinel`` or
``seeds``.

For enhanced security, it is recommended to configure ACLs in
the cache server and configure the ``user`` and ``password`` (or a TLS
client certificate). Alternatively, you can also configure the cache
server to just use a ``password``.
See https://valkey.io/topics/security/ for more information when using Valkey.

server
^^^^^^


::

    'server' => [
                'host' => 'localhost', // can also be a Unix domain socket: '/tmp/cache.sock'
                'port' => 6379, // ignored for Unix domain sockets
                // Protocol used to connect. One of 'tcp', 'tls' or 'unix'.
                // When omitted it is derived from the host (a leading '/' means 'unix').
                'protocol' => 'tcp',
            ],

Single server setup.

Also used as the connection template for the ``sentinel`` managed
primary / replica connections.

Sentinel managed replication setup.
-----------------------------------

Provide the name of the monitored service and one entry per Sentinel
node. Each seed uses the same format as the ``server`` entry above.
Uncomment to enable and remove the ``server`` / ``seeds`` entries.


user
^^^^


::

    //'seeds' => [
            //    ['host' => 'localhost', 'port' => 7000],
            //    ['host' => 'localhost', 'port' => 7001],
            //],

            // Optional: username, only sent when the cache server uses ACLs.
            'user' => '',
            // Optional: if not defined, no password will be used.
            'password' => '',
            // Optional: select a numbered database. Only supported for single
            // servers and Sentinel setups, clusters always use database 0.
            'dbindex' => 0,
            // Optional: connection timeout in seconds (float). 0 means no timeout.
            'timeout' => 0.0,
            // Optional: read/write timeout in seconds (float). 0 means no timeout.
            'read_timeout' => 0.0,
            // Optional: keep the connection open across requests. Defaults to false.
            'persistent' => false,
            // Optional: when the 'tls' protocol is used, provide the SSL context.
            // SSL context options, see https://www.php.net/manual/en/context.ssl.php
            //'ssl_context' => [
            //    'local_cert' => '/certs/cache.crt',
            //    'local_pk' => '/certs/cache.key',
            //    'cafile' => '/certs/ca.crt',
            //],
        ],

Cluster setup.

Provide some or all of the cluster nodes to bootstrap discovery.
Each seed uses the same format as the ``server`` entry above.
Uncomment to enable and remove the ``server`` / ``sentinel`` entries.

redis
^^^^^


::

    'redis' => [
            'host' => 'localhost', // can also be a Unix domain socket: '/tmp/redis.sock'
            'port' => 6379,
            'timeout' => 0.0,
            'read_timeout' => 0.0,
            'user' => '', // Optional: if not defined, no password will be used.
            'password' => '', // Optional: if not defined, no password will be used.
            'dbindex' => 0, // Optional: if undefined, SELECT will not run and will use Redis Server's default DB Index.
            // If Redis in-transit encryption is enabled, provide certificates
            // SSL context https://www.php.net/manual/en/context.ssl.php
            'ssl_context' => [
                'local_cert' => '/certs/redis.crt',
                'local_pk' => '/certs/redis.key',
                'cafile' => '/certs/ca.crt'
            ]
        ],

Connection details for Redis to use for memory caching in a single server configuration.

For enhanced security, it is recommended to configure Redis
to require a password. See http://redis.io/topics/security
for more information.

We also support Redis SSL/TLS encryption as of version 6.
See https://redis.io/topics/encryption for more information.

redis.cluster
^^^^^^^^^^^^^


::

    'redis.cluster' => [
            'seeds' => [ // provide some or all of the cluster servers to bootstrap discovery, port required
                'localhost:7000',
                'localhost:7001',
            ],
            'timeout' => 0.0,
            'read_timeout' => 0.0,
            'failover_mode' => \RedisCluster::FAILOVER_ERROR,
            'user' => '', // Optional: if not defined, no password will be used.
            'password' => '', // Optional: if not defined, no password will be used.
            // If Redis in-transit encryption is enabled, provide certificates
            // SSL context https://www.php.net/manual/en/context.ssl.php
            'ssl_context' => [
                'local_cert' => '/certs/redis.crt',
                'local_pk' => '/certs/redis.key',
                'cafile' => '/certs/ca.crt'
            ]
        ],

Connection details for a Redis Cluster.

Redis Cluster support requires the PHP module phpredis in version 3.0.0 or
higher.

Available failover modes:
 - ``\RedisCluster::FAILOVER_NONE`` - only send commands to master nodes (default)
 - ``\RedisCluster::FAILOVER_ERROR`` - failover to slaves for read commands if master is unavailable (recommended)
 - ``\RedisCluster::FAILOVER_DISTRIBUTE`` - randomly distribute read commands across master and slaves



.. warning::

  ``\RedisCluster::FAILOVER_DISTRIBUTE`` is a not recommended setting, and we strongly
  suggest to not use it if you use Redis for file locking. Due to the way Redis
  is synchronized, it could happen that the read for an existing lock is
  scheduled to a slave that is not fully synchronized with the connected master
  which then causes a FileLocked exception.

See https://redis.io/topics/cluster-spec for details about the Redis cluster

Authentication works with phpredis version 4.2.1+. See
https://github.com/phpredis/phpredis/commit/c5994f2a42b8a348af92d3acb4edff1328ad8ce1

memcached_servers
^^^^^^^^^^^^^^^^^


::

    'memcached_servers' => [
            // hostname, port and optional weight
            // or path and port 0 for Unix socket. Also see:
            // https://www.php.net/manual/en/memcached.addservers.php
            // https://www.php.net/manual/en/memcached.addserver.php
            ['localhost', 11211],
            //array('other.host.local', 11211),
        ],

Server details for one or more Memcached servers to use for memory caching.

memcached_options
^^^^^^^^^^^^^^^^^


::

    'memcached_options' => [
            // Set timeouts to 50ms
            \Memcached::OPT_CONNECT_TIMEOUT => 50,
            \Memcached::OPT_RETRY_TIMEOUT => 50,
            \Memcached::OPT_SEND_TIMEOUT => 50,
            \Memcached::OPT_RECV_TIMEOUT => 50,
            \Memcached::OPT_POLL_TIMEOUT => 50,

            // Enable compression
            \Memcached::OPT_COMPRESSION => true,

            // Turn on consistent hashing
            \Memcached::OPT_LIBKETAMA_COMPATIBLE => true,

            // Enable Binary Protocol
            \Memcached::OPT_BINARY_PROTOCOL => true,

            // Binary serializer will be enabled if the igbinary PECL module is available
            //\Memcached::OPT_SERIALIZER => \Memcached::SERIALIZER_IGBINARY,
        ],

Connection options for Memcached

cache_path
^^^^^^^^^^


::

    'cache_path' => '',

Location of the cache folder, defaults to ``data/$user/cache`` where
``$user`` is the current user. When specified, the format will change to
``$cache_path/$user`` where ``$cache_path`` is the configured cache directory
and ``$user`` is the user.

Defaults to ``''`` (empty string)

cache_chunk_gc_ttl
^^^^^^^^^^^^^^^^^^


::

    'cache_chunk_gc_ttl' => 60 * 60 * 24,

TTL of chunks located in the cache folder before they're removed by
garbage collection (in seconds). Increase this value if users have
issues uploading very large files via the Nextcloud Client as upload isn't
completed within one day.

Defaults to ``60*60*24`` (1 day)

cache_app_config
^^^^^^^^^^^^^^^^


::

    'cache_app_config' => true,

Enable caching of the app config values.

If enabled the app config will be cached locally for a short TTL,
reducing database load significantly on larger setups.

Defaults to ``true``

Using Object Store with Nextcloud
---------------------------------


objectstore
^^^^^^^^^^^


::

    'objectstore' => [
            'class' => 'OC\\Files\\ObjectStore\\Swift',
            'arguments' => [
                // trystack will use your Facebook ID as the username
                'username' => 'facebook100000123456789',
                // in the trystack dashboard, go to user -> settings -> API Password to
                // generate a password
                'password' => 'Secr3tPaSSWoRdt7',
                // must already exist in the objectstore, name can be different
                'container' => 'nextcloud',
                // prefix to prepend to the fileid, default is 'oid:urn:'
                'objectPrefix' => 'oid:urn:',
                // create the container if it does not exist. default is false
                'autocreate' => true,
                // required, dev-/trystack defaults to 'RegionOne'
                'region' => 'RegionOne',
                // The Identity / Keystone endpoint
                'url' => 'http://8.21.28.222:5000/v2.0',
                // uploadPartSize: size of the uploaded chunks, defaults to 524288000
                'uploadPartSize' => 524288000,
                // required on dev-/trystack
                'tenantName' => 'facebook100000123456789',
                // dev-/trystack uses swift by default, the lib defaults to 'cloudFiles'
                // if omitted
                'serviceName' => 'swift',
                // The Interface / URL Type, optional
                'urlType' => 'internal',
                // Maximum amount of data that can be uploaded
                'totalSizeLimit' => 1024 * 1024 * 1024,
            ],
        ],

This example shows how to configure Nextcloud to store all files in a
Swift object storage.

It is important to note that Nextcloud in object store mode will expect
exclusive access to the object store container because it only stores the
binary data for each file. The metadata is currently kept in the local
database for performance reasons.



.. warning::

  The current implementation is incompatible with any app that uses
  direct file I/O and circumvents our virtual filesystem. That includes
  Encryption and Gallery. Gallery will store thumbnails directly in the
  filesystem, and encryption will cause severe overhead because key files need
  to be fetched in addition to any requested file.

objectstore
^^^^^^^^^^^


::

    'objectstore' => [
            'class' => 'OC\\Files\\ObjectStore\\Swift',
            'arguments' => [
                'autocreate' => true,
                'user' => [
                    'name' => 'swift',
                    'password' => 'swift',
                    'domain' => [
                        'name' => 'default',
                    ],
                ],
                'scope' => [
                    'project' => [
                        'name' => 'service',
                        'domain' => [
                            'name' => 'default',
                        ],
                    ],
                ],
                'tenantName' => 'service',
                'serviceName' => 'swift',
                'region' => 'regionOne',
                'url' => 'http://yourswifthost:5000/v3',
                'bucket' => 'nextcloud',
            ],
        ],

To use Swift V3

objectstore
^^^^^^^^^^^


::

    'objectstore' => [
            'class' => 'OC\\Files\\ObjectStore\\S3',
            'arguments' => [
                'bucket' => 'nextcloud',
                'key' => 'your-access-key',
                'secret' => 'your-secret-key',
                'hostname' => 's3.example.com',
                'port' => 443,
                'use_ssl' => true,
                'region' => 'us-east-1',
                // optional: Maximum number of retry attempts for failed S3 requests
                // Default: 5
                'retriesMaxAttempts' => 5,
                // Data Integrity Protections for Amazon S3 (https://docs.aws.amazon.com/sdkref/latest/guide/feature-dataintegrity.html)
                // Valid values are "when_required" (default) and "when_supported".
                // To ensure compatibility with 3rd party S3 implementations, Nextcloud disables it by default. However, if you are
                // using Amazon S3 (or any other implementation that supports it) we recommend enabling it by using "when_supported".
                'request_checksum_calculation' => 'when_required',
                'response_checksum_validation' => 'when_required',
            ],
        ],

To use S3 object storage

objectstore
^^^^^^^^^^^


::

    'objectstore' => [
            'class' => 'OC\\Files\\ObjectStore\\Azure',
            'arguments' => [
                'container' => 'nextcloud',
                'account_name' => 'your-storage-account',
                'account_key' => 'your-base64-account-key',
                // optional: blob service endpoint, e.g. for sovereign clouds, Azure Stack or Azurite.
                // Default: https://<account_name>.blob.core.windows.net
                'endpoint' => 'https://your-storage-account.blob.core.windows.net',
                // optional: create the container if it does not exist. Default: false
                'autocreate' => false,
                // optional: objects larger than this are uploaded in blocks of this size, in bytes.
                // Every block is buffered in a temporary file during the upload. Default: 33554432 (32 MiB)
                'upload_block_size' => 33554432,
                // optional: Azure Storage service version, for environments that do not support the default yet
                'api_version' => '2025-01-05',
                // optional: maximum number of retries for failed requests. Default: 3
                'retries' => 3,
                // optional: connect timeout and total request timeout in seconds, 0 means no limit.
                // Default: 5 and 0
                'connect_timeout' => 5,
                'timeout' => 0,
                // optional: use the CA bundle managed by Nextcloud instead of the system bundle. Default: false
                'use_nextcloud_bundle' => false,
                // optional: let clients download files directly from Azure with short-lived read-only
                // shared access signatures instead of through Nextcloud. Default: false
                'use_presigned_url' => false,
            ],
        ],

To use Azure Blob Storage

objectstore.multibucket.preview-distribution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'objectstore.multibucket.preview-distribution' => false,

If this is set to true and a multibucket object store is configured, then
newly created previews are put into 256 dedicated buckets.

Those buckets are named like the multibucket version but with the postfix
``-preview-NUMBER`` where NUMBER is between 0 and 255.

Keep in mind that only previews of files are put in there that don't have
some already. Otherwise, the old bucket will be used.

To migrate existing previews to this new multibucket distribution of previews,
use the occ command ``preview:repair``. For now, this will only migrate
previews that were generated before Nextcloud 19 in the flat
``appdata_INSTANCEID/previews/FILEID`` folder structure.

Sharing
-------

Global settings for Sharing


sharing.managerFactory
^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.managerFactory' => '\OC\Share20\ProviderFactory',

Replaces the default Share Provider Factory. This can be utilized if
own or 3rd-party Share Providers are used that – for instance – use the
filesystem instead of the database to keep the share information.

Defaults to ``\OC\Share20\ProviderFactory``

sharing.enable_mail_link_password_expiration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.enable_mail_link_password_expiration' => false,

Enables expiration for link share passwords sent by email (sharebymail).

The passwords will expire after the configured interval; the users can
still request a new one on the public link page.

sharing.mail_link_password_expiration_interval
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.mail_link_password_expiration_interval' => 3600,

Expiration interval for passwords, in seconds.

sharing.maxAutocompleteResults
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.maxAutocompleteResults' => 25,

Define max number of results returned by the search for auto-completion of
users, groups, etc. The value must not be lower than 0 (for unlimited).

If more, different sources are requested (e.g., different user backends; or
both users and groups), the value is applied per source and might not be
truncated after collecting the results. I.e., more results can appear than
configured here.

Default is 25.

sharing.minSearchStringLength
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.minSearchStringLength' => 0,

Define the minimum length of the search string before we start auto-completion
Default is no limit (value set to 0)

sharing.enable_share_accept
^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.enable_share_accept' => false,

Set to true to enable that internal shares need to be accepted by the users by default.

Users can change this for their account in their personal sharing settings

sharing.force_share_accept
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.force_share_accept' => false,

Set to ``true`` to enforce that internal shares need to be accepted

sharing.allow_custom_share_folder
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.allow_custom_share_folder' => true,

Set to ``false`` to prevent users from setting a custom share_folder

share_folder
^^^^^^^^^^^^


::

    'share_folder' => '/',

Define a default folder for shared files and folders other than root.

Changes to this value will only have effect on new shares.

Defaults to ``/``

sharing.enable_share_mail
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.enable_share_mail' => true,

Set to ``false`` to stop sending a mail when users receive a share

sharing.allow_disabled_password_enforcement_groups
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.allow_disabled_password_enforcement_groups' => false,

Set to true to enable the feature to add exceptions for share password enforcement

transferIncomingShares
^^^^^^^^^^^^^^^^^^^^^^


::

    'transferIncomingShares' => false,

Set to true to always transfer incoming shares by default
when running ``occ files:transfer-ownership``.

Defaults to ``false``, so incoming shares are not transferred if not specifically requested
by a command line argument.

Federated Cloud Sharing
-----------------------


sharing.federation.allowSelfSignedCertificates
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.federation.allowSelfSignedCertificates' => false,

Allow self-signed certificates for federated shares

sharing.federation.request_timeout
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.federation.request_timeout' => 10,

The timeout in seconds for requests made to remote servers when accessing
federated shares, e.g. fetching the share info or checking whether the
remote server is reachable. Increase it if the remote server is slow to
answer, e.g. under heavy load.

Defaults to ``10`` seconds.

sharing.federation.ocm.apiVersion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.federation.ocm.apiVersion' => '',

Override the ``apiVersion`` advertised in the local OCM discovery document.

Setting this to a non-empty string also removes the non-standard ``version``
field. Leave empty for compatibility with older Nextcloud servers.

Defaults to ``''`` (empty string)

sharing.federation.ocm.removePublicKey
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'sharing.federation.ocm.removePublicKey' => false,

Remove the non-standard ``publicKey`` field from the local OCM discovery
document. Enable this only when all federated peers support RFC 9421 HTTP
signatures, for example when all peers run Nextcloud 35 or higher.

Defaults to ``false``

Hashing
-------


hashing_default_password
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'hashing_default_password' => false,

By default, Nextcloud will use the Argon2 password hashing if available.

However, if for whatever reason you want to stick with the PASSWORD_DEFAULT
of your PHP version, then set the setting to true.

Nextcloud uses the Argon2 algorithm (with PHP >= 7.2) to create hashes by its
own and exposes its configuration options as following. More information can
be found at: https://www.php.net/manual/en/function.password-hash.php

hashingThreads
^^^^^^^^^^^^^^


::

    'hashingThreads' => PASSWORD_ARGON2_DEFAULT_THREADS,

The number of CPU threads to be used by the algorithm for computing a hash.

The value must be an integer, and the minimum value is ``1``. Rationally, it does
not help to provide a number higher than the available threads on the machine.
Values that undershoot the minimum will be ignored in favor of the minimum.

hashingMemoryCost
^^^^^^^^^^^^^^^^^


::

    'hashingMemoryCost' => PASSWORD_ARGON2_DEFAULT_MEMORY_COST,

The memory in KiB to be used by the algorithm for computing a hash. The value
must be an integer, and the minimum value is 8 times the number of CPU threads.

Values that undershoot the minimum will be ignored in favor of the minimum.

hashingTimeCost
^^^^^^^^^^^^^^^


::

    'hashingTimeCost' => PASSWORD_ARGON2_DEFAULT_TIME_COST,

The number of iterations that are used by the algorithm for computing a hash.

The value must be an integer, and the minimum value is ``1``. Values that
undershoot the minimum will be ignored in favor of the minimum.

hashingCost
^^^^^^^^^^^


::

    'hashingCost' => 10,

The hashing cost used by hashes generated by Nextcloud
Using a higher value requires more time and CPU power to calculate the hashes

All other configuration options
-------------------------------


dbdriveroptions
^^^^^^^^^^^^^^^


::

    'dbdriveroptions' => [
            PDO::MYSQL_ATTR_SSL_CA => '/file/path/to/ca_cert.pem',
            PDO::MYSQL_ATTR_SSL_KEY => '/file/path/to/mysql-client-key.pem',
            PDO::MYSQL_ATTR_SSL_CERT => '/file/path/to/mysql-client-cert.pem',
            PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT => false,
            PDO::MYSQL_ATTR_INIT_COMMAND => 'SET wait_timeout = 28800'
        ],

Additional driver options for the database connection, e.g., to enable SSL
encryption in MySQL or specify a custom wait timeout on a cheap hoster.

When setting up TLS/SSL for encrypting the connections, you need to ensure that
the passed keys and certificates are readable by the PHP process. In addition,
``PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT`` might need to be set to false, if the
database server's certificate CN does not match with the hostname used to connect.
The standard behavior here is different from the MySQL/MariaDB CLI client, which
does not verify the server cert except ``--ssl-verify-server-cert`` is passed manually.

sqlite.journal_mode
^^^^^^^^^^^^^^^^^^^


::

    'sqlite.journal_mode' => 'WAL',

SQLite3 journal mode can be specified using this configuration parameter -
can be ``'WAL'`` or ``'DELETE'``. See https://www.sqlite.org/wal.html for more details.

sqlite.busy_timeout
^^^^^^^^^^^^^^^^^^^


::

    'sqlite.busy_timeout' => 30000,

Number of milliseconds a SQLite3 connection will wait for a lock held by
another connection to clear before giving up with a "database is locked"
error. See https://www.sqlite.org/pragma.html#pragma_busy_timeout for
more details.

With the journal mode ``'WAL'``, starting a transaction also waits for the write
lock for up to this time and then starts without it.

A transaction without the write lock doesn't wait again if it has read something
before. Its first write fails right away if another connection is writing, or has
written since in the journal mode ``'WAL'``.

mysql.utf8mb4
^^^^^^^^^^^^^


::

    'mysql.utf8mb4' => false,

During setup, if requirements are met (see below), this setting is set to true
to enable MySQL to handle 4-byte characters instead of 3-byte characters.

To convert an existing 3-byte setup to a 4-byte setup, configure the MySQL
parameters as described below and run the migration command:
``./occ db:convert-mysql-charset``
This config setting will be automatically updated after a successful migration.

Refer to the documentation for more details.

MySQL requires specific settings for longer indexes (> 767 bytes), which are
necessary for 4-byte character support::

    [mysqld]
    innodb_large_prefix=ON
    innodb_file_format=Barracuda
    innodb_file_per_table=ON

Tables will be created with:
 * character set: ``utf8mb4``
 * collation:     ``utf8mb4_bin``
 * row_format:    ``dynamic``

See:
 * https://dev.mysql.com/doc/refman/5.7/en/charset-unicode-utf8mb4.html
 * https://dev.mysql.com/doc/refman/5.7/en/innodb-parameters.html#sysvar_innodb_large_prefix
 * https://mariadb.com/kb/en/mariadb/xtradbinnodb-server-system-variables/#innodb_large_prefix
 * http://www.tocker.ca/2013/10/31/benchmarking-innodb-page-compression-performance.html
 * http://mechanics.flite.com/blog/2014/07/29/using-innodb-large-prefix-to-avoid-error-1071/

mysql.collation
^^^^^^^^^^^^^^^


::

    'mysql.collation' => null,

For search queries in the database, a default collation is chosen based on the
character set. In some cases, a different collation is desired, such as for
accent-sensitive searches.

MariaDB and MySQL share some collations, but also have incompatible ones,
depending on the database server version.

This option allows overriding the automatic collation choice. Example::

    'mysql.collation' => 'utf8mb4_0900_as_ci',

This setting does not affect table creation or setup, where utf8[mb4]_bin is
always used. It applies only to SQL queries using LIKE comparison operators.

pgsql_ssl
^^^^^^^^^


::

    'pgsql_ssl' => [
            'mode' => '',
            'cert' => '',
            'rootcert' => '',
            'key' => '',
            'crl' => '',
        ],

PostgreSQL SSL connection

supportedDatabases
^^^^^^^^^^^^^^^^^^


::

    'supportedDatabases' => [
            'sqlite',
            'mysql',
            'pgsql',
            'oci',
        ],

Database types supported for installation.

Available:
 - sqlite (SQLite3)
 - mysql (MySQL)
 - pgsql (PostgreSQL)
 - oci (Oracle)

Defaults to:
 - sqlite (SQLite3)
 - mysql (MySQL)
 - pgsql (PostgreSQL)

tempdirectory
^^^^^^^^^^^^^


::

    'tempdirectory' => '/tmp/nextcloudtemp',

Override the location where Nextcloud stores temporary files. Useful in setups
where the system temporary directory is on a limited-space ramdisk, restricted,
or when using external storage that does not support streaming.

The web server user/PHP must have write access to this directory. Ensure that
PHP configuration recognizes this as a valid temporary directory by setting
the TMP, TMPDIR, and TEMP environment variables accordingly. Additional
permissions may be required for AppArmor or SELinux.

updatedirectory
^^^^^^^^^^^^^^^


::

    'updatedirectory' => '',

Override the location where Nextcloud stores update files during updates.

Useful when the default ``datadirectory`` is on a network disk like NFS or is
otherwise restricted. Defaults to the value of ``datadirectory`` if unset.

If set, the directory must be located outside the Nextcloud installation
directory and writable by the web server user.

forbidden_filenames
^^^^^^^^^^^^^^^^^^^


::

    'forbidden_filenames' => ['.htaccess'],

Block specific files or filenames, disallowing uploads or access (read and write).

``.htaccess`` is blocked by default.



.. warning::

  Use this only if you understand the implications.



.. note::

  This list is case-insensitive.

Defaults to ``['.htaccess']``

forbidden_filename_basenames
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'forbidden_filename_basenames' => [],

Disallow uploads of files with specific basenames. Matching existing files
cannot be updated, and no new files can be created in matching folders.

The basename is the filename without the extension, e.g., for "archive.tar.gz",
the basename is "archive".



.. note::

  This list is case-insensitive.

Defaults to ``[]`` (empty array)

forbidden_filename_characters
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'forbidden_filename_characters' => [],

Block specific characters in filenames. Useful for filesystems or operating
systems (e.g., Windows) that do not support certain characters. Matching
existing files cannot be updated, and no new files can be created in matching
folders.

The ``/`` and ``\`` characters, as well as ASCII characters [0-31], are always
forbidden.

Example for Windows: ``['?', '<', '>', ':', '*', '|', '"']``
See: https://en.wikipedia.org/wiki/Comparison_of_file_systems#Limits

Defaults to ``[]`` (empty array)

forbidden_filename_extensions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'forbidden_filename_extensions' => ['.part', '.filepart'],

Deny specific file extensions. Matching existing files cannot be updated, and
no new files can be created in matching folders.

The ``'.part'`` extension is always forbidden, as it is used internally by Nextcloud.

Defaults to ``['.filepart', '.part']``

theme
^^^^^


::

    'theme' => '',

Specify the name of a theme to apply to Nextcloud. Themes are located in
``nextcloud/themes/`` by default.

Defaults to the theming app, included since Nextcloud 9.

enforce_theme
^^^^^^^^^^^^^


::

    'enforce_theme' => '',

Enforce a specific user theme, disabling user theming settings. Must be a
valid ITheme ID, e.g., ``dark``, ``dark-highcontrast``, ``default``, ``light``,
``light-highcontrast``, ``opendyslexic``.

theming.standalone_window.enabled
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'theming.standalone_window.enabled' => true,

Enable or disable Progressive Web App (PWA) functionality, which allows
browsers to open web applications in dedicated windows.

Defaults to ``true``

cipher
^^^^^^


::

    'cipher' => 'AES-256-CTR',

Specify the default cipher for encrypting files. Supported ciphers:
 - AES-256-CTR
 - AES-128-CTR
 - AES-256-CFB
 - AES-128-CFB

Defaults to ``AES-256-CTR``

encryption.use_legacy_base64_encoding
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'encryption.use_legacy_base64_encoding' => false,

Use the legacy base64 format for encrypted files instead of the more
space-efficient binary format. This affects only newly written files; existing
encrypted files remain readable regardless of the format.

Defaults to ``false``

minimum.supported.desktop.version
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'minimum.supported.desktop.version' => '3.4.50',

Specify the minimum Nextcloud desktop client version allowed to sync with this
server. Connections from earlier clients will be denied. Defaults to the
minimum officially supported version at the time of this server release.

Changing this may cause older, unsupported clients to malfunction, potentially
leading to data loss or unexpected behavior.

Defaults to ``3.4.50``

maximum.supported.desktop.version
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'maximum.supported.desktop.version' => '99.99.99',

Specify the maximum Nextcloud desktop client version allowed to sync with this
server. Connections from later clients will be denied.

Defaults to ``99.99.99``

localstorage.allowsymlinks
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'localstorage.allowsymlinks' => false,

Allow local storage to contain symlinks.



.. warning::

  Not recommended, as this allows Nextcloud to access files outside the
  data directory, posing a potential security risk.

Defaults to ``false``

localstorage.umask
^^^^^^^^^^^^^^^^^^


::

    'localstorage.umask' => 0022,

Nextcloud overrides umask to ensure suitable access permissions regardless of
web server or PHP-FPM configuration. Modifying this value has security
implications and may cause issues with the installation.

Most installations should not modify this value.

Defaults to ``0022``

localstorage.unlink_on_truncate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'localstorage.unlink_on_truncate' => false,

Allow storage systems that do not support modifying existing files to overcome
this limitation by removing files before overwriting.

Defaults to ``false``

localstorage.min_free_space
^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'localstorage.min_free_space' => 100 * 1024 * 1024,

Amount of physical disk space (in bytes) to keep available on the data
directory's filesystem. The free space reported for local storage is
reduced by this margin, so uploads are rejected before the disk is
actually full. This prevents users (in particular those with unlimited
quota) from filling up all available space, which would starve the
database, temporary files and logs and can render the instance
unrecoverable.

Set this to a value large enough to keep the instance operational, or
to ``0`` to report the free space as-is.

Defaults to 100 MiB

quota_include_external_storage
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'quota_include_external_storage' => false,

Include external storage mounts in quota calculations.

When enabled, user storage quotas will also include files stored on
external storage mounts (such as SMB, SFTP, S3, etc.) that are
configured for the user (either as personal or global/system mounts).

Only files visible to the user at these mount points are counted towards
their quota. Files only visible to other users (on their own mounts) are
not counted.

By default, system/global external storage mounts are shared: every user
given access sees the same files and folders from the external storage. To
have per-user isolation, configure the mount with user-specific path or
credentials, or utilize a personal mount.

Enabling this option may impact performance if external storages are slow
or unreliable.

Warning: This setting is considered EXPERIMENTAL and may not work with all
external storage backends.

Defaults to ``false``.

external_storage.auth_availability_delay
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'external_storage.auth_availability_delay' => 1800,

When an external storage is unavailable (e.g., due to failed authentication),
it is flagged as such for a specified duration. For authentication failures,
this delay can be customized to reduce the likelihood of account lockouts in
systems like Active Directory.

Defaults to ``1800`` seconds (30 minutes)

files_external_allow_create_new_local
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'files_external_allow_create_new_local' => false,

Allow creation of external storages of type "Local" via the web interface and
APIs. When disabled, local storages can still be created using the occ command::

    occ files_external:create /mountpoint local null::null -c datadir=/path/to/data

Defaults to ``false``

filesystem_check_changes
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'filesystem_check_changes' => 0,

Specify how often the local filesystem (Nextcloud data/ directory and NFS
mounts in data/) is checked for changes made outside Nextcloud. This does not
apply to external storage.

- ``0`` -> Never check the filesystem for outside changes, improving performance when no external changes are expected.
- ``1`` -> Check each file or folder at most once per request, recommended for general use if outside changes are possible.

Defaults to ``0``

part_file_in_storage
^^^^^^^^^^^^^^^^^^^^


::

    'part_file_in_storage' => true,

Control where temporary ".part" files are written during direct (non-chunked)
uploads.

While an upload is in progress, Nextcloud writes data to a temporary ".part"
file and renames it to the final filename when the upload completes.

- true: create the temporary ".part" file in the destination storage/path.
  This typically avoids cross-storage moves and can improve reliability and
  performance on backends where rename within the same storage is cheap/atomic.
- false: create the temporary ".part" file in the user's root folder first.
  This may help with some external storages that have limited rename/move
  behavior, but can add extra copy/move overhead.

Note: This setting applies to direct (non-chunked) uploads only. Chunked/
resumable uploads use a separate uploads staging mechanism and are not
controlled by this option.

Defaults to ``true``.

filesystem_cache_readonly
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'filesystem_cache_readonly' => false,

Read-only mode for scan/detection reconciliation writes to filecache.

When true, Nextcloud does not store filecache metadata changes that are
identified through scanner/change-detection reconciliation paths (global:
all storages).

Scope note:

- Nextcloud-originated operations (UI/WebDAV/clients) are generally
  handled through normal application write paths and thus will still
  update filecache even when this is set to true.
- Reconciliation/refresh paths are prevented from writing back discovered
  metadata deltas while this is enabled.

Practical effect:

- Changes made directly on storage outside Nextcloud are generally not
  reflected while enabled.
- Some metadata-dependent behavior can appear stale until this parameter
  is disabled (permitting reconciliation writes again).

Warning: This is an expert/global setting for specialized environments and
is intentionally not default-safe for general deployments.

Defaults to ``false``.

trusted_proxies
^^^^^^^^^^^^^^^


::

    'trusted_proxies' => ['203.0.113.45', '198.51.100.128', '192.168.2.0/24'],

List of trusted proxy servers. Supported formats:

- IPv4 addresses, e.g., ``192.168.2.123``
- IPv4 ranges in CIDR notation, e.g., ``192.168.2.0/24``
- IPv6 addresses, e.g., ``fd9e:21a7:a92c:2323::1``
- IPv6 ranges in CIDR notation, e.g., ``2001:db8:85a3:8d3:1319:8a20::/95``

If a request's ``REMOTE_ADDR`` matches an address here, it is treated as a proxy,
and the client IP is read from the HTTP header specified in
``forwarded_for_headers`` instead of ``REMOTE_ADDR``.

Ensure ``forwarded_for_headers`` is configured if ``trusted_proxies`` is set.

Defaults to ``[]`` (empty array)

forwarded_for_headers
^^^^^^^^^^^^^^^^^^^^^


::

    'forwarded_for_headers' => ['HTTP_X_FORWARDED_FOR'],

HTTP header keys containing the original client IP address as provided by a
trusted reverse proxy.

This setting is used only when the request originates from an address listed in
``trusted_proxies``. The de facto standard ``X-Forwarded-For`` header, exposed
as ``HTTP_X_FORWARDED_FOR``, is Nextcloud's default, so this setting often does
not need to be configured. See
https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Forwarded-For
for details.

Only add headers that are set or sanitized by a trusted proxy. Incorrect
configuration allows clients to spoof their IP address, bypass access
controls, and make logs unreliable.

Header values may contain a comma-separated list of IP addresses. The
rightmost non-proxy address is used.

Defaults to ``['HTTP_X_FORWARDED_FOR']``.

allowed_admin_ranges
^^^^^^^^^^^^^^^^^^^^


::

    'allowed_admin_ranges' => ['192.0.2.42/32', '233.252.0.0/24', '2001:db8::13:37/64'],

List of trusted IP ranges for admin actions. If non-empty, all admin actions
must originate from IPs within these ranges.

Supported formats:
- IPv4 addresses or ranges, e.g., ``192.0.2.42/32``, ``233.252.0.0/24``
- IPv6 addresses or ranges, e.g., ``2001:db8::13:37/64``

Defaults to ``[]`` (empty array)

allowed_no_password_confirmation_ranges
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'allowed_no_password_confirmation_ranges' => ['192.0.2.42/32', '233.252.0.0/24', '2001:db8::13:37/64'],

List of trusted IP ranges that can bypass password confirmation.

If non-empty, all endpoints marked with the PasswordConfirmationRequired attribute
won't need a password confirmation when originating from IPs within these ranges.

Supported formats:
- IPv4 addresses or ranges, e.g., ``192.0.2.42/32``, ``233.252.0.0/24``
- IPv6 addresses or ranges, e.g., ``2001:db8::13:37/64``

Defaults to ``[]`` (empty array)

max_filesize_animated_gifs_public_sharing
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'max_filesize_animated_gifs_public_sharing' => 10,

Maximum file size (in megabytes) for animating GIFs on public sharing pages.

If a GIF exceeds this size, a static preview is shown.

Set to ``-1`` for no limit.

Defaults to ``10`` megabytes

filelocking.enabled
^^^^^^^^^^^^^^^^^^^


::

    'filelocking.enabled' => true,

Enable transactional file locking. This prevents simultaneous processes
from writing to the same files, which can cause data corruption.

Disabling this is strongly discouraged unless you are using an external
file locking provider.

Defaults to ``true``

filelocking.ttl
^^^^^^^^^^^^^^^


::

    'filelocking.ttl' => 60 * 60,

Set the lock's time-to-live (TTL) in seconds. Locks older than this are
automatically cleaned up.

Defaults to ``3600`` seconds (1 hour) or the PHP ``max_execution_time``,
whichever is higher.

memcache.locking
^^^^^^^^^^^^^^^^


::

    'memcache.locking' => '\\OC\\Memcache\\Redis',

Memory caching backend for file locking. Redis is highly recommended to avoid
data loss, as many memcache backends may evict values unexpectedly.

Defaults to ``none``

filelocking.debug
^^^^^^^^^^^^^^^^^


::

    'filelocking.debug' => false,

Enable debug logging for file locking. This can generate a large volume of log
entries, potentially causing performance degradation and large log files on
busy instances.

Use with ``log.condition`` to limit logging in production environments.

Defaults to ``false``

upgrade.disable-web
^^^^^^^^^^^^^^^^^^^


::

    'upgrade.disable-web' => false,

Disable the web-based updater.

Defaults to ``false``

upgrade.cli-upgrade-link
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'upgrade.cli-upgrade-link' => '',

Customize the CLI upgrade documentation link.

user_ini_additional_lines
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'user_ini_additional_lines' => '',

Additional line(s) (string or array of strings)
that will be added to .user.ini on each update by the updater.

Defaults to ``''`` (empty string)

documentation_url.server_logs
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'documentation_url.server_logs' => '',

Customize the server logs documentation link for exception handling.

debug
^^^^^


::

    'debug' => false,

Enable debugging mode for Nextcloud. Only use for local development, not in
production, as it disables minification and outputs additional debug
information.

Defaults to ``false``

data-fingerprint
^^^^^^^^^^^^^^^^


::

    'data-fingerprint' => '',

Set the data fingerprint for the current data served. Used by clients to
detect if a backup has been restored. Update this by running::

    occ maintenance:data-fingerprint

Changing or deleting this value may cause connected clients to stall until
conflicts are resolved.

Defaults to ``''`` (empty string)

configfilemode
^^^^^^^^^^^^^^


::

    'configfilemode' => 0640,

config.php file mode in octal notation.

Defaults to ``0640`` (writable by user, readable by group).

copied_sample_config
^^^^^^^^^^^^^^^^^^^^


::

    'copied_sample_config' => true,

This entry serves as a warning if the sample configuration was copied.

DO NOT ADD THIS TO YOUR CONFIGURATION!

Ensure all settings are modified only after consulting the documentation.

lookup_server
^^^^^^^^^^^^^


::

    'lookup_server' => 'https://lookup.nextcloud.com',

Use a custom lookup server to publish user data.

Defaults to ``https://lookup.nextcloud.com``

gs.enabled
^^^^^^^^^^


::

    'gs.enabled' => false,

Enable Nextcloud's Global Scale architecture.

Defaults to ``false``

gs.federation
^^^^^^^^^^^^^


::

    'gs.federation' => 'internal',

Configure federation for Global Scale setups. Set to ``global`` to allow
federation outside the environment.

Defaults to ``internal``

csrf.optout
^^^^^^^^^^^


::

    'csrf.optout' => [
            '/^WebDAVFS/', // OS X Finder
            '/^Microsoft-WebDAV-MiniRedir/', // Windows WebDAV drive
        ],

List of user agents exempt from SameSite cookie protection due to non-standard
HTTP behavior.



.. warning::

  Use only if you understand the implications.

Defaults to:

- ``/^WebDAVFS/`` (OS X Finder)
- ``/^Microsoft-WebDAV-MiniRedir/`` (Windows WebDAV drive)

core.login_flow_v2.allowed_user_agents
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'core.login_flow_v2.allowed_user_agents' => [],

Specify allowed user agents for Login Flow V2 using regular expressions.

User agents not matching this list are denied access to Login Flow V2.



.. warning::

  Use only if you understand the implications.

Example: Allow only the Nextcloud Android app::

   'core.login_flow_v2.allowed_user_agents' => ['/Nextcloud-android/i'],

Defaults to ``[]`` (empty array)

simpleSignUpLink.shown
^^^^^^^^^^^^^^^^^^^^^^


::

    'simpleSignUpLink.shown' => true,

Show or hide the "simple sign up" link on public pages.

See: https://nextcloud.com/signup/

Defaults to ``true``

login_form_autocomplete
^^^^^^^^^^^^^^^^^^^^^^^


::

    'login_form_autocomplete' => true,

Enable or disable autocompletion for the login form. Disabling this prevents
browsers from remembering login credentials, which may be required for
compliance with certain security policies.

Defaults to ``true``

login_form_timeout
^^^^^^^^^^^^^^^^^^


::

    'login_form_timeout' => 300,

Set a timeout (in seconds) for the login form. After this period, the form is
reset to prevent password leaks on public devices if the user forgets to clear
it.

A value of 0 disables the timeout.

Defaults to ``300`` seconds (5 minutes)

no_unsupported_browser_warning
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'no_unsupported_browser_warning' => false,

Suppress warnings for outdated or unsupported browsers. When enabled, users
can bypass the warning after reading it.

Set to ``true`` to disable the warning.

Defaults to ``false``

files_no_background_scan
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'files_no_background_scan' => false,

Disable background scanning of files. When enabled, a background job runs
every 10 minutes to sync the filesystem and database for up to 500 users with
unscanned files (size < 0 in filecache).

Defaults to ``false``

query_log_file
^^^^^^^^^^^^^^


::

    'query_log_file' => '',

Log all database queries to a file.



.. warning::

  This significantly reduces server performance and is intended only
  for debugging or profiling query interactions. Sensitive data may be logged in
  plain text.

query_log_file_requestid
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'query_log_file_requestid' => '',

Prefix all queries with the request ID when set to `yes`.

Requires ``query_log_file`` to be set.

query_log_file_parameters
^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'query_log_file_parameters' => '',

Include all query parameters in the query log when set to `yes`.

Requires ``query_log_file`` to be set.


.. warning::

  This may log sensitive data in plain text.

query_log_file_backtrace
^^^^^^^^^^^^^^^^^^^^^^^^


::

    'query_log_file_backtrace' => '',

Include a backtrace in the query log when set to `yes`.

Requires ``query_log_file`` to be set.

redis_log_file
^^^^^^^^^^^^^^


::

    'redis_log_file' => '',

Log all Redis requests to a file.



.. warning::

  This significantly reduces server performance and is intended only
  for debugging or profiling Redis interactions. Sensitive data may be logged in
  plain text.

diagnostics.logging
^^^^^^^^^^^^^^^^^^^


::

    'diagnostics.logging' => true,

Enable diagnostics event logging. Logs timings of common execution steps at
debug level. Use with ``log.condition`` to enable conditionally in production.

Defaults to ``true``

diagnostics.logging.threshold
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'diagnostics.logging.threshold' => 0,

Limit diagnostics event logging to events longer than the specified threshold
(in milliseconds). A value of 0 disables diagnostics event logging.

profile.enabled
^^^^^^^^^^^^^^^


::

    'profile.enabled' => true,

Toggle availability of user profiles.

User profile pages contain information that can be shared with other users,
such as full name, phone number, organization, role, and similar fields.

Profiles are enabled by default, and profile data may be used by other
features (for example, the system address book).

Profile visibility is layered: what is shared depends on a combination of
system-wide and account-level privacy controls, and each field's visibility
can be configured.

When set to false, profile functionality is disabled instance-wide.

Note: This affects user account profiles, not the developer performance profiler.

Defaults to `true`

account_manager.default_property_scope
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'account_manager.default_property_scope' => [],

Override default scopes for account data. Valid properties and scopes are
defined in ``OCP\Accounts\IAccountManager``. Values are merged with defaults
from ``OC\Accounts\AccountManager``.

Example: Set phone property to private scope:
``[\OCP\Accounts\IAccountManager::PROPERTY_PHONE => \OCP\Accounts\IAccountManager::SCOPE_PRIVATE]``

profile_enabled_properties
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'profile_enabled_properties' => [
            'additional_mail',
            'address',
            'biography',
            'birthdate',
            'bluesky',
            'fediverse',
            'headline',
            'organisation',
            'phone',
            'pronouns',
            'role',
            'twitter',
            'website',
        ],

Account profile properties users can fill in. Remove a property from the list to
stop collecting it, e.g. for data minimisation. Removed properties are
hidden in the personal settings and on the profile, cannot be set by users,
admins, the provisioning API, LDAP or ``occ``, and are not written to the
system address book or published to the lookup server.

Values stored before a property was removed are no longer exposed and are
removed when the account is next updated. Run
``occ user:profile:purge-disabled`` to remove them for all users at once.

Display name, email, avatar and the profile switch are always enabled.
Removing ``additional_mail`` also stops users from choosing an additional
address as the address notifications are sent to; the primary email is
used again.

projects.enabled
^^^^^^^^^^^^^^^^


::

    'projects.enabled' => false,

Enable the deprecated Projects feature, superseded by Related Resources since
Nextcloud 25.

Defaults to ``false``

bulkupload.enabled
^^^^^^^^^^^^^^^^^^


::

    'bulkupload.enabled' => true,

Enable the bulk upload feature.

Defaults to ``true``

reference_opengraph
^^^^^^^^^^^^^^^^^^^


::

    'reference_opengraph' => true,

Enable fetching Open Graph metadata from remote URLs.

Defaults to ``true``

enable_non-accessible_features
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'enable_non-accessible_features' => true,

Enable features that do not yet comply with accessibility standards.

Defaults to ``true``

binary_search_paths
^^^^^^^^^^^^^^^^^^^


::

    'binary_search_paths' => [
            '/usr/local/sbin',
            '/usr/local/bin',
            '/usr/sbin',
            '/usr/bin',
            '/sbin',
            '/bin',
            '/opt/bin',
        ],

Directories where Nextcloud searches for external binaries (e.g., LibreOffice,
sendmail, ffmpeg).

Defaults to:
- /usr/local/sbin
- /usr/local/bin
- /usr/sbin
- /usr/bin
- /sbin
- /bin
- /opt/bin

files.chunked_upload.max_size
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'files.chunked_upload.max_size' => 100 * 1024 * 1024,

Maximum chunk size for chunked uploads (in bytes). Larger chunks increase
throughput but yield diminishing returns above 100 MiB. Services like
Cloudflare may limit to 100 MiB.

Defaults to ``100 * 1024 * 1024`` (100 MiB)

files.chunked_upload.max_parallel_count
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'files.chunked_upload.max_parallel_count' => 5,

Maximum number of chunks uploaded in parallel during chunked uploads. Higher
counts increase throughput but consume more server resources, with diminishing
returns. Value must be a positive integer.

Defaults to ``5``

files.trash.delete
^^^^^^^^^^^^^^^^^^


::

    'files.trash.delete' => true,

Allow users to manually delete files from their trashbin. Automated deletions
(e.g., due to low quota) are unaffected.

Defaults to ``true``

enable_lazy_objects
^^^^^^^^^^^^^^^^^^^


::

    'enable_lazy_objects' => true,

Enable PHP 8.4 lazy objects for Dependency Injection to improve performance by
avoiding instantiation of unused objects.

Defaults to ``true``

default_certificates_bundle_path
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'default_certificates_bundle_path' => \OC::$SERVERROOT . '/resources/config/ca-bundle.crt',

Change the default certificates bundle used for trusting certificates.

Nextcloud ships its own up-to-date certificates bundle, but in certain cases admins may wish to specify a different bundle, for example the one shipped by their distro.

Defaults to `\\OC::$SERVERROOT . '/resources/config/ca-bundle.crt'`.

openmetrics_skipped_classes
^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'openmetrics_skipped_classes' => [
            'OC\OpenMetrics\Exporters\FilesByType',
            'OCA\Files_Sharing\OpenMetrics\SharesCount',
        ],

OpenMetrics skipped exporters
Allows to skip some exporters in the OpenMetrics endpoint ``/metrics``.

Default to ``[]`` (empty array)

openmetrics_allowed_clients
^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'openmetrics_allowed_clients' => [
            '192.168.0.0/16',
            'fe80::/10',
            '10.0.0.1',
        ],

OpenMetrics allowed client IP addresses
Restricts the IP addresses able to make requests on the ``/metrics`` endpoint.

Keep this list as restrictive as possible as metrics can consume a lot of resources.

Default to ``[127.0.0.0/16', '::1/128]`` (allow loopback interface only)

preview_expiration_days
^^^^^^^^^^^^^^^^^^^^^^^


::

    'preview_expiration_days' => 0,

Delete previews older than a certain number of days to reduce storage usage.

Less than one day is not allowed, so set it to 0 to disable the deletion.

Defaults to ``0``.

background_jobs_expiration_days
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'background_jobs_expiration_days' => 60,

Delete job runs older than a certain number of days.

Less than one day is not allowed.

Defaults to ``60``.

lexicon.default.userconfig
^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'lexicon.default.userconfig' => [
            'viewer' => [
                'slideshow_delay' => 10,
            ],
        ],

Set default values for user config keys that an app declares in its
config lexicon. Only keys declared in the app's lexicon are affected.

The default is used when reading a single key and the user has not
stored a value for it.

Use native PHP types matching the lexicon entry (``true``, ``10``),
not quoted strings. Values are cast without validation, so ``'false'``
for a boolean entry is read as ``true``.

Format: ``'<appId>' => ['<configKey>' => <value>]``

Defaults to ``[]``

lexicon.default.userconfig.enforced
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


::

    'lexicon.default.userconfig.enforced' => [
            'viewer' => [
                'slideshow_delay' => true,
            ],
        ],

Enforce the defaults of user config keys that an app declares in its
config lexicon. Only keys declared in the app's lexicon are affected.

When reading a single key, the value from ``lexicon.default.userconfig``
(or the lexicon's own default) is returned and any value stored for the
user is ignored, but not deleted. Attempts to change the value through
the user config API are ignored.

Format: ``'<appId>' => ['<configKey>' => true]``

Defaults to ``[]``

.. ALL_OTHER_SECTIONS_END
.. Generated content above. Don't change this.

