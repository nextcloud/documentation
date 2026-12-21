=================================
Coding style & general guidelines
=================================

User interface
--------------

* Software should get out of the way. Do things automatically instead of offering configuration options.
* Software should be easy to use. Show only the most important elements. Secondary elements only on hover or via Advanced function.
* User data is sacred. Provide undo instead of asking for confirmation - `which might be dismissed <http://www.alistapart.com/articles/neveruseawarning/>`_
* The state of the application should be clear. If something loads, provide feedback.
* Do not adapt broken concepts (for example design of desktop apps) just for the sake of consistency. We aim to provide a better interface, so let's find out how to do that!
* Regularly reset your installation to see how the first-run experience is like. And improve it.
* Ideally do `usability testing <http://jancborchardt.net/usability-in-free-software>`_ to know how people use the software.
* For further UX principles, read `Alex Faaborg from Mozilla <http://uxmag.com/articles/quantifying-usability>`_.

Coding standards
----------------

* Maximum line-length of 80 characters
* Use tabs to indent
* A tab is 4 spaces wide
* Opening braces of blocks are on the same line as the definition
* Quotes: ' for everything, " for HTML attributes (<p class="my_class">)
* End of Lines : Unix style (LF / '\n') only
* No global variables or functions
* Code should be tested, ideally with unit and integration tests.

The most part of Nextcloud is written in PHP, Typescript / JavaScript, so we have some more fine grained coding standards for those languages:

.. toctree::
    :maxdepth: 1

    php
    javascript
    html_css

License headers
---------------

Nextcloud is licensed under the `GNU Affero General Public License v3.0 <https://www.gnu.org/licenses/agpl>`_.
From 16 June 2016, we switched to "GNU Affero General Public License v3.0 or later" for better long-term maintainability.

If you create a new file please use this header:

.. code-block:: php

  /**
   * SPDX-FileCopyrightText: [year] [your name] [<your email address>]
   * SPDX-License-Identifier: AGPL-3.0-or-later
   */

The year should then be the creation time and the email address is optional.

If you edit an existing file please, please keep the existing license header as it is and just add your copyright notice, if you consider your changes substantial enough to claim copyright.

In order to do so there are two options:

* If a generic header is already present, please just add yourself to the AUTHORS.md file
* If no generic header is present, you can add yourself with a copyright line as described above. As a rule of thumb, this is the case if you contributed more than seven lines of code.

An example of a generic license header where adding yourself to the AUTHORS.md
file is preferred please see the example below

.. code-block:: php

  /**
   * SPDX-FileCopyrightText: 2024 Nextcloud GmbH and Nextcloud contributors
   * SPDX-License-Identifier: AGPL-3.0-or-later
   */

The Nextcloud GmbH part only applies to employees of the company not to contributors.

For more, general information on SPDX headers and their usage for reuse-compliance, please see

* `REUSE <https://reuse.software/>`_
* `SPDX <https://spdx.dev/>`_

Related guidance
----------------

.. _general:

See :doc:`../development_process` for planning and submitting a change.

.. _labels:

See :ref:`issue and pull request labels <issue-and-pr-labels>` for tracking the status of a change.
