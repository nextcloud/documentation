=======================
Manage apps and devices
=======================

The **Apps and devices** section under **Personal settings** > **Security** lists the browsers, apps and devices that
can access your account. App passwords are listed under **App passwords**, browsers you are logged in with under
**Sessions**.

.. figure:: images/settings-apps-and-devices.png
   :alt: The Apps and devices section with app passwords and sessions.

   *Figure 1: App passwords and sessions*

To disconnect a browser, app or device, open its menu and click **Revoke**. It loses access the next time it connects.
To sign out everywhere except in the current browser, click **Revoke all other sessions and app passwords**.

.. _managing_devices:

App passwords
-------------

An app password lets an app or device log in to your account without your login password. Create one for every app or
device you connect, so you can limit, regenerate or revoke each one on its own.

.. note::
   If you use :doc:`user_2fa` for your account, app passwords are the only way to connect apps and devices. The server
   denies connections from clients using your login password.

Creating an app password
^^^^^^^^^^^^^^^^^^^^^^^^

1. Click **New app password**.
2. Enter a name in the **App name** field, for example the name of the device.
3. Pick when the app password expires in **Expiration**: **Never**, **30 days**, **90 days** or **1 year**. The line
   below shows the date. If your administrator set a maximum lifetime, the longest option is that maximum.
4. Pick what the app password can reach under **Access**. See `Limiting access`_.
5. Click **Create** and confirm your password if Nextcloud asks for it.

.. figure:: images/settings-app-password-create.png
   :alt: The dialog to create an app password, with name, expiration and access.

   *Figure 2: Creating an app password*

Nextcloud shows your login name and the new password once. Enter them in your app right away, or click **Show QR code
for mobile apps** and scan the code with the Nextcloud mobile app. Nextcloud does not store the plain password, so you
cannot look it up later.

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

With **Custom** you pick permissions for files, calendars and contacts, the services **Search across all apps**,
**People lookup across all apps** and **Notifications across all apps**, and single apps. Some apps list parts under
their name. Tick only some of them and the app password reaches only those parts.

To change the access later, open the menu of the app password and click **Edit access**. The list shows the access of
each app password, for example **All access** or **Files (read only)**. An app with only some parts ticked shows its
name followed by **(limited)**.

A limited app password cannot open the web interface and has no admin rights. It does not hide everything else in your
account, though. If you grant search, people lookup or notifications, they return results from all your apps, and
people lookup includes the contacts in your address books. Push notifications reach every device registered for them,
with their full text.

.. tip::
   The desktop client keeps syncing with **Files only**, but it no longer shows notifications, avatars and user
   status.

Expiry
^^^^^^

The list shows when each app password expires. In the last 7 days the date is highlighted. You get a notification a
week and a day before. After that date the app password shows **Expired** and the apps and devices using it have to log
in again. A few days later it is removed. Until then, the list shows when that happens and you can still regenerate it.

Regenerating an app password
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To give an app password a new password, for example after it expired, open its menu and click **Regenerate password**.
You can pick a new expiry. The old password stops working right away. Nextcloud shows the new one once, so
enter it in the app that uses it.

This option is there for app passwords created in your settings. Clients that log in through your browser, like the
desktop and mobile apps, don't have it. App passwords from before Nextcloud 36 all show it. If you regenerate one that
a desktop or mobile client created, that client is logged out and you have to log in there again.

App passwords and password changes
----------------------------------

When a password changes in an external user backend, all app passwords are marked as invalid. Once you log in with the
main password, all app passwords are updated and work again.
