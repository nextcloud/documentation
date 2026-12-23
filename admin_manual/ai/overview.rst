========
Overview
========


We strive to bring Artificial Intelligence features to Nextcloud. This section highlights these features, how they work and where to find them.
All of these features are completely optional. If you want to have them on your server, you need to install them via separate Nextcloud Apps.

Overview of AI features
-----------------------

Nextcloud uses modularity to separate raw AI functionality from the Graphical User interfaces and apps that make use of said functionality. Each instance can thus make use of various backends that provide the functionality for the same frontends and the same functionality can be implemented by multiple apps using on-premises processing or third-party AI service providers.

.. figure:: images/ai_overview.png
  :scale: 60%

.. _ai-overview-feature-matrix:

Task processing features
^^^^^^^^^^^^^^^^^^^^^^^^

These features are provided through a common task processing API. Each feature can be provided by any of the backend
apps listed below, and frontend apps use whichever backend is installed. See :ref:`ai-overview-features-used-by-other-apps`
for the frontend apps using each feature.

.. csv-table::
   :class: configuration-table
   :widths: 26 34 20 20
   :header: "Backend app","Features","Rating","Keeps data on premises"

   ":ref:`llm2 <ai-app-llm2>`","Text processing, OCR (with vision-capable models)","Yellow (Green with OLMo)","Yes"
   ":ref:`translate2 <ai-app-translate2>`","Machine translation","Green","Yes"
   ":ref:`stt_whisper2 <ai-app-stt_whisper2>`","Speech-to-text","Yellow","Yes"
   ":ref:`text2speech_kokoro <ai-app-text2speech_kokoro>`","Text-to-speech","Yellow","Yes"
   ":ref:`text2image_stablediffusion2 <ai-app-text2image_stablediffusion2>`","Image generation","Yellow","Yes"
   ":ref:`text2image_flux <ai-app-text2image_flux>`","Image generation","Yellow","Yes"
   ":ref:`ocr_paddle <ai-app-ocr_paddle>`","OCR","Yellow","Yes"
   ":ref:`integration_openai <ai-integration_openai>`","Text processing, machine translation, speech-to-text, text-to-speech, image generation, OCR","Depends on the service provider","Depends on the service provider"
   ":ref:`integration_watsonx <ai-integration_watsonx>`","Text processing","Orange","Only if self-hosted"
   ":ref:`integration_replicate <ai-integration_replicate>`","Speech-to-text, image generation","Yellow","No"
   "`integration_deepl <https://apps.nextcloud.com/apps/integration_deepl>`_","Machine translation","Red","No"

Other AI features
^^^^^^^^^^^^^^^^^

These features are provided by a single app each. Features that build on text processing inherit the rating of the
installed text processing backend.

.. csv-table::
   :header: "Feature","App","Rating"

   "Smart inbox",":doc:`Mail <../groupware/mail>`","Green"
   "Image object recognition",":ref:`Recognize <ai-app-recognize>`","Green"
   "Image face recognition",":ref:`Recognize <ai-app-recognize>`","Green"
   "Video action recognition",":ref:`Recognize <ai-app-recognize>`","Green"
   "Audio music genre recognition",":ref:`Recognize <ai-app-recognize>`","Yellow"
   "Suspicious login detection","`Suspicious Login <https://apps.nextcloud.com/apps/suspicious_login>`_","Green"
   "Related resources","`Related Resources <https://apps.nextcloud.com/apps/related_resources>`_","Green"
   "Recommended files","*Recommendations*","Green"
   "Context Chat and Context Chat Search",":ref:`Context Chat <ai-app-context_chat>`","Depends on the text processing backend"
   "Context Agent",":ref:`Context Agent <ai-app-context_agent>`","Depends on the text processing backend"
   "Document generation",":doc:`Nextcloud Office <../office/index>`","Depends on the text processing backend"
   "Live transcription",":ref:`Live Transcription <ai-live-transcription>`","Yellow"

Ethical AI Rating
-----------------

