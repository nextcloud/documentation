======================================
App: Local large language model (llm2)
======================================

.. _ai-app-llm2:

The *llm2* app is one of the apps that provide text processing functionality using Large language models in Nextcloud and act as a text processing backend for the :ref:`Nextcloud Assistant app<ai-app-assistant>`, the *mail* app and :ref:`other apps making use of the core Text Processing API<tp-consumer-apps>`. The *llm2* app specifically runs only open source models and does so entirely on-premises. Nextcloud can provide customer support upon request, please talk to your account manager for the possibilities.

This app uses `llama.cpp <https://github.com/abetlen/llama-cpp-python>`_ under the hood and is thus compatible with any model in *gguf* format.

However, we primarily test with the models listed below. Output quality will differ depending on which model you use and downstream tasks like summarization or Context Chat may not work on other models.
We thus recommend the following models:

* `Qwen 3.5 9B <https://huggingface.co/unsloth/Qwen3.5-9B-GGUF>`_ (good quality; multimodal vision; comes shipped with the app)
* `Gemma 4 E4B <https://huggingface.co/google/gemma-4-E4B-it-qat-q4_0-gguf>`_ (fast; multimodal vision and audio; comes shipped with the app)
* `OLMo 3 7B Instruct <https://huggingface.co/allenai/Olmo-3-7B-Instruct>`_ (fully open; green Ethical AI rating; text only; comes shipped with the app; see addendum below)

Multimodal chat
---------------

With a multimodal-capable model, *llm2* supports multimodal chat in the :ref:`Nextcloud Assistant app<ai-app-assistant>`: users can attach images (and with Gemma 4, also audio) to chat messages so the model can reason about their content. Text files can also be attached as context.

The following shipped models support multimodality:

* **Qwen 3.5 9B** - vision (images)
* **Gemma 4 E4B** - vision (images) and audio

Vision-capable models also register the *Analyze images* and *OCR* task types in addition to the usual text-processing tasks.

Multimodal models need a matching multimodal projector (``mmproj``) *gguf* file next to the model file. The projector files for the shipped Qwen 3.5 and Gemma 4 models are downloaded automatically with the models. If you supply your own multimodal model, place its ``mmproj`` file in ``/nc_app_llm2_data`` as well and set ``mmproj_path`` in the model's JSON configuration (see :ref:`Configuring alternate models <ai-app-llm2-configuring-alternate-models>` below).

Multilinguality
---------------

This app supports input and output in languages other than English if the underlying model supports the language.

Qwen 3.5 supports the following 201 languages: <https://qwen.ai/blog?id=qwen3.5>

Gemma 4 provides multilingual support, offering high-quality performance in 35 languages and basic support for 140 languages.

Llama 3.1 `supports the following languages: <https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct#multilingual-benchmarks>`_

* English
* Portuguese
* Spanish
* Italian
* German
* French
* Hindi
* Thai

Note that other languages may work as well, but only the above languages are guaranteed to work with Llama 3.1.

Requirements
------------

* This app is built as an External App and thus depends on AppAPI v3.1.0 or higher
* Nextcloud AIO is supported
* We currently support NVIDIA GPUs and x86_64 CPUs
* CPU that supports AVX and AVX2 instruction
* CUDA >= v12.4 on your host system
* GPU Sizing

   * A NVIDIA GPU with at least 8GB VRAM
   * At least 12GB of system RAM

* CPU Sizing

   * At least 12GB of system RAM
   * The more cores you have and the more powerful the CPU the better, we recommend 10-20 cores
   * The app will hog all cores by default, so it is usually better to run it on a separate machine

Installation
------------

0. Make sure the :ref:`Nextcloud Assistant app<ai-app-assistant>` is installed
1. :ref:`Install AppAPI and setup a Deploy Demon<ai-app_api>`
2. Install the "Local large language model" ExApp via the "Apps" page in the Nextcloud web admin user interface

Supplying alternate models
~~~~~~~~~~~~~~~~~~~~~~~~~~

This app allows supplying alternate LLM models as *gguf* files in the ``/nc_app_llm2_data`` directory of the docker container.

1. Download a **gguf** model e.g. from huggingface
2. Copy the **gguf** file to ``/nc_app_llm2_data`` inside the docker container
3. Restart the llm2 ExApp
4. Select the new model in the Nextcloud AI admin settings


.. _ai-app-llm2-configuring-alternate-models:

Configuring alternate models
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Since every model requires slightly different inference parameters, you can pass along a configuration file for the alternate model files you supply.

The configuration file for a model file must have the same name as the model file but must end in ``.json`` instead of ``.gguf``.

The strings ``{system_prompt}`` and ``{user_prompt}`` are variables that will be filled in by the app, so they must be part of your prompt template.

