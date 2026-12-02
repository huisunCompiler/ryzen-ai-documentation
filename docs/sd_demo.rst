#######################
Running Models on NPU
#######################

Activate the Ryzen AI environment and change to ``GenAI-SD\test`` before you run
the examples. Directory layout and the model cache are described in
:ref:`installation-steps`.

.. code-block:: powershell

   & "C:\Program Files\RyzenAI\ryzen-ai-1.9.5\Scripts\Activate.ps1"
   $env:RYZEN_AI_INSTALLATION_PATH = "C:\Program Files\RyzenAI\1.9.5"
   cd "$env:RYZEN_AI_INSTALLATION_PATH\GenAI-SD\test"

To raise NPU performance, switch to performance mode:

.. code-block:: powershell

   xrt-smi configure --pmode performance

Other modes are documented in :ref:`xrt-smi configure <xrt-smi-configure>`.

Each example calls ``run.py`` and passes a Hugging Face model id with
``--model_id``. Flag details are in the ``README.md`` file in the ``GenAI-SD``
directory.

Medusa M1.0.3 adds its own public NPU models, including Wan2.1 text-to-video,
Z-Image, Ideogram 4, and Flux.3-Image-Klein, plus SD3.0 ControlNet and inpainting,
dynamic resolution, NPU preemption, and ComfyUI support. See
:ref:`medusa-models`.

AIE2P platforms (STX, KRK, GPT)
===============================

The text-to-image, image-to-image, and inpainting examples in this section run
on the AIE2P platforms: Strix (STX), Krackan Point (KRK), and Gorgon Point (GPT).
Pass a ``model_id`` that does not end with ``-medusa``. Medusa (MDS) models are
in :ref:`medusa-models`.

Text-to-Image
-------------

Text-to-image generation uses a text prompt and no control image. The examples
below cover SD1.5, SD-Turbo, and SDXL-Turbo at 512x512; SDXL-base, Segmind-Vega,
DreamShaper XL Lightning, SSD-1B, Playground v2.5, FLUX.1-Schnell, and
FLUX.2-klein-4B at their default sizes; and SD3.0 / SD3.5 with ``-C None``.
Add ``-H``, ``-W``, and ``-n`` when the pipeline accepts them.

.. code-block:: powershell

   python run.py --model_id amd/stable-diffusion-1.5-amdnpu
   python run.py --model_id stabilityai/sd-turbo-amdnpu
   python run.py --model_id stabilityai/sdxl-turbo-amdnpu
   python run.py --model_id stabilityai/sdxl-base-amdnpu
   python run.py --model_id amd/segmind-vega-amdnpu
   python run.py --model_id amd/dreamshaper-xl-lightning-amdnpu
   python run.py --model_id amd/SSD-1B-amdnpu
   python run.py --model_id amd/playground-v2.5-1024px-aesthetic-amdnpu
   python run.py --model_id amd/FLUX.1-schnell-amdnpu
   python run.py --model_id amd/FLUX.2-klein-4B-amdnpu
   python run.py -C None --model_id stabilityai/stable-diffusion-3-medium-amdnpu -H 1024 -W 1024 -n 50
   python run.py -C None --model_id stabilityai/stable-diffusion-3.5-medium-amdnpu -H 1024 -W 1024 -n 50

Pass a custom prompt with ``--prompt``:

.. code-block:: powershell

   python run.py --model_id stabilityai/stable-diffusion-1.5-amdnpu --prompt "Photo of an ultra realistic sailing ship, dramatic light, pale sunrise, cinematic lighting, battered, low angle, trending on artstation, 4k, hyper realistic, focused, extreme details"

Image-to-Image with ControlNet
-------------------------------

Image-to-image generation takes a prompt and a control image. For SD3.x, select
the ControlNet type with ``-C`` (``canny``, ``pose``, ``tile``, or ``depth``).
SD3.x defaults to 512x512; set another size with ``-W`` and ``-H``. Presets are
listed in :ref:`supported-models` and :ref:`Dynamic resolution (DynRes) <dynres>`.

A minimal Canny run:

