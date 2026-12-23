========================
Nextcloud filesystem API
========================


.. sectionauthor:: Bernhard Posselt <dev@bernhard-posselt.com>

High level guide to using the Nextcloud filesystem API.

Because users can choose their storage backend, the filesystem should be accessed by using the appropriate filesystem classes. For a simplified filesystem for app specific data see :doc:`IAppData <appdata>`

Node API
^^^^^^^^

The "Node API" is the primary api for apps to access the Nextcloud filesystem, each item in the filesystem is
represented as either a File or Folder node with each node providing access to the relevant filesystem information
and actions for the node.


Getting access
--------------

Access to the filesystem is provided by the ``IRootFolder`` which can be injected into your class.
From the root folder you can either access a user's home folder or access a file or folder by its absolute path.

.. code-block:: php

    use OCP\Files\IRootFolder;
    use OCP\Files\IUserFolder;
    use OCP\IUserSession;

    class FileSystemAccessExample {
        private IUserSession $userSession;
        private IRootFolder $rootFolder;

        public function __construct(IUserSession $userSession, IRootFolder $rootFolder) {
            $this->userSession = $userSession;
            $this->rootFolder = $rootFolder;
        }

        /**
        * Get the home folder of the current user, or null if no user is logged in.
        */
        public function getCurrentUserFolder(): ?IUserFolder {
            $user = $this->userSession->getUser();

            if ($user === null) {
                return null;
            }

            // the "user folder" corresponds to the root of the user visible files
            return $this->rootFolder->getUserFolder($user->getUID());
        }
    }

For more details on the specific methods provided by file and folder nodes see the method documentation from the ``OCP\Files\File`` and ``OCP\Files\Folder`` interfaces.


The user folder
---------------

``IRootFolder::getUserFolder()`` returns an ``OCP\Files\IUserFolder``, the node that represents the root of the files
of one specific user. It relates to a single user in the same way the ``IRootFolder`` relates to the whole instance.

``IUserFolder`` extends ``OCP\Files\Folder``, so every node operation works as before. In addition it groups the
methods that only make sense for a user's home folder, so they no longer have to be looked up somewhere else.

.. versionadded:: 36
   ``OCP\Files\IUserFolder`` was added. ``OCP\Files\IRootFolder::getUserFolder()`` now returns this interface instead
   of a plain ``OCP\Files\Folder``. Because the new interface extends ``OCP\Files\Folder``, existing code keeps
   working, only type hints of your own methods might need to be widened or narrowed.

Reading the quota of a user is done using the ``getUserQuota()`` method:

.. code-block:: php

    use OCP\Files\IRootFolder;

    class QuotaExample {

        public function __construct(
            private IRootFolder $rootFolder,
        ) {
        }

        public function getUsedSpace(string $userId): int|float {
            $userFolder = $this->rootFolder->getUserFolder($userId);

            return $userFolder->getUserQuota()['used'];
        }
    }

The returned array contains the following entries, all of them in bytes:

.. list-table:: Values returned by ``getUserQuota()``
   :header-rows: 1
   :widths: 15 85

   * - Key
     - Description
   * - ``used``
     - Space currently occupied by the files of the user.
   * - ``free``
     - Space still available to the user.
   * - ``total``
     - Sum of ``used`` and ``free``.
   * - ``quota``
     - Quota configured for the user, or ``OCP\Files\FileInfo::SPACE_UNLIMITED`` if the user has no quota.

The ``free`` and ``total`` values can also be one of the negative ``OCP\Files\FileInfo`` constants
(``SPACE_NOT_COMPUTED``, ``SPACE_UNKNOWN`` or ``SPACE_UNLIMITED``) if the storage backend can not report the available
space. Whether external storages are taken into account depends on the ``quota_include_external_storage`` system
configuration of the instance.

.. note::
   The values are cached for a couple of minutes, as calculating them can be expensive.
   Pass ``false`` as the first parameter to force a recalculation.


Writing to a file
-----------------

All methods return a Folder object on which files and folders can be accessed, or filesystem operations can be performed relatively to their root. For instance for writing to :file:`nextcloud/data/myfile.txt` you should get the root folder and use:

.. code-block:: php

    use OCP\Files\IRootFolder;

    class FileWritingExample {

        private IRootStorage $storage;

        public function __construct(IRootFolder $storage){
            $this->storage = $storage;
        }

        public function writeContentToFile($content) {

            $userFolder = $this->storage->getUserFolder('myUser');

            // check if file exists and write to it if possible
            try {
                try {
                    $file = $userFolder->get('myfile.txt');

                    // the id can be accessed by $file->getId();
                    $file->putContent($content);
                } catch(\OCP\Files\NotFoundException $e) {
                    $userFolder->newFile('myfile.txt', $content);
                }

            } catch(\OCP\Files\NotPermittedException $e) {
                // you have to create this exception by yourself ;)
                throw new StorageException('Cant write to file');
            }
        }
    }


Reading from a file
-------------------

Files and folders can also be accessed by id, by calling the **getById** method on the folder.

.. code-block:: php

    use OCP\Files\IRootFolder;

    class FileReadingExample {

        private IRootFolder $storage;

        public function __construct(IRootFolder $storage){
            $this->storage = $storage;
        }

        public function getFileContent($id) {

            $userFolder = $this->storage->getUserFolder('myUser');

            // check if file exists and read from it if possible
            try {
                $file = $userFolder->getById($id);
                if ($file instanceof \OCP\Files\File) {
                    return $file->getContent();
                } else {
                    throw new StorageException('Can not read from folder');
                }
            } catch(\OCP\Files\NotFoundException $e) {
                throw new StorageException('File does not exist');
            }
        }
    }


