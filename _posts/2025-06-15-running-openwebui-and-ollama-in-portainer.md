---
title: "Running Open WebUI + Ollama in Portainer"
date: "2025-06-15T08:00:00.000Z"
description: "Want your own internal ChatGPT? Learn how I ran Open WebUI bundled with Ollama in Portainer to chat with large language models at home."
tags: ai
image: /assets/images/2025-running-openwebui-and-ollama-in-portainer/stack-terminal.png
image_alt: "Running Open WebUI + Ollama in Portainer: Your own internal ChatGPT, one stack away. A terminal showing the docker run command for the open-webui:ollama image, with a chat bubble reading Hello from my GPU!"
takeaways:
  - "The `ghcr.io/open-webui/open-webui:ollama` image bundles Open WebUI and Ollama, so one `docker run` command gets you a private, ChatGPT-style chat site."
  - "In Portainer, deploy the same setup as a **Stack** using the docker-compose equivalent. `runtime: nvidia` plus `NVIDIA_VISIBLE_DEVICES=all` stands in for `--gpus=all`."
  - "The bundle ships with no models. Pull one (such as `mistral-small`) from **Admin Panel** > **Settings** > **Models** before you can chat."
howto:
  name: "Run Open WebUI + Ollama in Portainer"
  description: "Deploy the bundled Open WebUI + Ollama image as a Portainer stack, then pull a model so you can chat with an LLM at home."
  tools:
    - Portainer
    - Docker
    - NVIDIA GPU
  steps:
    - name: "Log into Portainer"
      text: "Log into your Portainer server."
    - name: "Add a stack"
      text: "Go to **Stacks** > **+ Add Stack** and give the stack a name."
    - name: "Paste the compose file"
      text: "Paste the docker-compose YAML for the `ghcr.io/open-webui/open-webui:ollama` image into the editor, including `runtime: nvidia` and `NVIDIA_VISIBLE_DEVICES=all` for GPU access."
    - name: "Deploy the stack"
      text: "Select **Deploy the stack**."
    - name: "Create the admin account"
      text: "Open Open WebUI (for example, http://localhost:3000) and create the first account. This becomes the admin account."
    - name: "Open the model settings"
      text: "Select your profile icon, then **Admin Panel** > **Settings** > **Models**, and select the **Manage Models** download icon."
    - name: "Pull a model"
      text: "Under **Pull a model from Ollama.com**, enter a model tag such as `mistral-small` and select the download button."
    - name: "Start chatting"
      text: "Start a new chat, select the model, and prompt it."
---

Recently, my husband decided to explore running [Portainer](https://portainer.io) to learn about containers. Since we're both on container adventures at the moment, we're both working with containers on Portainer.

For me, I wanted to set up something like an internal ChatGPT. I am aware of [Ollama](https://ollama.com/) for large-language models (LLMs). However, I wasn't sure about the web UI component. After some searching, I found [Open WebUI](https://www.openwebui.com/).

This morning, I loaded OpenWebUI + Ollama in Portainer, and I want to share my adventures.

## How Do You Run Open WebUI + Ollama with One Command?

I was reading through Open WebUI and found the [Open WebUI Bundled with Ollama](https://docs.openwebui.com/#open-webui-bundled-with-ollama). When I see them bundled, that means that I most likely will have little configuration on my part! This is the  command that let me run both of these together with minimal work on my part:

```docker
docker run -d -p 3000:8080 --gpus=all -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama
```

Let's talk about what's going on:

- `docker run` - starting a Docker container
- `-d` - detached mode
- `-p 3000:8080` - maps port 8080 in the container to port 3000 on the host machine. This lets you access the Open WebUI site at http://localhost:3000, which calls to port 8080 on the container.
- `--gpus=all` - makes all available GPUs accessible to the container. We need this because Ollama, which runs the models in this bundled image, uses the GPUs to accelerate LLM inferencing.
- `-v ollama:/root/.ollama` - creates a volume named `ollama`. The container's `/root/.ollama` is how to access the mounted `ollama` volume.
- `-v open-webui:/app/backend/data` - creates a volume named `open-webui`. This container's `/app/backend/data` is how to access the mounted `open-webui` volume.
- `--name open-webui` - the name for this Docker container
- `--restart always` - the restart policy. If the container exits for any reason, Docker will automatically restart it.
- `ghcr.io/open-webui/open-webui:ollama` - this is the image name.

I run this locally, as I have a laptop that was spec-ed out to run AI and ML loads. At the time I bought this machine a few years ago, I was working on my data bootcamp that did address some AI and ML things. So I have a GPU setup that works well for this.

## How Do You Run It in Portainer?

Learning Portainer has been quite an adventure, since I already spend a lot of time in Docker Desktop locally. Where we might use docker-compose, they call that feature **Stacks**.

This is the docker-compose equivalent of the `docker run` command from above:

```yaml
version: '3.8'

services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:ollama
    container_name: open-webui
    ports:
      - "3000:8080"
    volumes:
      - ollama:/root/.ollama
      - open-webui:/app/backend/data
    restart: always
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all

volumes:
  ollama:
  open-webui:
```

**Note**: _This compose file uses `version: '3.8'`, which was relevant when I wrote this post in June 2025. It's outdated for newer readers: current versions of Docker Compose treat the top-level `version` field as obsolete and ignore it, so you can leave that line out._

Note that the equivalent to `--gpus=all` involves 2 things:

- `runtime: nvidia`
- the environment variable `NVIDIA_VISIBLE_DEVICES=all`

This is how I deployed Open WebUI + Ollama in Portainer:

1. Log into Portainer.
2. Go to **Stacks** > **+ Add Stack**.
3. Name the stack.
4. Paste the above YML in the editor.
5. Select **Deploy the stack**.

And now I have Open WebUI + Ollama running locally!  But wait... this isn't enough.

## How Do You Add Models to Open WebUI?

By default, Open WebUI + Ollama does not have any bundles installed. So you'll need to get your own models. They make this easy!

1. Log into your Open WebUI setup. If I'm running locally, it's at http://localhost:3000.
2. For the first time running this, create a new account by providing your name, email address, and a password. **This is the admin account for your Open WebUI site.**
3. Once you get to the main page, in the upper right corner, select your profile icon, then **Admin Panel**.
4. Select the **Settings** section.
5. Select the **Models** section.
6. On the **Models** page, to the right of the heading, select the download icon for **Manage Models**.
7. In the **Manage Models** dialog, in the section under **Pull a model from Ollama.com**, enter a model tag. For example, you may want a small model like `mistral-small`. Put the model tag in the text, then click the download button to the right of it.
    ![Manage models]({{ site.baseurl }}/assets/images/running-openwebui-and-ollama-in-portainer/manage-models.png)
8. Once you have a model installed, then you can select a model and prompt it for answers.
    ![New chat in Open WebUI with mistral-small selected for the model.]({{ site.baseurl }}/assets/images/running-openwebui-and-ollama-in-portainer/select-a-model.png)

## Conclusion

In this blog post, I was able to run Open WebUI + Ollama both locally in Docker with the `docker run` command and on our Portainer server. I added at least 1 model so that I could throw a prompt at it.

Now that these are set up, I am going to review some of the prompt engineering courses over at [DeepLearning.ai](https://deeplearning.ai)!