# Midjournal

Code for **Midjournal**, a speculative design artifact built in June 2023 at TIDD/PUC-SP (course *Seminário sobre Inovação em Sistemas*, taught by Diogo Cortiz).

A Telegram chatbot receives a photo, asks Midjourney to describe it (`/describe`), generates a new image from the first description (`/imagine`), upscales the first image of the grid (U1) and sends it back to the user together with the description.

📄 **Technical report:** Terra, K., & Sabino, B. (2023, revised 2026). *Midjournal: a speculative design exercise on generative AI and everyday photographs.* [[link to the report](https://kterra.github.io/static/files/midjournal-report-en.pdf)]
Versão em português incluída no mesmo registro.

## How it works

| File | Role |
| --- | --- |
| `src/midjournal-bot.py` | Telegram bot (python-telegram-bot): receives photos, replies with the generated image and its description |
| `src/imageHandler.py` | Talks to Midjourney inside a private Discord server: upload, `/describe`, `/imagine`, U1 upscale, polling for results |

Fixed choices in the code: the first of the four descriptions and the first of the four images are always kept. The text cleanup removes non-ASCII characters, so accented letters are lost.

## Important: research use only

In 2023 Midjourney offered no API and only accepted commands from Discord user accounts. This code therefore automates a **user account**, which violates Discord's and Midjourney's terms of service and can lead to account termination. It was used once, with one account, on a private server, for research. The report discusses this in its Limitations and ethical issues section.

The repository is kept as a record of the work. It is not maintained, and we do not recommend running it. To reproduce the idea, use an image generator that offers an official API.

## Authors

Kizzy Terra and Bruno Sabino
TIDD/PUC-SP
