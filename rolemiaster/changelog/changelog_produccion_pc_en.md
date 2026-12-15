****************************************************************************************************
15/12/2026 06:25 - RolemIAster: from Qwen 3.5 to the community's Qwen 3.8 - Beta_v064
****************************************************************************************************
- What's New (EN):
  Since the last update, I’ve **completely overhauled the RolemIAster engine** and made **hundreds of small changes**. It’s one thing for a scene to sound good; it’s another for the game to do what it just described. That’s where I’ve focused most of my work.
  
  To find the bugs, **I sat several cutting-edge AI models down to play**. They made decisions, got into trouble, and left me with plenty to work on. Seeing exactly where a playthrough went wrong let me get to the root of bugs that couldn’t be fixed by changing a few lines.
  
  - 🎲 **From Qwen 3.5 to the community’s Qwen 3.8.** I’ve updated the model that runs local games. The 2B, 4B, and 9B sizes are still available.
  - **An adventure that fails to start won’t be left half-created.** The game keeps responding while it prepares the opening scene. If it can’t start the adventure, it won’t leave behind a partially created game.
  - **If loading fails, you can pick up where you left off.** If you try to open another game and something goes wrong, the one you had open will still be there.
  - **You can cancel the AI’s response time** without closing the game.
  - **The character sheet keeps the skill allocation.** I’ve also fixed cases where a spare implant was counted as if you had it installed.
  - **If a deal doesn’t go through, you won’t be charged.** Purchases, repairs, and implants should no longer leave you out of money and without what you agreed to when a transaction fails.
  - **The narration won’t magically move your character sheet.** If the game master sends your character somewhere that doesn’t exist, the game rejects the move.

****************************************************************************************************
10/05/2026 02:24 - Long Playtests: Actions Linked to Real Mechanics - Beta_v063
****************************************************************************************************
- What's New (EN):
  - **🧩 Actions with More Realistic Consequences**
    - I have fixed cases where the adventure narrative stated you used a skill, item, implant, or resource, but the sheet did not always accurately reflect what happened.
    - From now on, it should be clearer when an action consumes stamina, ammunition, or consumables, when it affects an enemy, and when a character gains progress based on what they just did.
  - **🛒 More Reliable Commerce and Services**
    - Buying, installing implants, using consumables, and dealing with vendors should feel more consistent.
    - If a scene indicates a service is available, the game should respond better with useful options and fewer moments of "okay, so where do I press now?".
  - **🌍 Fantasy and Cyberpunk with Clearer Identities**
    - I have reduced rare blends between settings. Medieval worlds should speak more like medieval worlds, and cyberpunk worlds should rely more on technology, implants, urban services, and equipment specific to their style.
    - This primarily affects shops, scenes, resources, and environmental details.
  - **🎲 More Pleasant Game Start**
    - The screen between creating a character and starting the story should no longer display huge blocks of internal information.
    - It now resembles a role-playing loading screen, changes based on the setting, and can show brief manual tips while preparing the first scene.
    - It can also prepare a context-related image without making you wait longer: if it arrives in time, it appears; if not, the game starts anyway.
  - **🛡️ Defeat and Unconsciousness Better Resolved**
    - I have corrected what happens when reaching 0 HP depending on the difficulty.
    - In easy and normal modes, the character falls unconscious and the story continues with a contextual time jump. In hard mode, if resistance fails, the game shows a contextual death and a clear screen to accept and return to selection.
    - This prevents the adventure from continuing as if nothing happened when the character is already on the ground. It is fine for a defeat to hurt; it is not fine for the game to ignore it.
  - **🧩 Sessions with More Memory**
    - When loading a game or advancing several turns, the game should continue better from where you last saw on screen.
    - It should also better remember the true intent of your decisions, reducing responses that seem to go backward or interpret an option too generically.
  - **✂️ More Comfortable Narration to Read**
    - I have adjusted exploration responses so they do not turn into huge walls of text again.
    - Narration can remain rich, but it should breathe better between paragraphs and be more pleasant to read during long sessions.
  - **🧼 Fewer Strange Remnants on Screen**
    - I have cleaned up cases where tags, strange formats, duplicate options, or text that should not reach the player could appear.
    - Generally, the interface should show more adventure and fewer seams.
  - **🔧 More Stability in Long Sessions**
    - I have reviewed prolonged sessions involving character creation, commerce, implants, combat, consumables, ammunition, game loading, and continuity.
    - The goal of this block is clear: fewer interruptions, fewer inconsistencies, and more of a sense that what you do in the story has weight within the game.

