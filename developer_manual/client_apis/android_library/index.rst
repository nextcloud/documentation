.. _androidindex:

=======
Android
=======
Nextcloud provides an official Nextcloud Android client, which gives its users
access to their files on their Nextcloud. It also includes functionality like
automatically uploading pictures and videos to Nextcloud.

For third party application developers, Nextcloud offers the Nextcloud Android
library under the MIT license or the Nextcloud Android SingleSignOn library under
the GNU GPLv3 license.

The tool needed is any IDE for Android; the preferred IDE at the moment is Android Studio.

Android Nextcloud client development
------------------------------------

If you are interested in working on the Nextcloud Android client, you can find
the source code `in GitHub <https://github.com/nextcloud/android/>`_. The
setup and process of contribution is
`documented here <https://github.com/nextcloud/android/blob/master/SETUP.md>`_.

You might want to start with doing one or two `good first issues <https://github.com/nextcloud/android/labels/good%20first%20issue>`_
to get into the code and note our :doc:`../../prologue/index`.

For authentication, you can use our usual login flow, and in addition (or instead
if you are OK for users to depend on our Files app) use the great
`Android SingleSignOn library <https://github.com/nextcloud/Android-SingleSignOn/#how-to-use-this-library>`_

Nextcloud Android library
-------------------------

The `Nextcloud Android library <https://github.com/nextcloud/android-library/>`_
is the easiest way to communicate with Nextcloud servers. Add this library in
your project and integrate your application with Nextcloud seamlessly.

It supports:

- Files and WebDAV: listing, upload and download, locking, trashbin, tags, comments, activities
- Sharing: shares and group folders
- Users, status, profile, notifications
- Nextcloud specifics like E2EE, unified search, external storage etc...

It includes a simple client example to show how to perform basic files operations.
Distributed under MIT license for easier integration in any project.

.. toctree::
   :maxdepth: 2
   :hidden:

   library_installation
   examples

Nextcloud Android SingleSignOn library
--------------------------------------

The `Android SingleSignOn library <https://github.com/nextcloud/Android-SingleSignOn/#how-to-use-this-library>`_
is the easiest way to authenticate your app with Nextcloud servers, 
delegating all the complexity to the Nextcloud Files app, that needs
to be installed in the device.

It allows you to use accounts as well as the network stack provided 
by the Nextcloud Files app, that takes care of the whole login process, 
including asking the user for credentials, self-signed SSL certificates, 
two factor authentication, save credential storage etc.

This is indicated when your app needs to make authenticated requests 
to any Nextcloud app's API without necessarily support all the 
files-related functionalities the Nextcloud Android Library provides.

It includes a simple client example to show how to perform authentication.