.. code-block:: powershell

   python run.py -C canny --model_id stabilityai/stable-diffusion-3-medium-amdnpu

If you omit ``--control_image_path``, this example uses ``.\ref\canny.jpg``.
Images are written to ``generated_images`` unless you set ``--output_path``,
for example to any folder you have write access to.


**SD1.5 ControlNet Canny (i2i-canny)**

.. code-block:: powershell

   python run.py --model_id amd/sd1.5-controlnet-canny-amdnpu

**Segmind-Vega (i2i, no ControlNet path)**

.. code-block:: powershell

   python run.py --model_id amd/segmind-vega-amdnpu --control_image_path .\assets\controlimg_input_1024x1024.png --strength 0.95

**SD3.0 ControlNet (canny / pose / tile / depth)**

.. code-block:: powershell

   python run.py -C canny --model_id stabilityai/stable-diffusion-3-medium-amdnpu --prompt "Anime style illustration of a girl wearing a suit. A moon in sky. In the background we see heavy rain approaching. text 'InstantX' on image" -H 1024 -W 1024 --control_image_path .\ref\canny.jpg -n 50
   python run.py -C pose --model_id stabilityai/stable-diffusion-3-medium-amdnpu --prompt "Anime style illustration of a girl wearing a suit. A moon in sky. In the background we see heavy rain approaching. text 'InstantX' on image" -H 1024 -W 1024 --control_image_path .\ref\pose.jpg -n 50
   python run.py -C tile --model_id stabilityai/stable-diffusion-3-medium-amdnpu --prompt "Anime style illustration of a girl wearing a suit. A moon in sky. In the background we see heavy rain approaching. text 'InstantX' on image" -H 1024 -W 1024 --control_image_path .\ref\tile.jpg -n 50
   python run.py -C depth --model_id stabilityai/stable-diffusion-3-medium-amdnpu -H 1024 -W 1024 --control_image_path .\assets\depth.jpeg -n 50

**SD3.5 ControlNet Canny (i2i-canny)**

After copying SD3.0 Canny ControlNet into the SD3.5 layout as required:

.. code-block:: powershell

   python run.py -C canny --model_id stabilityai/stable-diffusion-3.5-medium-amdnpu --prompt "Anime style illustration of a girl wearing a suit. A moon in sky. In the background we see heavy rain approaching. text 'InstantX' on image" -H 1024 -W 1024 --control_image_path .\ref\canny.jpg -n 50


For SD3 and SD3.5, ``-O1`` (or ``--optimize_o1``) skips selected DiT denoising steps and shortens inference.

Inpainting
----------

SD3.0 inpainting (``-C Inpainting``) takes a base image and a mask.
``--control_image_path`` and ``--control_mask_path`` accept a local path or a URL.

.. code-block:: powershell

   python run.py --model_id stabilityai/stable-diffusion-3-medium-amdnpu -C Inpainting --prompt "A cat is sitting next to a puppy" --n_prompt "deformed, distorted, disfigured, poorly drawn, bad anatomy, wrong anatomy, extra limb, missing limb, floating limbs, mutated hands and fingers, disconnected limbs, mutation, mutated, ugly, disgusting, blurry, amputation, NSFW" -n 28 --controlnet_conditioning_scale 0.95 --control_image_path "https://huggingface.co/alimama-creative/SD3-Controlnet-Inpainting/resolve/main/images/dog.png" --control_mask_path "https://huggingface.co/alimama-creative/SD3-Controlnet-Inpainting/resolve/main/images/dog_mask.png" --seed 42

Running with AMD Stable Diffusion Sandbox
==========================================

AMD SD Sandbox runs Stable Diffusion pipelines on AMD Ryzen AI hardware. Use it
to evaluate, compare, and deploy several pipelines from one interface.

See the `AMD SD Sandbox GitHub repository <https://github.com/amd/sd-sandbox>`_.

.. _medusa-models:

Medusa platform models (M1.0.3)
=====================================

Medusa M1.0.3 provides NPU-tuned Stable Diffusion pipelines for the Medusa
platform. The models are public Hugging Face repositories, and each one follows
the Hugging Face license on its model card.

