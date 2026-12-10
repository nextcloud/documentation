.. _snowflake_ids:

=============
Snowflake IDs
=============

.. versionadded:: 33

Nextcloud integrates a customized version of Snowflake IDs (https://en.wikipedia.org/wiki/Snowflake_ID).

It allows to generates unique IDs in advance and also contains information about creation:
 - creation time at millisecond precision
 - identifier of server which created the ID. It's usually a hash of server hostname or random if not hostname found.
 - whether the ID was created from CLI or not

Store a Snowflake ID in database
--------------------------------

Snowflake IDs are designed to be used as primary key in database.
They should be stored as ``UNSIGNED BIGINT`` (64 bits integer, always positive)

In Nextcloud migrations it looks like:

.. code-block:: php

    public function changeSchema(IOutput $output, Closure $schemaClosure, array $options): ?ISchemaWrapper {
        /** @var ISchemaWrapper $schema */
        $schema = $schemaClosure();

        if (!$schema->hasTable('my_table')) {
            $table = $schema->createTable('my_table');
            $table->addColumn(
                'id',
                Types::BIGINT,
                ['notnull' => true, 'unsigned' => true]
            );
            $table->setPrimaryKey(['id']);

            // TODO Add other fields
        }

        return $schema;
    }


Generate a Snowflake ID
-----------------------

To generate a new ID, call ``nextId`` function on the generator:

.. code-block:: php

    <?php
    declare(strict_types=1);

    namespace OCA\MyApp;

    use OCP\Snowflake\ISnowflakeGenerator;

    class MyObjectFactory {
        public function __construct(
                private readonly ISnowflakeGenerator $generator,
        ) {
          // TODO Add your implementation
        }

        public function create(): MyObject {
            /** @var string $id */
            $id = $this->generator->nextId();

            // TODO Create other properties and insert into database
        }
    }


Decode a Snowflake ID
---------------------

Use the ``occ snowflake:decode`` command to inspect a Snowflake ID from the
command line::

 sudo -E -u www-data php occ snowflake:decode 153045757043613708
 +--------------------+-------------------------+
 | Snowflake ID       | 153045757043613708      |
 | Seconds            | 35633742                |
 | Milliseconds       | 123                     |
 | Created from CLI   | no                      |
 | Server ID          | 441                     |
 | Sequence ID        | 12                      |
 | Creation timestamp | 1794910542.123          |
 | Creation date      | 2026-11-17 10:15:42.123 |
 +--------------------+-------------------------+

**Seconds** are counted from 2025-10-01 00:00:00 UTC (``ISnowflakeGenerator::TS_OFFSET``), while
**Creation timestamp** is a regular Unix timestamp.

It’s also possible to decode IDs in your code, for example to get the creation time of your object:


.. code-block:: php

    <?php
    declare(strict_types=1);

    namespace OCA\MyApp;

    use DateTimeImmutable;
    use OCP\Snowflake\ISnowflakeDecoder;

    class MyObject {
        private string $id;

        public function __construct(
                private readonly ISnowflakeDecoder $decoder,
        ) {
          // TODO Add your implementation
        }

        public function createdAt(): DateTimeImmutable {
            return $this->decoder->decode($this->id)->getCreatedAt();
        }
    }
