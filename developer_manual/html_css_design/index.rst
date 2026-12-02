===================
HTML/CSS guidelines
===================

.. warning::

   **Deprecated since Nextcloud 36.** The navigation, content, list and popover menu pages below
   document the legacy, pre-Vue app markup styled by ``core/css/apps.scss``. From Nextcloud 40 these
   styles are no longer loaded automatically: apps that still use this markup must load them with
   ``\OCP\Util::addStyle('core', 'legacy-apps');``, see `server#67426 <https://github.com/nextcloud/server/issues/67426>`__. Build new apps with the components from
   `@nextcloud/vue <https://nextcloud-vue-components.netlify.app>`__ instead.

.. toctree::
   :maxdepth: 2

   navigation
   content
   list
   popovermenu
   html
   css
   icons