What is new in M1.0.3:

* **Wan2.1-T2V-1.3B text-to-video:** the DiT runs on the NPU. The pipeline generates 480P
  (832x480) video of 81 frames at 16 fps, about 5 s, and saves it as an MP4 file.
* **Z-Image:** Z-Image-Base is text-to-image at 736x1280. Z-Image-Turbo is text-to-image at
  1024x1024.
* **Ideogram 4:** text-to-image at 1024x1024 and 512x512.
* **Flux.3-Image-Klein:** text-to-image, plus image-to-image with one or two input images, like
  FLUX.2-Klein. It accepts the 11 resolutions in :ref:`dynres`, or any width and height that
  are multiples of 16.
* **SD3.0 ControlNet and inpainting:** the same 20 resolutions as on Strix and Krackan.
* **ComfyUI:** the GenAI-SD nodes and the NPU Monitor node install into ComfyUI with one
  script. See `Running in ComfyUI`_.
* **LoRA:** on Medusa, the models listed in :ref:`medusa-lora-support` accept LoRA files with
  ``--lora_path`` and ``--lora_scale``. See :ref:`medusa-lora`.
* **Dynamic resolution:** most pipelines accept several resolutions and aspect ratios. See :ref:`Dynamic resolution (DynRes) <dynres>`.
* **Preemption:** all Medusa pipelines support NPU preemption. A request waits at most 100 ms at DPM1 (480 MHz). See `Preemption`_.
* **Model cache:** set ``RYZENAI_GENAI_SD_MODELS_ROOT`` to download and load models from another directory. See :ref:`installation-steps`.

.. _medusa-installation:

Installation steps (Medusa)
---------------------------

Install Medusa M1.0.3 with the Ryzen AI 1.9.5 installer. Activate the
environment and set the model cache as described in :ref:`installation-steps`.
``run.py`` is in ``GenAI-SD\test``.

.. note::

   **One installer for several platforms.** The same Ryzen AI installer supports
   STX, KRK, GPT, and MDS. On Medusa (MDS), use a repository whose ``model_id``
   ends with ``-medusa``. See :ref:`medusa-supported-models`.

.. tip::

   **Disable VBS for better performance.** Windows Virtualization-based Security (VBS)
   adds overhead to NPU workloads. Turning VBS off improves SD pipeline performance by
   **about 3% to 20%**, depending on the model and resolution.

   To turn VBS off, open **Windows Security > Device security > Core isolation**, set
   **Memory integrity** to **Off**, and restart the PC. Then check ``msinfo32``: the
   "Virtualization-based security" line must no longer show "Running". If it does, disable
   VBS through your organization's policy or with ``bcdedit /set hypervisorlaunchtype off``,
   and restart the PC again.

   VBS is a Windows security feature. Disable it only on systems where this trade-off is
   acceptable.

.. _medusa-preemption:

Preemption
----------

All Medusa models in :ref:`medusa-supported-models` support preemption. A
preemption request can interrupt the running workload so the NPU can run another
one, then resume it.

A preemption request waits at most 100 ms at DPM1 (480 MHz).

.. _medusa-running:

Running Medusa Models (M1.0.3)
-----------------------------------

Run the commands below from ``GenAI-SD\test`` after activating the environment
(:ref:`installation-steps`). ``--model_id`` is required. Model ids and default
``-n`` are in :ref:`medusa-supported-models`.

.. code-block:: powershell

   python run.py --model_id <model_id> [optional_flags]

``python run.py --help`` lists every flag and its default. ``-n`` sets the number
of denoising steps. A pipeline uses its default resolution unless you pass
``-H`` and ``-W`` (see :ref:`Dynamic resolution (DynRes) <dynres>`).

If the model is not cached yet, ``run.py`` downloads it from Hugging Face into
``GenAI-SD\models``, or into ``$env:RYZENAI_GENAI_SD_MODELS_ROOT`` when that
variable is set. Images are saved under ``GenAI-SD\test\generated_images`` unless
you set ``--output_path``.

**Text-to-Image**

