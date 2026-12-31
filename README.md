# Omni Server

Omni Server runs AI models on your own Windows PC: chat, pictures, speech, video and translation in one program.

**This is the place to report problems and suggest features. The source code is not public, so you won't find it here.**

<p dir="rtl">هنا تبلّغ عن المشكلات وتقترح المزايا، ويمكنك الكتابة بالعربية. الكود المصدري للبرنامج غير منشور.</p>

[Report a problem](https://github.com/Alihkhawaher/omni-server/issues/new?template=problem.yml) ·
[Suggest a feature](https://github.com/Alihkhawaher/omni-server/issues/new?template=feature.yml) ·
[See what others wrote](https://github.com/Alihkhawaher/omni-server/issues?q=is%3Aissue)

## Download

The first release is out: [download Omni Server from technlov.com](https://technlov.com/applications/omni-server?lang=en).
[What's new](https://technlov.com/applications/omni-server/whats-new?lang=en) lists the changes of each version.

## What it does

- **Chat** with a model on your PC, in a web page of its own. Your chats are still there after a restart, and a long chat goes on: its older part is summarized.
- **Your files:** pictures, recordings, long texts and PDFs, also scanned ones and Arabic ones. In Chrome or Edge on the same PC, it can also read and change the files in a folder you choose, and you can undo the changes.
- **Web search:** the model can search the web and read pages. It can also search the earlier part of the same chat, and split a task into smaller ones.
- **Pictures:** makes and changes them
- **Video:** makes short clips from words or from a picture, or a new clip that follows the movement of one you attach. Following a clip needs a video model of its own.
- **Speech:** reads text aloud in English, Arabic and Gulf Arabic, and turns speech into text
- **Translation** between 11 languages from the start: English, Arabic, Spanish, French, German, Portuguese, Russian, Chinese, Hindi, Japanese and Turkish. The languages of your Windows come with them, where the translator knows them.
- **Other programs** can use it too, through interfaces in the style of OpenAI's and Anthropic's. We tried it with Claude Code and OpenCode.

What works on your PC depends on its graphics card and memory.

## What it needs

- Windows 10, 64-bit. We haven't tested it on Windows 11 yet.
- For more than small models: an NVIDIA graphics card, GTX 10 series, GTX 16 series or RTX, with its usual driver, version 551.61 or newer
- An internet connection: at its first start it downloads files for voice, video and translation by itself, under 1 GB.
- Room on the drive for the models. They are not included: you choose them in the program, and it downloads them from their publishers.

You don't have to install Python or CUDA.

**Without such a card,** small chat models, translation, speech to text and reading aloud run on the processor.
We tried this on one PC, with its cards hidden from the program.

**With more than one card,** the main one is the card with the most memory. You can choose another.

## Known limits

- When the chat model fills your only graphics card, videos and the larger picture models can't run beside it: they stop with an error after 2 minutes. A smaller chat model leaves room for them. A small picture model works all the same: it then uses the processor and takes longer.
- We haven't tried these in real use yet: opening the page from a second device, and installing the page as an app.
- The Wan video model keeps a very dark start picture dark.
- The MiniMax-H3 video model is switched off in this version: we have not tried our code for it with the real model yet.
- Windows may warn about an unknown publisher when you open the installer. Click *More info*, then *Run anyway*.

## Report or suggest

1. Look through the [issues](https://github.com/Alihkhawaher/omni-server/issues?q=is%3Aissue) first. If yours is there, add what is different for you.
2. If not, [report a problem](https://github.com/Alihkhawaher/omni-server/issues/new?template=problem.yml) or
   [suggest a feature](https://github.com/Alihkhawaher/omni-server/issues/new?template=feature.yml). You need a GitHub account. English and Arabic are both fine.
   For a problem we need your version: in Omni Server, open Settings, then About.

Everybody can read an issue. Please don't post chats, keys, passwords or private files.

No GitHub account, or something that isn't for everybody? [Write to Technlov](https://technlov.com/contact).

## Your data

Private: it is your own server. Your chats and files are never sent to us, and there are no analytics. Web search works from the start: when the model looks something up, only what it looks up (search words or page address) goes to the search service (Exa). You can turn it off.

When it starts, and once a day while it is open, the launcher asks technlov.com whether there is a new version. It sends only its version number; like any request on the internet, it comes with your internet address. It only tells you: it never downloads or installs a new version by itself, and you can turn the check off.

## Security

Please report a security problem in private: [how to do that](SECURITY.md).

## License

Free for personal use, schools, charities, other non-profits, freelancers and one-person companies (under
100,000 SAR in yearly revenue, about US$26,600). Any other business needs a license: [contact Technlov](https://technlov.com/contact).

The full text is in [LICENSE.txt](LICENSE.txt). Each model has its own license from its publisher.

---

Made by [Technlov](https://technlov.com). Our coding agent Arbor has places of its own:
[Arbor for Windows](https://github.com/Alihkhawaher/arbor-app) and [Arbor for VS Code](https://github.com/Alihkhawaher/Arbor).
