# 📢 Developer Message (Early Access)

Welcome to RolemIAster!

Before you dive into your next great adventure, I’d like to borrow a minute to tell you a few things. I promise to be brief… although, as a role-playing game developer, you know that side quests have a tendency to get complicated. 🎲

RolemIAster is still in **Early Access**.

Behind this project, it’s still just me, accompanied by my keyboard, a concerning amount of coffee, and an artificial intelligence that sometimes seems to have plans of its own for world domination.

The game has evolved enormously since its earliest versions. Many of its mechanics have been revised, others rebuilt from the ground up, and a few sent straight to the graveyard of bad ideas.

There’s still work to do, but every update brings us closer to the game I’ve always wanted to build—and that so many of you have helped me shape.

---

# 🚀 WELCOME TO QWEN 3.8! A NEW BRAIN, A NEW ENGINE, AND LOTS OF TIGHTENED BOLTS

## 🧠 A smarter game master

I’ve updated local AI generation to **Qwen 3.8**, taking another leap forward from the previous Qwen 3.5 generation.

But simply changing the model and expecting everything to work better would be far too easy. And, unfortunately for my sleeping hours, that’s not how this works.

I’ve also reviewed how the game communicates with the AI, how it relays the rules, how it interprets its responses, and how it checks that what it’s saying makes sense within the game.

The goal is to make our game master more capable when it comes to:

- 📖 Maintaining narrative consistency and remembering past events.
- 🌍 Respecting each world’s setting, unique features, and rules.
- 🎭 Portraying characters and developing more natural situations.
- ⚔️ Correctly applying combat mechanics, skills, and spells.
- 🎒 Managing inventories, equipment, items, and the economy.
- 🎲 Respecting your decisions without taking control of your character.

In short, it should focus on running the adventure instead of reinventing the rulebook whenever it feels like it.

## ⚙️ AI engine overhaul

I’ve also updated the technological core that allows the AI to run directly on your computer.

This update brings improvements to the inference engine, memory management, context processing, and response generation.

Key changes include:

- **An update to the llama.cpp core** and its local execution components.
- **Better use of available graphics memory (VRAM).**
- **Optimized processing of the instructions** received by the AI.
- **Improved context window management**—that is, the amount of information the AI can handle at once.
- **Speculative generation (MTP)** in compatible configurations, a technology that predicts and verifies several parts of a response to speed up generation.
- **Better safeguards against incomplete responses**, while also preventing the engine from unnecessarily discarding responses it could have generated.

One of my main goals is still to reduce waiting times, especially for those of you with graphics cards that have less memory.

Because, let’s be honest: it’s one thing for your character to wait three days for the blacksmith to finish their sword, and quite another for you to have to do the same. 🔨

## 📚 Less paperwork for the game master, more adventure for you

One of RolemIAster’s biggest challenges is making a relatively small AI capable of managing the complexity of a complete role-playing game.

It’s not enough to ask it to write a nice story. It has to understand the world, the characters, their relationships, the rules, the inventory, the consequences of your actions, and a whole lot more.

That’s why I’ve devoted a considerable amount of work to reviewing the game’s internal instructions, removing contradictions, and improving how responsibilities are divided between the AI and the game engine itself.

**The philosophy is simple: let the AI handle creativity, and let the engine handle what it can calculate and verify more accurately.**

The fewer chances we give the AI to get mechanical details wrong, the more it can focus on what really matters to us: creating a great adventure.

---

# 🖥️ Which AI model should I use?

RolemIAster offers different local model sizes to suit your system’s capabilities.

- **🟢 Qwen 3.8 — 2B:** The lightest option. It prioritizes low resource usage and speed, at the cost of reduced reasoning and comprehension capabilities.
- **🟡 Qwen 3.8 — 4B:** A middle-ground option for those seeking a balance between performance and quality.
- **🔵 Qwen 3.8 — 9B:** The recommended option if your hardware can handle it. It offers greater ability to interpret complex situations, follow instructions, and develop the narrative.

**The biggest model isn’t always the best choice for your system.**

If you select a model that exceeds your graphics card’s capabilities, some of the work will have to be handled using other system resources, which can significantly increase response times.

A smaller model running smoothly can provide a much more enjoyable experience than a large one struggling to keep up.

## ⚠️ Important hardware information

### 🏠 Local mode — No per-query costs and greater privacy

The AI runs on your own computer.

Performance will depend primarily on your graphics card, available VRAM, the selected model, and the amount of context it needs to process.

The requirements listed on the Steam store page remain the recommended reference. However, the engine improvements and availability of smaller models are intended to make the game more accessible on less powerful systems.

RolemIAster supports several acceleration technologies:

- **NVIDIA:** CUDA acceleration.
- **AMD and Intel:** Vulkan acceleration on compatible configurations.

Not all optimization technologies are available on every graphics card, and they don’t all deliver the same results.

Also keep in mind that other open programs may be using graphics memory that the game needs to run properly.

### ☁️ Cloud mode — External artificial intelligence

If you’d rather use external AI services such as Google Gemini, OpenAI, DeepSeek, Groq, or OpenRouter, you can configure them directly from the game’s AI settings panel.

**All AI configuration options are now unlocked for every player!** There’s no longer any need to use special commands or launch parameters.

In this mode, AI processing takes place on the provider’s servers, significantly reducing local hardware requirements.

You’ll need an Internet connection and the relevant credentials. Some providers may charge fees or impose usage limits depending on the service you subscribe to.

---

# 🤖 A small dose of reality

No matter how much our game master has improved, it’s still an artificial intelligence.

And, in the case of local execution, we’re talking about relatively small models that have to run on a home computer—not in a data center with enough graphics cards to heat an entire city.

If even the Silicon Valley giants, with their enormous infrastructure, still struggle to tell reality from a particularly convincing hallucination, imagine the challenge of getting a home model to run an entire role-playing campaign.

It can make mistakes, misinterpret a situation, forget a detail, or make questionable narrative choices.

My job is not only to improve its performance, but also to build a system that reduces these errors, detects them when possible, and prevents them from ruining your adventure.

**The goal isn’t for AI to write a predetermined story for you, but to be able to build a story with you.**

That freedom is precisely what makes RolemIAster special—and, at the same time, what makes it such a devilishly complicated project to develop.

---

# ❤️ Managing expectations and satisfaction guarantee

If you’ve made it this far expecting a fully finished, bug-free AAA blockbuster, we’re not there yet.

RolemIAster is an independent, experimental project that’s constantly evolving. Some of its technologies advance so quickly that yesterday’s revolutionary solution can become an archaeological relic today.

If you feel the game is still too rough around the edges for you, or that your system isn’t delivering the experience you expected, I’ll completely understand if you request a refund in accordance with Steam’s refund policy.

I’ll be happy to welcome you back when the game is more polished—and, of course, for you to pay the $40 or $60 it could cost when it’s finished. 😉

The current price is my way of thanking those of you who chose to trust this project from its earliest stages.

To everyone still here, sending bug reports, sharing your adventures, suggesting improvements, and putting up with our virtual game master’s occasional existential crises:

**THANK YOU.**

Many of the improvements you enjoy today exist precisely because one of you took the time to explain what wasn’t working or how it could work better.

**RolemIAster is being built with you in mind, not behind your backs.**

And now, let’s stop talking about graphics cards, language models, and all that other technological sorcery.

There are worlds to explore, dungeons to loot, and terrible decisions to make with absolutely unpredictable consequences.

*May the dice be in your favor, and may your game master not decide to improvise a dragon in the middle of the tavern!* 🐉🎲

<!-- source_hash: 81929ee5 -->