.. code-block:: powershell

   python run.py --model_id "amd/stable-diffusion-1.5-amdnpu-medusa" -n 50 --prompt "a beautiful landscape"
   python run.py --model_id "amd/sdxl-turbo-amdnpu-medusa" -n 4 -H 512 -W 512 --guidance_scale 0.0 --prompt "a beautiful landscape"
   python run.py --model_id "amd/sdxl-base-amdnpu-medusa" -n 30 -H 1024 -W 1024 --prompt "a beautiful landscape"
   python run.py --model_id "amd/segmind-vega-amdnpu-medusa" -n 9 -H 1024 -W 1024 --prompt "a cozy European cafe terrace on a rainy evening"
   python run.py --model_id "amd/dreamshaper-xl-lightning-amdnpu-medusa" -n 50 -H 1024 -W 1024 --prompt "a majestic dragon flying above snow-covered mountains at sunset"
   python run.py --model_id "amd/SSD-1B-amdnpu-medusa" -n 30 -H 1024 -W 1024 --prompt "a red sports car beside a mountain lake at sunrise"
   python run.py --model_id "amd/playground-v2.5-1024px-aesthetic-amdnpu-medusa" -n 30 -H 1024 -W 1024 --prompt "a young woman sitting at a Paris cafe during golden hour"
   python run.py --model_id "amd/FLUX.1-schnell-amdnpu-medusa" -n 4 -H 1024 -W 1024
   python run.py --model_id "amd/stable-diffusion-3.5-medium-amdnpu-medusa" -n 30 -H 1024 -W 1024

**Dynamic resolution**

Pass any size from :ref:`Dynamic resolution (DynRes) <dynres>` with ``-H`` and ``-W``:

.. code-block:: powershell

   python run.py --model_id "amd/sdxl-turbo-amdnpu-medusa" -n 4 -H 512 -W 384 --guidance_scale 0.0 --prompt "a beautiful landscape"
   python run.py --model_id "amd/sdxl-base-amdnpu-medusa" -n 30 -H 576 -W 1024 --prompt "a beautiful landscape"
   python run.py --model_id "amd/FLUX.1-schnell-amdnpu-medusa" -n 4 -H 768 -W 1024
   python run.py --model_id "amd/stable-diffusion-3.5-medium-amdnpu-medusa" -n 30 -H 480 -W 640
   python run.py --model_id "amd/FLUX.2-klein-4B-amdnpu-medusa" -n 4 -H 928 -W 1152 --prompt "a beautiful landscape"
   python run.py --model_id "amd/FLUX.2-klein-4B-amdnpu-medusa" -n 4 -H 768 -W 1024 --prompt "Change the dress to red" --edit_image_path ".\assets\flux2_img2.png"

**Z-Image-Turbo and Z-Image-Base**

Z-Image-Turbo runs at 1024x1024. Z-Image-Base runs at 736x1280 (``-W 736 -H 1280``)
with a guidance scale of 4.0.

.. code-block:: powershell

   python run.py --model_id "amd/Z-Image-Turbo-amdnpu-medusa" -H 1024 -W 1024 -n 9 --seed 42 --prompt "Young Chinese woman in red Hanfu, intricate embroidery. Impeccable makeup, red floral forehead pattern. Elaborate high bun, golden phoenix headdress, red flowers, beads. Holds round folding fan with lady, trees, bird. Soft-lit outdoor night background, silhouetted tiered pagoda, blurred colorful distant lights."
   python run.py --model_id "amd/Z-Image-amdnpu-medusa" -H 1280 -W 736 -n 50 --guidance_scale 4.0 --seed 42 --prompt "A cozy reading nook by a rain-streaked window, warm lamp light, a cat asleep on a knitted blanket, soft film photography"

**Ideogram 4**

Ideogram 4 runs at 1024x1024 or 512x512. It takes a JSON caption as the prompt. A
plain-text prompt returns an "Image blocked by safety filter" image. There is no
negative prompt. Without ``--prompt``, ``run.py`` uses a built-in JSON caption.

.. code-block:: powershell

   python run.py --model_id "amd/ideogram4-amdnpu-medusa" -H 1024 -W 1024 -n 48 --guidance_scale 7.0
   python run.py --model_id "amd/ideogram4-amdnpu-medusa" -H 512 -W 512 -n 48 --guidance_scale 7.0