Until Hub 3, we succeeded in offering features without relying on proprietary blobs or third party services. Yet, while there is a large community developing ethical, safe and privacy-respecting technologies, there are many other relevant technologies users might want to use. We want to provide users with these cutting-edge technologies – but also be transparent. For some use cases, ChatGPT might be a reasonable solution, while for more private, professional or sensitive data, it is paramount to have a local, on-prem, open solution. To differentiate these, we developed an Ethical AI Rating.

The rating has four levels:
 * Red
 * Orange
 * Yellow
 * Green

It is based on points from these factors:
 * Is the software (both for inferencing and training) under a free and open source license?
 * Is the trained model freely available for self-hosting?
 * Is the training data available and free to use?

If all of these points are met, we give a Green label. If none are met, it is Red. If 1 condition is met, it is Orange and if 2 conditions are met, Yellow.

The tables above show the rating of each app. The app pages explain how each rating comes about. For apps that connect
to an external service, the rating depends on the service provider and model you configure; see
:ref:`AI as a Service <ai-ai_as_a_service>` for the ratings of the supported providers.


.. _ai-overview-features-used-by-other-apps:

Features used by other apps
---------------------------

Some of our AI features are realized as generic APIs that any app can use and any app can provide an implementation for by registering a provider. These are described in the
following sections.

Text processing
^^^^^^^^^^^^^^^

.. _tp-consumer-apps:

As you can see in the table above we have multiple apps offering text processing using Large language models.
In downstream apps like Context Chat and assistant, users can use the text processing functionality regardless of which app implements it behind the scenes.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a graphical UI for the various tasks, a smart picker and "Chat with AI" functionality
* `Mail <https://apps.nextcloud.com/apps/mail>`_ for summarizing mail threads and suggesting smart replies (see :ref:`the Nextcloud Mail docs<mail_llm_processing>` for how to enable this)
* `Summary Bot <https://apps.nextcloud.com/apps/summary_bot>`_ for summarizing chat histories in `Talk <https://apps.nextcloud.com/apps/spreed>`_
* `Talk <https://apps.nextcloud.com/apps/spreed>`_ for summarizing chat history (see `Nextcloud Talk docs <https://nextcloud-talk.readthedocs.io/en/latest/settings/#app-configuration>`_ for how to enable this)
* `Text <https://apps.nextcloud.com/apps/text>`_ for offering an inline graphical UI for the various tasks
* `Collectives <https://apps.nextcloud.com/apps/collectives>`_ integrating Assistant through the smart picker to offer a graphical UI for the various tasks
* `Notes <https://apps.nextcloud.com/apps/notes>`_ integrating Assistant through the smart picker to offer a graphical UI for the various tasks
* `Whiteboard <https://apps.nextcloud.com/apps/whiteboard>`_ integrating Assistant through the smart picker to offer a graphical UI for the various tasks
* `Deck <https://apps.nextcloud.com/apps/deck>`_ integrating Assistant through the smart picker to offer a graphical UI for the various tasks
* `Nextcloud Office <https://apps.nextcloud.com/apps/richdocuments>`_ integrating Assistant through the smart picker to offer a graphical UI for the various tasks in documents
* `Desktop Clients <https://docs.nextcloud.com/server/latest/user_manual/en/desktop/index.html>`_ for simple "Chat with AI"

Backend apps
~~~~~~~~~~~~

