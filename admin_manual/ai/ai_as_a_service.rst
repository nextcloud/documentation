===============
AI as a Service
===============

.. _ai-ai_as_a_service:

At Nextcloud, we focus on creating on-premise AI apps that run fully self-hosted on your own servers in order to preserve your privacy and data sovereignty.
However, you can also offload these resource-heavy tasks to an "AI as a Service" provider offering API access in exchange for payment.
Examples of such providers are `OpenAI <https://platform.openai.com/>`_, with its ChatGPT APIs providing language model access
among other APIs, as well as `Replicate <https://replicate.com/>`_ and `IBM watsonx <https://www.ibm.com/watsonx>`_.

Installation
------------

In order to use these providers you will need to install the respective app from the app store:

* ``integration_openai``

* ``integration_replicate``

* ``integration_watsonx``

You can then add your account information, set rate limits, and set the providers live in the "Artificial intelligence" section of the administration settings.

Optionally (but recommended), setup background workers for faster pickup of tasks. See :ref:`the relevant section in AI Overview<ai-overview_improve-ai-task-pickup-speed>` for more information.

.. _ai-integration_openai:

OpenAI integration
------------------

With this application, you can also connect to a self-hosted LocalAI or Ollama instance or to any service that implements an API similar enough to the OpenAI API,
for example `IONOS AI Model Hub <https://docs.ionos.com/cloud/ai/ai-model-hub>`_,
`Plusserver <https://www.plusserver.com/en/ai-platform/>`_, `Groqcloud <https://console.groq.com>`_, `MistralAI <https://mistral.ai>`_ or `Together AI <https://together.ai>`_.

Do note, however, that we test the Assistant tasks that this app implements only with OpenAI models and only against the OpenAI API, we thus cannot guarantee other models and APIs will work.
Some APIs claiming to be compatible with OpenAI might not be fully compatible so we cannot guarantee that they will work with this app.

Ethical AI Rating
^^^^^^^^^^^^^^^^^

The rating of this app depends on the service provider and the model you configure:

.. csv-table::
   :class: configuration-table
   :widths: 18 20 12 20 18 12
   :header: "Service provider","Rating","Open source","Freely available model","Freely available training data","Keeps data on premises"

   "OpenAI","Red","No","No","No","No"
   "LocalAI","Yellow (Green with a fully open model)","Yes","Yes, e.g. Llama models by Meta","Depends on the model","Yes"
   "Ollama","Yellow (Green with a fully open model)","Yes","Yes, e.g. Llama models by Meta","Depends on the model","Yes"
   "IONOS AI Model Hub","Orange","No","Yes","No","No"
   "Plusserver","Orange","No","Yes","No","No"
   "Groqcloud","Orange","No","Yes","No","No"
   "MistralAI","Orange","No","Yes","No","No"

For speech-to-text, OpenAI uses its Whisper models, which are freely available. This raises the rating of OpenAI to
Orange for speech-to-text.

A fully open model makes its training data freely available, for example the OLMo models by AI2.

Learn more about the Nextcloud Ethical AI Rating
`in our blog <https://nextcloud.com/blog/nextcloud-ethical-ai-rating/>`_.

.. _ai-integration_watsonx:

IBM watsonx.ai integration
--------------------------

With this application, you can also connect to a self-hosted cluster running the IBM watsonx.ai software.

Do note, however, that we test the Assistant tasks that this app implements only with the provided foundation models and only against IBM Cloud servers.
We thus cannot guarantee that other models or server instances will work.

Ethical AI Rating
^^^^^^^^^^^^^^^^^

**Rating: Orange**

Positive:

* The trained models, for example the Granite models by IBM, are freely available

Negative:

* The IBM watsonx.ai software is not open source
* The training data is not freely available

With IBM watsonx.ai as a Service, your data is processed on IBM Cloud servers. With a self-hosted IBM watsonx.ai
software deployment, your data stays on your premises.

.. _ai-integration_replicate:

Replicate integration
---------------------

With this application, you can generate images and transcribe audio using models hosted on the
`Replicate <https://replicate.com/>`_ platform.

Ethical AI Rating
^^^^^^^^^^^^^^^^^

**Rating: Yellow**

Positive:

* The software for inferencing the used models is open source
* The trained models, Stable Diffusion by StabilityAI and Whisper by OpenAI, are freely available

Negative:

* The training data is not freely available
* Your data is processed on Replicate servers


Improve performance
-------------------

Prompts from these apps can have a delay of up to 5 minutes.
This can be optimized and more information can be found in :ref:`the relevant section in AI Overview <ai-overview_improve-ai-task-pickup-speed>`.