**Wan2.1 text-to-video**

Wan2.1-T2V-1.3B runs its DiT on the NPU. It generates 480P video (832x480) of 81
frames at 16 fps, about 5 s. ``--num_frames`` and ``--fps`` set the frame count and
the frame rate, and default to 81 and 16. The video is saved as an MP4 file under
the output directory, and ``run.py`` prints a ``[Video saved]`` line with its path.

.. code-block:: powershell

   python run.py --model_id "amd/Wan2.1-T2V-1.3B-amdnpu-medusa" -H 480 -W 832 -n 50 --num_frames 81 --fps 16 --prompt "A cat walks on the grass."

**SD3.0 ControlNet and inpainting**

SD3.0 on Medusa supports text-to-image, ControlNet, and inpainting with the same
flags as the examples under `Image-to-Image with ControlNet`_ and `Inpainting`_. It
accepts the 20 resolutions in :ref:`Dynamic resolution (DynRes) <dynres>`.

.. code-block:: powershell

   python run.py -C None --model_id "amd/stable-diffusion-3-medium-amdnpu-medusa" -H 1024 -W 1024 --prompt "a beautiful landscape"
   python run.py -C canny --model_id "amd/stable-diffusion-3-medium-amdnpu-medusa" -H 1024 -W 1024 --control_image_path .\ref\canny.jpg
   python run.py -C canny --model_id "amd/stable-diffusion-3-medium-amdnpu-medusa" -H 768 -W 1024 --control_image_path .\ref\canny.jpg
   python run.py -C Inpainting --model_id "amd/stable-diffusion-3-medium-amdnpu-medusa" -H 1024 -W 1024 --prompt "holiday" --control_image_path .\ref\inpainting\origin.jpg --control_mask_path .\ref\inpainting\mask.jpg

**FLUX.2-Klein-4B and Flux.3-Image-Klein**

FLUX.2-Klein-4B and Flux.3-Image-Klein each share one repository for text-to-image,
one-image edit, and two-image edit. Pass one path to ``--edit_image_path`` for a
single input, or two paths for two inputs. Flux.3-Image-Klein accepts the 11 resolutions in
:ref:`dynres`, or any width and height that are multiples of 16.

.. code-block:: powershell

   python run.py --model_id "amd/FLUX.2-klein-4B-amdnpu-medusa" -H 1024 -W 1024 -n 4 --prompt "A beautiful anime girl with long silver hair and blue eyes, wearing a flowing white dress. Standing in a field of flowers under golden sunset. Soft warm lighting, gentle breeze, petals floating in the air. Highly detailed, delicate face, clean line art, vibrant colors, dreamy atmosphere."
   python run.py --model_id "amd/FLUX.2-klein-4B-amdnpu-medusa" -H 1024 -W 1024 -n 4 --prompt "Change the dress to red" --edit_image_path ".\assets\flux2_img2.png"
   python run.py --model_id "amd/FLUX.2-klein-4B-amdnpu-medusa" -H 1024 -W 1024 -n 4 --prompt "Replace the astronaut in image 1 with the girl in image 2" --edit_image_path ".\assets\flux2_img1.png" ".\assets\flux2_img2.png"

   python run.py --model_id "amd/flux-3-image-klein-amdnpu-medusa" -H 1024 -W 1024 --prompt "A beautiful anime girl with long silver hair and blue eyes, wearing a flowing white dress, standing in a field of flowers under a golden sunset."
   python run.py --model_id "amd/flux-3-image-klein-amdnpu-medusa" -H 1024 -W 1024 --prompt "Change the dress to red" --edit_image_path ".\assets\flux2_img2.png"
   python run.py --model_id "amd/flux-3-image-klein-amdnpu-medusa" -H 1024 -W 1024 --prompt "Replace the astronaut in image 1 with the girl in image 2" --edit_image_path ".\assets\flux2_img1.png" ".\assets\flux2_img2.png"
   python run.py --model_id "amd/flux-3-image-klein-amdnpu-medusa" -H 864 -W 1280 --prompt "A beautiful anime girl with long silver hair and blue eyes, wearing a flowing white dress, standing in a field of flowers under a golden sunset."