****************************************************************************************************
27/04/2026 18:22 - More Consistent Shared Worlds, Onboarding, and Combat - Beta_v062
****************************************************************************************************
- What's New (EN):
  - **🌍 Much More Sensible Shared Worlds**
    - I've improved continuity when multiple characters share the same world. The game now reuses valid locations better, leaving less room for inventing "the same zone, but with a different name and hat."
    - I've also corrected location information in the selector and character sheet, so each character shows their real location, not one borrowed from their neighbor.
  - **👥 More Consistent NPCs and Less Prone to Splitting**
    - I've reinforced the logic so that an existing NPC reappears as themselves when appropriate, instead of reinventing themselves with a new name, face, or a card pulled from the mist.
    - Furthermore, an enmity triggered by one character should no longer magically contaminate all others. If Kaelen gets angry with you, the idea is that they get angry with you... not with the entire human race.
  - **🎬 Smoother Starting Scenes and Exploration with Less Weirdness**
    - I've fixed several cases where the narration implied someone was in front of you, but the system didn't support it underneath. There are now fewer ghost vendors, fewer evaporated interlocutors, and fewer scenes that feel like a low-budget experimental play.
    - I've also reduced instances where the AI inserted gifts, stock, or narrative items where they didn't belong, especially during arrivals and initial scenes.
  - **⚔️ Combat and Decisions with Fewer Stumbles**
    - I've reinforced continuity between exploration and combat so that entering a fight depends better on actually present NPCs and not narrative smoke.
    - I've also fixed several stalls where the scene remained active, but the interface fell into poor or generic decisions. Less "Continue" for the sake of it, more options with real intent.
  - **🧬 More Reliable Character Creation and Settings**
    - Random character creation is now more stable and better respects the biographical format the game expects.
    - I've adjusted several inconsistencies in setting and resources so that cyberpunk, fantasy, and their derivatives don't blend as if a medieval tavern and a clandestine operating room had decided to rent the same space.

****************************************************************************************************
23/04/2026 03:01 - Gameplay Fixes - Beta_v061
****************************************************************************************************
- What's New (EN):
  - **📖 Better-Paced Exploration**
    - I've stopped exploration turns from dragging in rules from other points in the game. This cuts down on inflated responses, weird repetitions, and scenes that used to feel determined to take one more lap when everything had already been said.
    - I've also refined the tone so that the narration still has substance, but without writing a novel for every interaction.
  - **🎯 Buttons More Consistent with What's Happening**
    - I've fixed several cases where the AI left the interface scrambling for generic buttons.
    - The game now does a better job of reclaiming those paths and turning them into actual decisions, so there should be fewer "It's all very pretty, but where on earth do I click?" moments.
  - **🦾 Cyberpunk Sounds and Works Like Cyberpunk Again**
    - I've fixed the mix of settings that could sneak in medieval elements when creating characters in cyberpunk worlds.
    - I've also fixed Humanity so that it's calculated and displayed correctly again, even in worlds with their own lore. If a character has implants, the game should no longer treat them as if their biggest problem is running out of mana.
  - **💰 More Reliable Trading**
    - I've made it so that a merchant narrated as such is once again correctly recognized as a seller by the system, preventing absurd blockages when opening a shop.
    - Additionally, when selling items to a generic merchant, the price is now correct again, and not an offer that invites you to sheath your sword and leave in silence.
  - **🎬 More Consistent Game Starts**
    - I've reinforced the consistency of initial scenes when the game presents someone physically in front of the character, to reduce cases where the narration implied a clear presence but the system didn't adequately support it underneath.