* :ref:`llm2<ai-app-llm2>` - Runs open source AI LLM models on your own server hardware  (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* :ref:`integration_watsonx <ai-integration_watsonx>` - Integrates with IBM watsonx.ai, either on IBM Cloud or self-hosted (Customer support available upon request)


Machine translation
^^^^^^^^^^^^^^^^^^^

.. _mt-consumer-apps:

As you can see in the table above we have multiple apps offering machine translation capabilities. Each app brings its own set of supported languages.
In downstream apps like the Text app, users can use the translation functionality regardless of which app implements it behind the scenes.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ offering a graphical translation UI
* `Analytics <https://apps.nextcloud.com/apps/analytics>`_ for translating graph labels
* `Talk <https://apps.nextcloud.com/apps/spreed>`_ for translating messages and live translations in calls in conjunction with the :ref:`Live Transcription app <ai-live-transcription>`
* `Deck <https://apps.nextcloud.com/apps/deck>`_ for offering a translation UI in the card description
* *Text* for offering the translation menu
* `Notes <https://apps.nextcloud.com/apps/notes>`_ for offering a translation UI in the note content
* `Collectives <https://apps.nextcloud.com/apps/collectives>`_ for offering a translation UI in the page content
* `Whiteboard <https://apps.nextcloud.com/apps/whiteboard>`_ for offering a translation UI through the assistant
* `Nextcloud Office <https://apps.nextcloud.com/apps/richdocuments>`_ for offering translation UI in the document content
* `Mail <https://apps.nextcloud.com/apps/mail>`_ for offering translations for messages

Backend apps
~~~~~~~~~~~~

* :ref:`translate2 (ExApp)<ai-app-translate2>` - Runs open source AI translation models locally on your own server hardware (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* `DeepL integration <https://apps.nextcloud.com/apps/integration_deepl>`__ - Integrates with the deepl API to provide translation functionality from Deepl.com servers (Only community supported)

Speech-To-Text
^^^^^^^^^^^^^^

.. _stt-consumer-apps:

As you can see in the table above we have multiple apps offering Speech-To-Text capabilities. In downstream apps like the Talk app, users can use the transcription functionality regardless of which app implements it behind the scenes.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ offering a graphical UI for many AI features and a Chat with AI view
* `Talk <https://apps.nextcloud.com/apps/spreed>`_ for transcribing calls (see `Nextcloud Talk docs <https://nextcloud-talk.readthedocs.io/en/latest/settings/#app-configuration>`_ for how to enable this)

Backend apps
~~~~~~~~~~~~

* :ref:`stt_whisper2<ai-app-stt_whisper2>` - Runs open weights AI Speech-To-Text models on your own server hardware  (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* :ref:`integration_replicate <ai-integration_replicate>` - Integrates with the Replicate API to provide AI functionality from Replicate servers


Image generation
^^^^^^^^^^^^^^^^

.. _t2i-consumer-apps:

As you can see in the table above we have multiple apps offering Image generation capabilities. In downstream apps like the Assistant app, users can use the image generation functionality regardless of which app implements it behind the scenes.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a graphical UI and a smart picker
* `Deck <https://apps.nextcloud.com/apps/deck>`_ for inserting images with the smart picker
* *Text* for inserting images with the assistant and smart picker
* `Notes <https://apps.nextcloud.com/apps/notes>`_ for inserting images with the assistant and smart picker
* `Collectives <https://apps.nextcloud.com/apps/collectives>`_ for inserting images with the assistant and smart picker
* `Whiteboard <https://apps.nextcloud.com/apps/whiteboard>`_ for inserting images with the assistant and smart picker, generating diagrams and flowcharts with Mermaid
* `Nextcloud Office <https://apps.nextcloud.com/apps/richdocuments>`_ for inserting images with the assistant and smart picker

Backend apps
~~~~~~~~~~~~

* :ref:`Local Stable Diffusion 2 (ExApp)<ai-app-text2image_stablediffusion2>` (Customer support available upon request)
* :ref:`Local Image Generation: Flux (ExApp)<ai-app-text2image_flux>` (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* :ref:`integration_replicate <ai-integration_replicate>` - Integrates with the Replicate API to provide AI functionality from Replicate servers


Text-To-Speech
^^^^^^^^^^^^^^

.. _t2s-consumer-apps:

As you can see in the table above we have multiple apps offering speech generation capabilities. In downstream apps like the assistant app, users can use the speech generation functionality regardless of which app implements it behind the scenes.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a audio chat

Backend apps
~~~~~~~~~~~~

* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* :ref:`Local Text To Speech (ExApp)<ai-app-text2speech_kokoro>` (Customer support available upon request)

Context Chat
^^^^^^^^^^^^
Our Context Chat feature was introduced in Nextcloud Hub 7 (v28). It allows asking questions to the assistant related to your documents in Nextcloud. You will need to install both the context_chat app as well as the context_chat_backend External App. We look forward to your feedback!

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a graphical UI for the context chat tasks
* `Nextcloud Context Agent <https://apps.nextcloud.com/apps/context_agent>`_ for offering Context chat as a tool that the agent can execute in the "Chat with AI" feature

Backend apps
~~~~~~~~~~~~

* :ref:`context_chat + context_chat_backend<ai-app-context_chat>` -  (Customer support available upon request)

Provider apps
~~~~~~~~~~~~~

Apps can integrate their content with Context Chat to make it available for querying using Context Chat. The following apps have implemented this integration so far:

* *files*
* `Analytics <https://apps.nextcloud.com/apps/analytics>`_
* `Mail <https://apps.nextcloud.com/apps/mail>`_
* `Bookmarks <https://apps.nextcloud.com/apps/bookmarks>`_
* `Zammad integration <https://apps.nextcloud.com/apps/integration_zammad>`_

Context Chat Search
^^^^^^^^^^^^^^^^^^^
Our Context Chat Search feature allows searching through your documents using natural language. You will need to install both the context_chat app as well as the context_chat_backend External App. We look forward to your feedback!

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a graphical UI for the context chat search tasks

Backend apps
~~~~~~~~~~~~

* :ref:`context_chat + context_chat_backend<ai-app-context_chat>` -  (Customer support available upon request)

Provider apps
~~~~~~~~~~~~~

See *Context Chat* section above.


Context Agent
^^^^^^^^^^^^^
Our Context Agent feature was introduced in Nextcloud Hub 9 (v30). It allows asking the assistant to execute tasks related to Nextcloud. You will need to install both the context_agent app as well as a text processing provider.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a graphical UI for the "Chat with AI" feature

Backend apps
~~~~~~~~~~~~

* `Nextcloud Context Agent <https://apps.nextcloud.com/apps/context_agent>`_ for agentic AI capabilities in the "Chat with AI" feature (Customer support available upon request)

Provider apps
~~~~~~~~~~~~~

* :ref:`llm2<ai-app-llm2>` - Runs open source AI LLM models on your own server hardware  (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* :ref:`integration_watsonx <ai-integration_watsonx>` - Integrates with IBM watsonx.ai, either on IBM Cloud or self-hosted (Customer support available upon request)


Document generation
^^^^^^^^^^^^^^^^^^^
Since Hub 11 you can let Nextcloud automatically generate Office documents with content.
This functionality is available in the assistant app and made possible by the Nextcloud Office app.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_ for offering a graphical UI for the document generation tasks

Backend apps
~~~~~~~~~~~~

* `Nextcloud Office <https://apps.nextcloud.com/apps/richdocuments>`_

Provider apps
~~~~~~~~~~~~~

* :ref:`llm2<ai-app-llm2>` - Runs open source AI LLM models on your own server hardware  (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance (Customer support available upon request)
* :ref:`integration_watsonx <ai-integration_watsonx>` - Integrates with IBM watsonx.ai, either on IBM Cloud or self-hosted (Customer support available upon request)


Live transcription
^^^^^^^^^^^^^^^^^^
Since Hub 25 Autumn you can let Nextcloud automatically generate subtitles for video and audio calls in Nextcloud Talk.

Frontend apps
~~~~~~~~~~~~~

* `Talk <https://apps.nextcloud.com/apps/spreed>`_ for displaying the subtitles in calls

Backend apps
~~~~~~~~~~~~

* :ref:`live_transcription<ai-live-transcription>` - Runs open weights AI Speech-To-Text models on your own server hardware (Customer support available upon request)


Optical Character Recognition
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. _ocr-consumer-apps:

As you can see in the table above we have multiple apps offering OCR capabilities. In downstream apps like the assistant app, users can use OCR functionality regardless of which app implements it behind the scenes.

Frontend apps
~~~~~~~~~~~~~

* `Assistant <https://apps.nextcloud.com/apps/assistant>`_

Backend apps
~~~~~~~~~~~~

* :ref:`llm2<ai-app-llm2>` - Runs open source AI LLM models on your own server hardware; OCR requires a vision-capable model (Customer support available upon request)
* :ref:`integration_openai <ai-integration_openai>` - Integrates with OpenAI or any OpenAI-compatible service, such as a self-hosted LocalAI or Ollama instance; OCR requires version 5.0.0 or later (Customer support available upon request)
* :ref:`Local OCR: PaddleOCR (ExApp) <ai-app-ocr_paddle>` - (Customer support available upon request)

Windmill workflows
^^^^^^^^^^^^^^^^^^

You can use the AI endpoints in your :ref:`Windmill workflows<windmill_workflows>`. Some example workflows showcasing the possibilities of combining Windmill workflows with Nextcloud AI are available on the  `Windmill Hub <https://hub.windmill.dev/integrations/nextcloud/flows>`_


Improve AI task pickup speed
----------------------------
.. _ai-overview_improve-ai-task-pickup-speed:

Most AI tasks will be run as part of the background job system in Nextcloud which only runs jobs every 5 minutes by default.
To pick up scheduled jobs faster you can set up background job workers inside your Nextcloud main server/container that process AI tasks as soon as they are scheduled.
If the PHP code or the Nextcloud settings values are changed while a worker is running, those changes won't be effective inside the runner. For that reason, the worker needs to be restarted regularly. It is done with a timeout of N seconds which means any changes to the settings or the code will be picked up after N seconds (worst case scenario). This timeout does not, in any way, affect the processing or the timeout of the AI tasks.

.. versionchanged:: 32.0.7
    The command to run the worker has changed from ``background-job:worker`` to ``taskprocessing:worker``. If you are running an older version of Nextcloud, please use the old command.

Screen or tmux session
^^^^^^^^^^^^^^^^^^^^^^

Run the following occ command inside a screen or a tmux session, preferably 4 or more times for parallel processing of multiple requests by different or the same user (and as a requirement for some apps like context_chat).
It would be best to run one command per screen session or per tmux window/pane to keep the logs visible and the worker easily restartable.

.. code-block::

   set -e; while true; do sudo -E -u www-data php occ taskprocessing:worker -v -t 60; done

For Nextcloud-AIO you should use this command on the host server.

.. code-block::

   set -e; while true; do docker exec --user www-data nextcloud-aio-nextcloud php occ taskprocessing:worker -v -t 60; done

You may want to adjust the number of workers and the timeout (in seconds) to your needs.
The logs of the worker can be checked by attaching to the screen or tmux session.

Systemd service
^^^^^^^^^^^^^^^

1. Create a systemd service file in ``/etc/systemd/system/nextcloud-ai-worker@.service`` with the following content:

.. code-block::

    [Unit]
    Description=Nextcloud AI worker %i
    After=network-online.target
    Wants=network-online.target
    StartLimitIntervalSec=60
    StartLimitBurst=10

    [Service]
    User=www-data
    Group=www-data
    WorkingDirectory=/path/to/nextcloud
    ExecStart=/usr/bin/php occ taskprocessing:worker -v -t 60
    Restart=always
    RestartSec=2

    [Install]
    WantedBy=multi-user.target

You may want to adjust the timeout (-t 60) to your needs (in seconds).

2. Enable and start the service 4 or more times:

.. code-block::

   for i in {1..4}; do systemctl enable --now nextcloud-ai-worker@$i.service; done

The status of the workers can be checked with (replace 1 with the worker number):

.. code-block::

   systemctl status nextcloud-ai-worker@1.service

The list of workers can be checked with:

.. code-block::

   systemctl list-units --type=service | grep nextcloud-ai-worker

The complete logs of the workers can be checked with (replace 1 with the worker number):

.. code-block::

   journalctl -xeu nextcloud-ai-worker@1.service -f

If your Nextcloud runs inside a Docker container (for example with Nextcloud AIO), the worker has to run
*inside* the container. Make the service unit shown above wait for Docker by extending its ``[Unit]``
section:

.. code-block:: ini

   [Unit]
   Description=Nextcloud AI worker %i
   After=network.target docker.service
   Requires=docker.service

and call ``occ`` through ``docker exec`` in ``taskprocessing.sh`` instead of running it locally. The
``[Unit]`` ordering above only waits for the Docker daemon, not for the ``nextcloud-aio-nextcloud``
container, so the script waits until that container reports healthy before running ``occ`` (the AIO image
ships a healthcheck for php-fpm and the database). Without this wait the worker would exit immediately
after a host reboot and, with ``Restart=always``, hit systemd's start-rate limit and stay down until a
manual reset:

.. code-block:: bash

   #!/bin/sh
   echo "Starting Nextcloud AI Worker $1"
   i=0
   until [ "$(docker inspect -f '{{.State.Health.Status}}' nextcloud-aio-nextcloud 2>/dev/null)" = healthy ]; do
       i=$((i + 1))
       [ "$i" -ge 60 ] && echo "nextcloud-aio-nextcloud not healthy after 5 min" && exit 1
       sleep 5
   done
   docker exec -i nextcloud-aio-nextcloud sudo -E -u www-data php occ taskprocessing:worker -v -t 60

Use ``docker exec -i`` without ``-t``: systemd does not allocate a pseudo-TTY, so adding ``-t`` makes the
command fail with ``the input device is not a TTY``.


Frequently Asked Questions
--------------------------

Why is my prompt slow?
^^^^^^^^^^^^^^^^^^^^^^

Reasons for slow performance from a user perspective can be

 * Using CPU processing instead of GPU (sometimes this limit is imposed by the used app)
 * High user demand for the feature: User prompts and AI tasks are usually processed in the order they are received, which can cause delays when a lot of users access these features at the same time.
 * Background jobs only run every 5 minutes by default. Set up dedicated workers to pick up tasks right away, see
   :ref:`Improve AI task pickup speed <ai-overview_improve-ai-task-pickup-speed>`.

Why are AI tasks never processed?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If tasks stay in the *scheduled* state, check the following:

 * A backend app that implements the task type is installed and enabled. The task type must also be enabled in the
   **Assistant** section of the administration settings.
 * Background jobs are running, ideally via :ref:`system cron <system-cron-configuration-label>`, or via task processing
   workers, see :ref:`Improve AI task pickup speed <ai-overview_improve-ai-task-pickup-speed>`.
 * For backend apps that are External Apps (ExApps), the app's container is running and reachable. You can check this
   in the **AppAPI** section of the administration settings.

To see which tasks are waiting, run ``occ taskprocessing:task:list --status 1``. See
:ref:`Insight and debugging <ai-insight-and-debugging>` for more ways to inspect tasks.

Which backend app is used if several are installed?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You choose the backend app for each task type in the **Assistant** section of the administration
settings. For example, you can use a local app for text processing and an external service for image generation.

Does my data leave my server?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This depends on the backend app. Apps that run on your own hardware, such as *llm2* or *translate2*, keep all data on
your premises. Apps that integrate with an external service, such as OpenAI or DeepL, send the task input to that
service. The *OpenAI and LocalAI integration* keeps data on your premises only if you connect it to a self-hosted
service such as LocalAI, llama.cpp, vLLM or Ollama. The table at the top of this page shows for each app whether it keeps data on your
premises.

How can I turn off individual AI features?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

You can disable individual task types in the **Assistant** section of the administration settings, or
with ``occ taskprocessing:task-type:set-enabled <task-type-id> 0``. A disabled task type is not available to the
Assistant or any other app, even if a backend app implements it. To hide parts of the Assistant user interface, such as
the top menu entry or the smart pickers, see :ref:`the Assistant app settings <ai-app-assistant>`.

How long are AI tasks stored?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Tasks, including their input and output, are stored in the database and deleted automatically after 6 months. To
delete older tasks manually, run ``occ taskprocessing:task:cleanup`` and optionally pass a maximum age in seconds. See
:ref:`the task processing occ commands <taskprocessing_label>` for details.

Do I need a GPU?
^^^^^^^^^^^^^^^^

Not necessarily. All local backend apps run on x86_64 CPUs. Most of the
other local backend apps also support NVIDIA GPUs, which make them considerably faster, especially for large language
models and image generation. The **Requirements** section of each backend app's page lists the supported hardware
and recommended sizing. If you don't have suitable hardware, you can use an external service instead,
see :ref:`AI as a Service <ai-ai_as_a_service>`.