**Segmind-Vega (i2i, no ControlNet path)**

Segmind-Vega can edit an image from a control image passed with
``--control_image_path``. ``--strength`` sets how strongly that image influences
the result.

.. code-block:: powershell

   python run.py --model_id "amd/segmind-vega-amdnpu-medusa" --control_image_path .\assets\controlimg_input_1024x1024.png --strength 0.95 --prompt "a cozy European cafe terrace on a rainy evening"

.. note::

   ``test\assets`` and ``test\ref`` hold images for several examples. Medusa commands
   use only the paths shown above.

.. _medusa-lora:

LoRA
----

LoRA runs only on the Medusa NPU. Pass one or more ``.safetensors`` files with
``--lora_path``. Pass a strength with ``--lora_scale``. The default is 1.0. One
scale applies to every file, or you can give one scale per file. The models that
support LoRA are listed in :ref:`medusa-lora-support`.

.. code-block:: powershell

   python run.py --model_id "amd/sdxl-base-amdnpu-medusa" -n 30 -H 1024 -W 1024 --prompt "a portrait, oil painting" --lora_path "<path to LoRA .safetensors>" --lora_scale 0.8
   python run.py --model_id "amd/Z-Image-Turbo-amdnpu-medusa" -H 1024 -W 1024 -n 9 --guidance_scale 0.0 --seed 42 --prompt "a portrait, oil painting" --lora_path "<path to LoRA .safetensors>" --lora_scale 0.8

The first run with a new LoRA takes longer, because the LoRA is merged into the model.
Later runs with the same LoRA take the normal time.

Output logs
-----------

Each run prints:

* the resolution (``Using resolution from args: {height, width}``)
* the effective configuration (``prompt``, ``n_prompt``, ``num_inference_steps``,
  ``num_images_per_prompt``, ``guidance_scale``, ``control_image_path``,
  ``strength``, ``seed``, and related fields)
* a progress bar for the denoising steps
* a Model Load Summary with each component (tokenizer, text encoder, scheduler,
  UNet or transformer, VAE decoder), its device (CPU, GPU, or NPU), load time in
  seconds, and memory in MB
* total load time and memory, grouped by device
* pipeline execution time
* an ``[Image saved] <path>`` line for each image, or a ``[Video saved] <path>`` line for
  each Wan2.1 video

.. _comfyui-run:

Running in ComfyUI
------------------

Install the GenAI-SD nodes first (see :ref:`installation-steps`). ComfyUI is not
included with GenAI-SD. Clone it from
`comfy-org/comfyui <https://github.com/comfy-org/comfyui>`_ yourself. Then start ComfyUI
from the folder you installed the nodes into. Replace ``<ComfyUI>`` with that folder.
Keep ``--cpu``: it only selects the ComfyUI backend, and inference still runs on the NPU.

.. code-block:: powershell

   python <ComfyUI>\main.py --cpu

The example workflows are in the saved workflows list under ``genai_sd``, and in the
templates of the GenAI-SD custom node. ``medusa_*`` workflows are for Medusa and
``stx_*`` workflows are for Strix and Krackan. Each workflow has a note with the
matching ``run.py`` command.

Wire the nodes as **Load GenAI-SD NPU Pipeline**, then **GenAI-SD NPU Sampler**, then
**Save Image**. In the loader, ``model_id`` and ``mode`` are the same as
``run.py --model_id`` and ``-C``, so a ``model_id`` that works with ``run.py`` works
here.

The **GenAI-SD LoRA** node adds LoRA files to the loaded pipeline. Put the LoRA files in
``<ComfyUI>\models\loras``. Two Medusa example workflows use LoRA: ``medusa_sdxl_base_lora``
and ``medusa_z_image_turbo_lora``.

The NPU Monitor node shows live NPU utilization and memory on the canvas. Its
**Release** button frees the NPU models that the GenAI-SD loader holds. The next run
loads them again.
