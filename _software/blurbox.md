---
layout: page
title: blurbox
description: Hide faces, number plates and personal data in a video, found for you by AI.
importance: 4
category: maintained
github: https://github.com/raffaelemancuso/blurbox
github_stars: raffaelemancuso/blurbox
---

Hide faces, number plates and personal data in a video. An AI model finds them and adds an area for each, or you draw the areas yourself. Each area is covered with a blur, pixelation or a black box, all the time or only while its subject is on screen.

The AI can run on your own PC with [Ollama](https://ollama.com/), so the video never leaves it, or be any cloud model with an OpenAI-compatible API. Ready-made programs for Windows and Linux; a GUI around [ffmpeg](https://ffmpeg.org/), and a command line to process a whole folder of videos from a script.

<div class="sw-links">
  <a class="sw-btn" href="https://github.com/raffaelemancuso/blurbox/releases/latest"><i class="fa-solid fa-download"></i> Download</a>
  <a class="sw-btn" href="https://github.com/raffaelemancuso/blurbox"><i class="fa-brands fa-github"></i> GitHub</a>
  <a class="sw-btn" href="https://pypi.org/project/blurbox/"><i class="fa-brands fa-python"></i> PyPI</a>
</div>

<style>
  .sw-links { display: flex; flex-wrap: wrap; gap: 0.6rem; margin-top: 1.5rem; }
  .sw-btn { display: inline-flex; align-items: center; gap: 0.5rem; padding: 0.45rem 1.1rem; border: 1px solid var(--global-theme-color); border-radius: 999px; color: var(--global-theme-color) !important; font-weight: 500; text-decoration: none !important; transition: background-color 0.15s, color 0.15s; }
  .sw-btn:hover { background-color: var(--global-theme-color); color: var(--global-bg-color) !important; }
</style>