Here is an example config file for Llama 2:

.. code-block:: json

   {
     "prompt": "<|im_start|> system\n{system_prompt}\n<|im_end|>\n<|im_start|> user\n{user_prompt}\n<|im_end|>\n<|im_start|> assistant\n",
     "loader_config": {
        "n_ctx": 4096,
        "max_tokens": 2048,
        "stop": ["<|im_end|>"]
     }
   }

Here is an example configuration for Llama 3:

.. code-block:: json

   {
     "prompt": "<|begin_of_text|><|start_header_id|>system<|end_header_id|>\n{system_prompt}<|eot_id|><|start_header_id|>user<|end_header_id|>\n{user_prompt}<|eot_id|>\n<|start_header_id|>assistant<|end_header_id|>\n",
     "loader_config": {
         "n_ctx": 8000,
         "max_tokens": 4000,
         "stop": ["<|eot_id|>"],
         "temperature": 0.3
     }
   }

Scaling
-------

It is currently not possible to scale this app, we are working on this. Based on our calculations an instance has a rough capacity of 1000 user requests per hour. However, this number is based on theory and we do appreciate real-world feedback on this.
If you would like to scale up your language model usage, we recommend using an :ref:`AI as a Service provider<ai-ai_as_a_service>` or hosting a service compatible with the OpenAI API yourself that can be scaled up and connecting nextcloud to it via the `integration_openai app <https://apps.nextcloud.com/apps/integration_openai>`_.

App store
---------

You can also find the app in our app store, where you can write a review: `<https://apps.nextcloud.com/apps/llm2>`_

Repository
----------

You can find the app's code repository on GitHub where you can report bugs and contribute fixes and features: `<https://github.com/nextcloud/llm2>`_

Nextcloud customers should file bugs directly with our Support system.

Ethical AI Rating
-----------------

The rating depends on the model you use.

Qwen 3.5 and Gemma 4: Yellow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Positive:

* The software for training and inferencing of these models is open source
* The trained models are freely available, and thus can be run on-premises

Negative:

* The training data is not freely available, making it not possible to check or correct for bias or optimise the
  performance and CO2 usage

OLMo 3: Green
~~~~~~~~~~~~~

Positive:

* The software for training and inferencing of this model is open source
* The trained model is freely available, and thus can be run on-premises
* The training data is freely available, making it possible to check or correct for bias or optimise the performance
  and CO2 usage

See :ref:`Running with a fully open model <ai-app-llm2-fully-open-model>` below.

Learn more about the Nextcloud Ethical AI Rating
`in our blog <https://nextcloud.com/blog/nextcloud-ethical-ai-rating/>`_.

Known Limitations
-----------------

* We currently only support languages that the underlying model supports; correctness of language use in languages other than English may be poor depending on the language's coverage in the model's training data (We recommend Qwen 3.5 for Asian languages, while Gemma 4 is better for European languages)
* Language models can be bad at reasoning tasks
* Language models can be bad at math
* Language models are likely to generate false information and should thus only be used in situations that are not critical. It's recommended to only use AI at the beginning of a creation process and not at the end, so that outputs of AI serve as a draft for example and not as final product. Always check the output of language models before using it.
* Make sure to test the language model you are using it for whether it meets the use-case's quality requirements
* Language models notoriously have a high energy consumption, if you want to reduce load on your server you can choose smaller models or quantized models in exchange for lower accuracy
* Multimodal features (chat with image or audio attachments, Analyze images, OCR) require a multimodal-capable model and its matching ``mmproj`` file; text-only models such as Llama 3.1 will not process image or audio attachments
* Customer support is available upon request, however we can't solve false or problematic output, most performance issues, or other problems caused by the underlying model. Support is thus limited only to bugs directly caused by the implementation of the app (connectors, API, front-end, AppAPI)

.. _ai-app-llm2-fully-open-model:

Addendum: Running with a fully open model
-----------------------------------------

If you would like to use a fully open model that scores a green score on our Ethical AI rating, we recommend the following model:

* Olmo 3 (either in 7B or 32B): `<https://huggingface.co/allenai/Olmo-3-7B-Instruct>`_

What makes OLMo a fully open model?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* The code for training, fine-tuning and inference of the model is publicly available and fully open source
* The training data with which the model is pretrained is publicly available
* The model itself is publicly available and fully open source
* The instruction tuning data is publicly available
* The Reinforcement learning model is publicly available and fully open source

Limitations
~~~~~~~~~~~

* OLMo currently only works well with English language input
* In our tests it sometimes produced hallucinated or garbled output; make sure to thoroughly test the model for your use case
* It cannot use tools, so cannot be used in conjunction with :ref:`Context Agent <ai-app-context_agent>`