Direct storage access
---------------------

While it should be generally avoided in favor of the higher level apis,
sometimes an app needs to talk directly to the storage implementation of it's metadata cache.

You can get access to the underlying storage of a file or folder by calling ``getStorage`` on the node or first getting
the mountpoint by calling ``getMountPoint`` and getting the storage from there.

Once you have the storage instance you can use the storage api from ``OCP\Files\Storage\IStorage``, note however that
all paths used in the storage api are internal to the storage, the ``IMountPoint`` returned from ``getMountPoint`` provides
methods for translating between absolute filesystem paths and internal storage paths.

If you need to query the cached metadata directory you can get the ``OCP\Files\Cache\ICache`` from the storage by calling ``getCache``.

Implementing a storage
----------------------

The recommended way for implementing a storage backend is by sub-classing ``OC\Files\Storage\Common`` which provides
fallback implementations for various methods, reducing the amount of work required to implement the full storage api.
Note however that various of these fallback implementations are likely to be significantly less efficient than an
implementation of the method optimized for the abilities of the storage backend.

Adding mounts to the filesystem
-------------------------------

The recommended way of adding your own mounts to the filesystem from an app is implementing ``OCP\Files\Config\IMountProvider``
and registering the provider using ``OCP\Files\Config\IMountProviderCollection::registerProvider``.

Once registered, your provider will be called every time the filesystem is being setup for a user and your mount provider
can return a list of mounts to add for that user.

.. _zip_download_restrictions:

Restricting folder downloads
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When a user downloads a folder or several files at once, Nextcloud puts them into one archive. Before it creates the
archive, Nextcloud dispatches ``OCP\Files\Events\BeforeZipCreatedEvent``. Listen to this event if your app must stop
some files from being downloaded, for example files with a certain label.

You have two options:

* Deny the whole download.
* Leave out single files and folders, and tell the user why. This is possible in Nextcloud 33.0.13, 34.0.8, 35.0.5,
  and 36 and later.

The event gives you this information:

* ``getFolder()`` returns the folder that the download starts from.
* ``getFiles()`` returns the names of the selected items in this folder. The list is empty when the user downloads the
  whole folder.
* ``allowsPartialArchive()`` returns ``true`` when you may leave out single files. This is the case when the
  administrator enabled ``archive_report_missing_files`` in ``config.php``. It is enabled by default in Nextcloud 36
  and later, and disabled by default in earlier versions.

Denying the whole download
--------------------------

Call ``setSuccessful(false)`` and ``setErrorMessage()``. Nextcloud then answers with ``403 Forbidden`` and your
message.

Always set a message. Without a message, Nextcloud does not create the archive and falls back to the default WebDAV
response. A message alone also denies the download, even if you do not call ``setSuccessful(false)``.

Leaving out single files and folders
------------------------------------

.. note::
   Available in Nextcloud 33.0.13, 34.0.8, 35.0.5, and 36 and later.

Only do this when ``allowsPartialArchive()`` returns ``true``. Call ``addNodeFilter()`` with a callback. The callback
receives an ``OCP\Files\Node`` and returns ``null`` to keep the node, or a reason to leave it out.

How Nextcloud uses your filter:

* Nextcloud calls the filter for each selected item and for everything inside it. It does not call the filter for the
  folder that the download starts from. Check this folder in your listener and deny the whole download if needed.
* When the filter leaves out a folder, Nextcloud also leaves out everything inside it. It does not call the filter for
  this content.
* When there are several filters, the first reason wins. ``getExclusionReason()`` returns this reason, or ``null``.
* Nextcloud writes the reasons to a ``missing_files.json`` file in the archive, so users can read them. Translate the
  reason, and do not reveal information that the user is not allowed to see.

When ``allowsPartialArchive()`` returns ``false``, do not add filters. Nextcloud would leave out the files without
telling the user. Instead, deny the whole download if one of the selected items or anything inside them is restricted.

This listener denies the download of a restricted folder and leaves out restricted files:

.. code-block:: php

    use OCP\EventDispatcher\Event;
    use OCP\EventDispatcher\IEventListener;
    use OCP\Files\Events\BeforeZipCreatedEvent;
    use OCP\Files\Node;
    use OCP\IL10N;

    class DownloadRestrictionExample implements IEventListener {

        public function __construct(
            private IL10N $l10n,
        ) {
        }

        public function handle(Event $event): void {
            if (!$event instanceof BeforeZipCreatedEvent || $event->getFolder() === null) {
                return;
            }

            if ($this->isRestricted($event->getFolder())) {
                $event->setSuccessful(false);
                $event->setErrorMessage($this->l10n->t('Downloading this folder is not allowed.'));
            } elseif ($event->allowsPartialArchive()) {
                $event->addNodeFilter(fn (Node $node): ?string => $this->isRestricted($node)
                    ? $this->l10n->t('Downloading this file is not allowed.')
                    : null);
            } else {
                // check the selected items and their content, and deny the whole download if needed
            }
        }

        private function isRestricted(Node $node): bool {
            // app-specific check
        }
    }

Register the listener in the ``register()`` method of your app:

.. code-block:: php

    $context->registerEventListener(BeforeZipCreatedEvent::class, DownloadRestrictionExample::class);
