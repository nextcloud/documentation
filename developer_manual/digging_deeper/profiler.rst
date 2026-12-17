Profiler
========

Nextcloud Server includes profiling support starting with Nextcloud 24. The separate
``profiler`` app provides an interface for accessing this profiling information and
investigating performance issues.

Get the app
-----------

Clone the `profiler app <https://github.com/nextcloud/profiler>`_ into the Nextcloud
``apps`` directory. For Nextcloud major version X, use the matching ``stableX``
branch; for a development server, use the ``master`` branch instead. Replace ``stableX``
below with the appropriate branch name.

Run these commands from the Nextcloud installation directory:

.. code-block:: bash

   git clone --branch stableX https://github.com/nextcloud/profiler.git apps/profiler
   (cd apps/profiler && npm ci && npm run build)

Enable profiling
----------------

.. warning::

   Do not use the profiler on a production server. Collecting profiling data can
   significantly increase CPU and memory usage and itself impact performance.

Before enabling profiling, note the existing ``debug`` system configuration value
so that you can restore it later. The following commands run from the Nextcloud
installation directory; replace ``www-data`` with your HTTP server user:

.. code-block:: bash

   sudo -E -u www-data php occ app:enable profiler
   sudo -E -u www-data php occ profiler:enable

The second command enables both profiling and debug mode.

Stop profiling
--------------

Saved profiles can contain sensitive data, including request parameters and database
queries. They are stored under ``__profiler`` in the Nextcloud data directory.
Protect access to this directory and to exported profiles.

On Nextcloud 25 and later, to delete **all** saved profiles, first stop new
requests and wait for in-flight requests to finish. Then run the following
while profiling is still enabled:

.. code-block:: bash

   sudo -E -u www-data php occ profiler:clear

Keep requests stopped until profiling is disabled:

.. code-block:: bash

   sudo -E -u www-data php occ profiler:disable

If desired, also disable the app:

.. code-block:: bash

   sudo -E -u www-data php occ app:disable profiler

Stopping profiling does not delete saved profiles or restore the previous debug
setting. Restore that setting separately. For example, if debug mode was previously
disabled, run:

.. code-block:: bash

   sudo -E -u www-data php occ config:system:set debug --value false --type bool

Using the app
-------------

When profiling is enabled, the app injects a toolbar for logged-in administrators.
It shows information about the current HTTP request, including timings, database queries,
LDAP operations, and cache hits. It also tracks frontend ``fetch`` and XHR requests.

.. image:: ../images/profiler-toolbar.png
   :alt: Nextcloud profiler toolbar showing request timing, database queries, LDAP requests, and cache statistics

You can hover on top of the toolbar information to show more detailed information and also
click on the toolbar to show all the information collected.

The profiler has five categories:

1. The general request and response view
2. The database queries view
3. The event view
4. The LDAP queries view
5. The cache view

The General Request and Response View
.....................................

.. image:: ../images/profiler-request.png
   :alt: Profiler general request and response view showing controller, response headers, and request parameters

This view gives you general information about the request, such as the controller
and method used, response headers, and request parameters.

The Database Queries View
.........................

This view lists recorded database queries and their timings. For eligible queries,
you can inspect the query plan to see whether an index was used. Where available,
a backtrace helps explain why the query was executed.

.. image:: ../images/profiler-database.png
   :alt: Profiler database queries view listing executed queries with execution time and explain options

It's important to keep the number of queries executed to a minimum since the database
is often a limiting factor in a Nextcloud installation. In particular try to avoid the
`N+1 problem <https://stackoverflow.com/questions/97197/what-is-the-n1-selects-problem-in-orm-object-relational-mapping>`_
as this can be slow on large Nextcloud instances. Make sure that your queries use
database indexes when possible.

The LDAP View
.............

This view lists recorded LDAP operations, their duration, arguments, and available
backtraces.

The Event View
..............

This view shows instrumented events and their durations. It can help identify slow
parts of a request, but it does not profile every function.

.. image:: ../images/profiler-event.png
   :alt: Profiler event view displaying logged events and time spent in each part of the program

The Cache View
..............

This view lists recorded cache operations and their durations, including cache hits
and misses. The recorded operations depend on the configured cache and the
instrumentation available.

.. image:: ../images/profiler-cache.png
   :alt: Profiler cache view showing cache hits, misses, and time spent on Redis operations

Saved profiles and command-line tools
-------------------------------------

The profiler interface includes an **All profiles** view and an option to import
profiles. Depending on the app version, ``occ profiler:list`` lists captured
profiles, ``occ profiler:export`` exports them as JSON, and
``occ profiler:compare`` compares two exports. Run each command with ``--help``
for its options.

Contributing
------------

Examples of data collectors include those in the
`profiler data collector directory <https://github.com/nextcloud/profiler/tree/master/lib/DataCollector>`_
and Nextcloud Server's
`database <https://github.com/nextcloud/server/blob/master/lib/private/DB/DbDataCollector.php>`_,
`routing <https://github.com/nextcloud/server/blob/master/lib/private/Profiler/RoutingDataCollector.php>`_,
and `LDAP <https://github.com/nextcloud/server/blob/master/apps/user_ldap/lib/DataCollector/LdapDataCollector.php>`_
collectors. Contributions to the
`profiler project <https://github.com/nextcloud/profiler>`_ are welcome.

For example, define a collector in ``lib/DataCollector/MyAppDataCollector.php``
in an app named ``myapp``:

.. code-block:: php

   <?php

   declare(strict_types=1);

   namespace OCA\MyApp\DataCollector;

   use OC\AppFramework\Http\Request;
   use OCP\AppFramework\Http\Response;
   use OCP\DataCollector\AbstractDataCollector;

   class MyAppDataCollector extends AbstractDataCollector {
       public function getName(): string {
           return 'myapp.example';
       }

       public function collect(Request $request, Response $response, ?\Throwable $exception = null): void {
           $this->data = ['mydata' => 42];
       }
   }

Register the collector in your app's bootstrap class. For example:

.. code-block:: php

   <?php

   declare(strict_types=1);

   namespace OCA\MyApp\AppInfo;

   use OCA\MyApp\DataCollector\MyAppDataCollector;
   use OCP\AppFramework\App;
   use OCP\AppFramework\Bootstrap\IBootContext;
   use OCP\AppFramework\Bootstrap\IBootstrap;
   use OCP\AppFramework\Bootstrap\IRegistrationContext;
   use OCP\Profiler\IProfiler;

   class Application extends App implements IBootstrap {
       public function __construct() {
           parent::__construct('myapp');
       }

       public function register(IRegistrationContext $context): void {
       }

       public function boot(IBootContext $context): void {
           $profiler = $context->getServerContainer()->get(IProfiler::class);
           $profiler->add(new MyAppDataCollector());
       }
   }

In the current profiler implementations note the following:

- Categories are hard-coded in the profiler app, so registering a new custom collector
  alone does not add a profiler UI category.

- In the current Nextcloud Server implementation, profile storage restricts which
  collector classes can be restored using a hard-coded allowlist. New collectors
  must be added to that allowlist for persistent profile storage.
