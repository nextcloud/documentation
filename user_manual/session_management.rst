=======================
Manage apps and devices
=======================

The **Apps and devices** section under **Personal settings** > **Security** lists your app passwords and the browsers
you are logged in with (**Sessions**).

.. figure:: images/settings-apps-and-devices.png
   :alt: The Apps and devices section with app passwords and sessions.

   *Figure 1: App passwords and sessions*

To disconnect a browser, app or device, open its menu and click **Revoke**. It loses access the next time it connects.
To sign out everywhere except in the current browser, click **Revoke all other sessions and app passwords**.

.. _managing_devices:

App passwords
-------------

An app password lets an app or device log in to your account without your login password. Create one per app or
device, so you can revoke each one on its own.

.. note::
   If you use :doc:`user_2fa` for your account, app passwords are the only way to connect apps and devices. The server
   denies connections from clients using your login password.

Creating an app password
^^^^^^^^^^^^^^^^^^^^^^^^

1. Click **New app password**.
2. Enter a name in the **App name** field, for example the name of the device.
3. Pick when the app password expires in **Expiration**: **Never**, **30 days**, **90 days** or **1 year**. If your
   administrator set a maximum lifetime, the longest option is that maximum.
4. Pick what the app password can reach under **Access**. See `Limiting access`_.
5. Click **Create** and confirm your password if Nextcloud asks for it.

.. figure:: images/settings-app-password-create.png
   :alt: The dialog to create an app password, with name, expiration and access.

   *Figure 2: Creating an app password*

Nextcloud shows your login name and the new password only once. Enter them in your app right away, or click **Show QR
code for mobile apps** and scan the code with the Nextcloud mobile app.

.. figure:: images/settings-app-password-created.png
   :alt: The new app password with login name, password and the QR code button.

   *Figure 3: The new app password*

Limiting access
^^^^^^^^^^^^^^^

An app password with **All access** can do everything you can do, including changing your settings and using any admin
rights you have. If an app only needs part of your account, pick a smaller preset:

- **Files only**: read, edit and share files.
- **Read-only files**: view and download files, without changing or sharing them.
- **Calendar and contacts**: read and edit calendars and contacts.
- **Custom**: pick what this app password can reach.

With **Custom** you pick permissions for files, calendars and contacts, services like **Search across all apps**, and
single apps. Some apps list parts under their name, so you can tick only some of them.

To change the access later, open the menu of the app password and click **Edit access**.

A limited app password cannot open the web interface and has no admin rights. But search, people lookup, notifications
and the Dashboard and Activity apps, if you grant them, show content from your other apps. People lookup includes the
contacts in your address books. Push notifications reach every device registered for them, with their full text.

.. tip::
   The desktop client keeps syncing with **Files only**, but it no longer shows notifications, avatars and user
   status.

Expiry
^^^^^^

The list shows when each app password expires, and you get a notification a week and a day before. After that, the apps
and devices using it have to log in again. The app password shows **Expired** and is removed a few days later. Until
then you can still regenerate it.

Regenerating an app password
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If an app password expired or leaked, open its menu, click **Regenerate password** and pick a new expiry. The old
password stops working right away and Nextcloud shows the new one once.

You can regenerate app passwords you created in your settings, and all app passwords from before Nextcloud 36. If one of
those older ones belongs to the desktop or mobile app, regenerating it logs that app out.

App passwords and password changes
----------------------------------

When a password changes in an external user backend, all app passwords are marked as invalid. Once you log in with the
main password, all app passwords are updated and work again.
