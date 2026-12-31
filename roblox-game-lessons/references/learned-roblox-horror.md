# Learned: Roblox horror (Dec 24 2026)
**[Doc]** official Roblox. **[Dev]** the maker speaking. **[Report]** journalist, wiki or guide. **[Ours]** our suggestion, untested. Scare studies are in `Ads Research and Plan.md`.

## Tension
1. **Pressure must fall as well as rise.** *Alien: Isolation* measures menace from nearness and sight, not attacks, and pulls the alien back when it peaks. [[Report of a developer talk](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)] → After an Olm pass, send it away. It may not return until the player has made progress.
2. **The hunter can be steered near you, but must find you fairly.** Same source. → Always click before danger. Never spawn the Olm in view or behind a finished squeeze.
3. **Don't make monsters harder because someone died.** They can't tell what went wrong. Same source. → Unlock new behaviour by room or chapter.
4. **Noise needs a price and a cover.** *A Quiet Place* gives surfaces different loudness, shows the risk on a meter, and lets water or wind hide noise. [[Dev](https://gamingbolt.com/a-quiet-place-the-road-ahead-interview-story-stealth-inspirations-and-more/amp)] → Later, a rushing current can hide pickaxe hits.
5. **Useful tools should cost safety.** *Amnesia: The Bunker* makes even reloading audible, and players visibly relax in its safe room. [[Dev](https://www.superjumpmagazine.com/the-making-of-amnesia-the-bunker)] → Loud pickaxe; air pockets are always safe.
6. **Too dark annoys instead of scares.** From the maker of *Short Creepy Stories*, who also tests on an old Android phone. [[Dev](https://devforum.roblox.com/t/creator-spotlight-kharborykt-the-mind-behind-short-creepy-stories/3237927)] → The next handhold is always readable.
7. **Tight spaces:** low ceilings, no windows, narrower and narrower, no other route. [[Dev, Still Wakes the Deep](https://blog.playstation.com/?p=393337)] → Narrow in steps, then open wide. One squeeze idea per chapter.

## Teaching
8. **Introduce safely, build skill, twist, then prove it.** Nintendo's Hayashida. [[Report](https://www.nintendolife.com/news/2012/04/super_mario_3d_land_director_shares_level_design_inspirations)] → Every chapter's new thing gets these four beats.
9. **Show, don't explain.** Light, arrows and timed hints beat text. [[Doc](https://create.roblox.com/docs/production/game-design/onboarding-techniques)] → Give the breath meter a safe practice; add a hint only if the player stalls.
10. **Death should teach.** *Pressure* gives a document about what killed you. [[Report](https://urbanshade.org/wiki/Pressure)] → One line naming the real cause.

## Examples
| Game | New thing and how it's taught | Combined later | Quiet |
|---|---|---|---|
| DOORS | Warning first: flicker and rumble means hide. Its page says to use each death as a lesson. [[page](https://www.roblox.com/games/6516141723)] | Door 50: a blind, sound-led monster **plus** a code puzzle [[Report](https://www.thegamer.com/roblox-doors-walkthrough-level-50-guide/)]. "Hide" punishes staying hidden [[Report](https://games.gg/roblox/guides/doors-roblox-monsters-how-to-survive-hotel-entities/)] | Rooms between attacks; lengths not found |
| Pressure | Lights flicker, then roar and shake | Variants break the learned rule: one is a false alarm, one arrives from the front [[Report](https://urbanshade.org/wiki/Angler)] | Not timed |
| The Mimic | Chapters change place and task, such as underwater or a ship battle [[Report](https://bloxodes.com/wiki/the-mimic/chapters)] | Boss endings | Not found |
| Horror Stories | Chores, then search, fuses, no-peeking count, hold breath, chase [[Report](https://www.treyexgaming.com/horror-stories-the-hob-walkthrough/)] | Final chase | Ordinary chores come first |

**Rival alert:** GOOF (27,283 playing, Dec 24) shows "IT CAN HEAR YOU" and a microphone on its [page](https://www.roblox.com/games/115294138309655). Sound alone won't set us apart. Cave, breath and squeezes can.

## How makers started
- **The Mimic:** a joke for friends; advice is to start and learn by making. [[Report of an interview](https://namu.moe/w/MUCDICH)]
- **99 Nights:** a one-week jam idea, built in about three months; low part counts for phones; watch testers who don't know they're watched. [[Dev](https://devforum.roblox.com/t/creator-spotlight-the-story-behind-99-nights-in-the-forest/4036940)]
- **Dandy's World:** a smaller game first, then patience and player feedback. [[Dev](https://devforum.roblox.com/t/creator-spotlight-how-qwelver-dreamed-up-dandy%E2%80%99s-world/3639226)]
Winners' stories, not proof.

## Example: chapter 2, the pickaxe **[Ours, times are guesses]**
| Time | Beat |
|---|---|
| 0:00 | Calm swim. A cracked wall, not explained |
| 0:40 | Air pocket. Pickaxe beside weak rock: safe practice |
| 1:20 | Second wall. Hits echo; one click far away |
| 1:50 | **Quiet, about 35 s.** Only silt and a dimming lamp |
| 2:25 | Third wall and the Olm: hit, stop, hold breath |
| 3:10 | Air pocket, release |
| 3:50 | **Longest quiet, about 45 s,** in a narrowing tunnel |
| 4:35 | **Peak:** break the last wall inside the squeeze while it listens |
| 5:15 | Huge cavern, silence. White eyes open far off: the next threat |

The story sheet puts Milk Eyes and the pickaxe in the same chapter. That is two new things. John should choose.

## Glitch checklist
- [ ] **Bodies:** avatars can reach 8 × 10 × 4 studs. [[Doc](https://create.roblox.com/docs/avatar/character-bodies/specifications)] Try the "Consistent Gameplay" preset: same height, same collision box. [[Doc](https://create.roblox.com/docs/studio/avatar-settings)] Then check visible limbs and accessories.
- [ ] **Squeezes:** terrain is built from 4-stud blocks [[Doc](https://create.roblox.com/docs/parts/terrain)], so use simple invisible walls for exact gaps [Ours]. View collision shapes in Studio; they differ from the visible mesh. [[Doc](https://create.roblox.com/docs/workspace/collisions)]
- [ ] **Camera:** anything closer than 0.1 to 0.5 studs isn't drawn, depending on device. [[Doc](https://create.roblox.com/docs/reference/engine/classes/Camera)] Keep rock and monster faces further away.
- [ ] **See-through monster:** check part transparency, the texture's alpha mode ([Doc](https://create.roblox.com/docs/art/modeling/surface-appearance)), inward-facing or one-sided surfaces ([Doc](https://create.roblox.com/docs/reference/engine/classes/MeshPart)), and camera inside the body. Check every intro angle, frame by frame.
- [ ] **Animation:** idle = Idle, swim = Movement, grabs = Action. Equal priorities blend together. [[Doc](https://create.roblox.com/docs/reference/engine/enums/AnimationPriority)] Preload key clips; stop them on death and reset.
- [ ] **Streaming:** request the area before a teleport or retry (likely, not guaranteed to arrive). Test at loading edges, not just spawn. [[Doc](https://create.roblox.com/docs/workspace/streaming/techniques)]
- [ ] **Phones:** few shadow-casting lights, short ranges, little layered transparency. [[Doc](https://create.roblox.com/docs/performance-optimization/improve)] Shadows switch off below quality level 4, so scares can't depend on them. Test on a real phone.

## Not verified
- Exact seconds between new things in any Roblox hit. YouTube blocked automated viewing, so nothing was timed.
- DOORS door-by-door order; guides disagree and its main wiki refused access.
- DOORS and Pressure makers' own advice: podcasts exist, no transcript found.
- Whether any lesson raises DEAD LINE's retention. No game was played.
- Most pages were read through a summarizer; Roblox docs directly.
- Before building a chapter: one page with a tension line, retold by fresh readers, then build the scariest room first in plain shapes. Dress it only after it's tense.
- Count how many NEW rules a chapter teaches. The first use of each is practice with no penalty.

## John, Dec 25: "you need dialogue, not people reading you the instructions"
Also: more interactive components; after chapter 1 it's "very boring, less interactive components and no plot".
- Dialogue means two sides. The player answers (two short replies or silence), and the character reacts and remembers. Characters also talk to each other. Tapes and monologues are not dialogue: at most two short tapes per chapter.
- No character explains a rule or a button. Show it in the world first.
- **John, Dec 25: "every 30 seconds there should be something."** Something new at least every 30 seconds, in every chapter: an action, choice, reply, scare, find or story turn. Mix the kinds. Log event times in the real run; any gap over 30 s is BAD. Swimming and holding a key don't count. The same job three times is boring.
- Turn the monster's rule into a tool the player uses (throw a lit lamp so Milk Eyes chases it).
- Every chapter needs a want, a choice, and a turn. Later chapters must have more to do than chapter 1, not less.
- Missed because: we checked that rooms worked (fps, bites, no clipping) and never timed how long the player has nothing to decide. Check: write a timeline and mark every new action.
- **John, Dec 25: "extensive plot and plot explanation, people should easily understand the plot and be engaged the whole time."** Big story, plain telling. One clear want per chapter, said early. Key facts are said, seen and used. One new person at a time. A notebook and a short "last time" help people catch up. Explain through dialogue and events, never a lecture. Test: three fresh viewers can say who you are, what you want and what just happened.
- **John, Dec 25: "let's work on the plot and planning first before building the game."** For story games: full plot, scene list, dialogue, timeline and component list come first, John critiques them, and building starts only after John says the plan is good. Rooms built before the story had to be redone.
- **DEAD LINE ending, John's choice Dec 25: B, two endings.** Cut the rope (you and Mara escape, it rises) or leave someone behind to hold it (it stays down). Locked. The rest of the plot still needs John's critique.

## Dec 25: John on the full plot
John: "like where did hale come from? make this all scary as well like u gotta make eveyrthign clear and logical so viewr underastnf and is attentive to story"
- Every main character needs a plain origin the player SEES: who they were, how they got here, what happened to them. If John has to ask, the player will too.
- Each chapter answers one question out loud and opens one new one.
- Each chapter needs one big scare that comes from the story, not only from a monster.
- When I hand over a plot, tell the backstory in time order first, then the chapters.
- John, same talk: "you need ot find more secrets underneeth the minds or tunnels". Every chapter hides a secret deeper down that is scary AND explains one thing about the story.
- John, same talk: "as you go deeper show more componenets od the mines as well and more lore addm ore monsters as well like in certan air opeings u can wlak on lane and explore the caves as well maybe these monsters were artifially made and tortured". So: each chapter shows a new, deeper layer of the mine; dry places you WALK through and explore; more monsters; monsters have a sad origin, and each monster's rule comes from what was done to it.
- John, same talk: "have objectives where they have to eplxore muktliple portiokns of the cae ofind a key". Give chapters a clear objective with several areas to explore for a key or its parts. I had cut the tag hunt as slow: exploring itself is wanted. Make each area different, with its own danger and piece of lore.
- John on "something wakes up": "wdtym somehting wakes up im so fonsued". Never call the main monster "something" or "it" when explaining the plot. Give it a name, say what it looks like and what it wants in the first lines. Mystery belongs in the game, not in the pitch, and the game must also show it plainly by the end.
- John: "there hsouod be charcters mabe an old miner". Players need characters they MEET face to face, not only voices, tapes and notes. Also: "like lke be cocise w urs eotr telling" = tell the story short.
- John: "that you cna chat to to dunerstand", "u dont need it all from narrator it sholdbe", "shod be form cut scnees". Story comes from characters you can TALK to and from CUTSCENES you watch, not from one voice telling it. Tapes and radio are extras.
- John: "who is hte main ontagonist wtfi s w this ol man". The villain's name was confusing: "the Old Man" sounds like a person, next to an old miner (Pete) and Hale. A monster's name must say what it is, and no two characters may share a word or idea in their names.
- **JOHN'S OWN STORY for DEAD LINE (Dec 25, overrides the dock opening):** "and why they go down in hte ind? the old man at the top in hte hut told you thers treasure at the end of the game h monster i controllig that old man; tthe sotyr is you and maya car get stuck on the rode it breakds down near this hut this old man takes care of ur car and rlles you fokk tale ab it andu andd maya are esistant but u get a callf orm maya said she went down (it the nagler that called u down) and she is ost as u go down u relaize reminaence of how htis mosnter is made and the lore ab it". Car breaks down near a hut, old man helps and tells a folk tale about treasure, a call from the friend (she) saying she's lost below, really the Angler; at the end the Angler controls the old man; on the way down you find out how it was made.
- Lesson: the REASON to go down must be simple and human in the first two minutes. Ask John for their own story idea early instead of building on ours.
- John: "ok and whats the enidng shouod be staisfying ending kind of integrate cut scnces, npcs you can tlka to , have differnt compoentns in ech chater to not rpeetive w differnet mechanics, but simple ne oujgh for viewer to understand and worldbuilding". Rules: a satisfying ending that pays off the main people; per chapter ONE new main mechanic, one place, one person to talk to, one cutscene, one piece of the world's story. Simple beats many.
- John: "have cut scenes in begginign" and "if needed use forge ui to help makemodels u need hel w". Open the game with a cutscene (no jump scare). Models may be made with Forge, within the existing budget.
- Mistake: I named our villain "the Angler", which is a famous monster in Pressure (Roblox, underwater). Before naming a game, monster or character, check it against the biggest games in the same genre.
- Five fresh testers: first danger within 60 to 90 seconds; two chapters in a row must not share the same task shape; quiet lines get lost with friends talking, so show them too; every named character needs an ending; the rules of the villain must be said once, short.
- "Losing your voice" does nothing while friends use voice chat. Test every idea against 2 to 4 friends shouting.
- John: "why dos it start our in a floded tunel if ur in the car". Start the story where the story starts, as the main character. No opening as somebody else, no jump in time: it confuses at once. Get the early scare from inside the real first scene.
- John: "use forge ui to make characters, redo those" and "everything". The people you talk to (Hale, Maya) get real Forge models, not bodies made from simple parts. Don't save credits on the faces the player looks at the most. Make one, see it move in the scene, then buy the next. The ceiling still counts until John names a new one.
- John, again: "again i want u to refer to other horro games for naimatoinn". Before animating any character or monster, look at real footage of how other horror games do that exact moment (link, timestamp, what moves, how long), write down the numbers we take from it, and only then animate. Afterwards compare our clip with the reference side by side. Page: ~/Downloads/Roblox Game HQ/DEAD LINE Animation references.md
- John: "did you look at my reference games?" and "copy the animation". When John names a game, look at its footage yourself, match its movement as closely as we can (poses, timing, hands), and show our clip next to theirs. Our own models and animation files, their feel. Boxy hands fail next to THE BLEAK: smooth rounded gloves, thick sleeves, fingers half curled.
- John: "make characters more real, analyze more story mode Roblox games". People in the story get real human proportions, a real face and living eyes, not block bodies. Study story games (not only monster games) before designing anybody the player talks to.
- John: "should be more modern", "I don't like how everything is old", "redo all models but based off of the other games". The default look is present day and modern (concrete, panels, strip light, screens), at the level of the popular games John names. No wooden huts, oil lamps and top hats by default. Show free concept pictures of the LOOK and get a yes before anybody builds or buys models.
- John, final on hands: "hands should be character models own". First-person hands are ALWAYS the player's own avatar's hands and arms, even when the avatar is a monster. Only the animation style comes from other games. Don't replace something John already decided because a reference looks nicer.
- John after seeing near-photoreal concept pictures: "use real roblox avatars". People in the story = real Roblox R15 avatars with catalogue clothes and moving faces. Not Forge sculptures, not block people from parts. "More real" for John means better avatars and acting, not photorealism.
- John: "use Roblox character created using item shop". Story characters are dressed from the Roblox item shop like a real player's avatar. Show 2 or 3 full outfits side by side and let John point.
- John: "instead of making items etc use item shop". Ready-made first: item shop for anything worn, free Creator Store models for props (strip every script, test in an empty place, note the ID). Make or buy only what doesn't exist: the monster, the rope, the animation.
- John: "first one is best", "pick most favorited models". Choosing from the item shop or Creator Store: sort by favorites, take the top one that fits, don't ask John to choose between many. Popularity is their test of quality. Still skip logos, stolen game assets and anything with scripts that can't be removed.
- John: "take irl people". Item shop avatars should look like people from real life: human proportions, natural faces, everyday clothes. Filter for that first, then sort by favorites. Never the likeness of a particular real person.
- CORRECTION, John: "not like life people, character sets". Story characters = complete Roblox marketplace character sets (bundles), most favorited first. The earlier "real-life people" line was my misreading. With a very short or garbled message, show two or three pictures at once instead of building a long theory on it.
- John: "make the format of these characters the same, don't have one with a human-shaped head and the other square". All people in the story share one body and head style. Base: Roblox's own free sets "Woman" (239) and "Man" (238), the most favorited of all.
- John: storytelling parts (old legends, backstory) = animated film made on Higgsfield with Seedance 2.6, not shadows built from parts. Roblox video upload costs 2,000 Robux and needs an ID-verified account; try a picture flipbook first.
- John: no voices in Seedance clips for the game. The game plays the ElevenLabs lines itself, over the film.
- John: "give it reference photos". Every Seedance clip for the game gets reference pictures first: place, characters, monster, then the start frame made from them.
- John: the story film is 2D (bodies and animation), but with real movement: whole arms, legs and heads move, never stiff cut-outs sliding around.
- John: "humming portion makes no sense". Every action needs a reason inside the story and a result you can see (drop a glow stick, something pulls it away). No rhythm button just to fill a gap.
- John: "make him not grab the rope right away but notice it". Characters notice, look, hesitate, then act. Never straight to the action.
- John: "don't reveal the monster, make it still anonymous". In early chapters and in legends the main monster is never shown, only what it does: lamps go out, the rope jerks, mist moves.
- John didn't understand "can't stand the sun". Lore lines must be clear the first time you hear them; a clue that only pays off later has to make sense now too. John's own version of Hale's story: a maze, people stray, people are lured, but there is treasure, my dad saw it.
- John: a character teaches the controls, with a reason inside the story (Hale studied the mine, is too old to go down, guides you over the radio you took from the table). "Logic check everything" after every story change, with a fresh reader, before showing it as finished.
- Logic check lessons: a warning must not give the trick away ("a voice they know" right before the fake call); one radio can't talk to itself; nobody chats under water after learning bubbles kill; a hatch can't shut on a thick rope without a notch; don't add a creepy detail (Maya smiling like Hale) that points to a wrong answer.
- John after a preview made of still pictures: "make the animation roblox characters, don't use images but walking moving characters as if this is part of the Roblox game". Cutscenes look like the game itself: Roblox avatars, 3D, moving. Don't show John a slideshow in place of a video. One long Seedance prompt with several shots keeps the characters the same.
- John's order for videos: make the frame pictures first, send them to John, then put them into Seedance.
- John: legends look like a folk tale told in shadows, but the shadows have Roblox bodies and Roblox movement. And: delete old drafts when a new version replaces them (to the Trash).
- John on the 24 s story film: "make it a little faster so people don't lose attention", "integrate and match pacing with talking in game". Cut films to the voice: shorten pauses, every picture change lands on a line, no scene waits after the line is over.
- John on the teal shadow film: background gold, "like an old timey folk lore". Legends = shadow puppets in front of candlelit gold parchment. Critique before showing: figures at least a quarter of the frame high, something moves every second, no scene uses the same picture twice.
- John saw the gold parchment version and chose the teal shadow film after all: "I think the last version was better, stick with that", "teal". DEAD LINE's legends stay dark teal shadows with Roblox bodies. Keep the version before when trying a new look, so John can go back.
- Car check that needs no Studio: work out where the top and bottom of every tilted part land. In DEAD LINE's car the windshield leaned forward and the steering wheel faced the floor, both a wrong sign. Compare with the pillars and the steering column.
- John, Dec 25: "dont ask me to appraove". While building: decide and do it, then report. ElevenLabs lines for the chapter being built run on the plan John already pays for, with a cap and one take each, no question first. Ask only for real money or Robux, uploading or publishing, accounts, and permanent deletion. Bundle such questions into one, never one after another.
- Monster check without Studio: take the path and tunnel width from the code, add the monster's furthest elbow and foot, and compare at every step, also where the tunnel gets narrow BEHIND the player, next to bodies, and when the player does nothing. DEAD LINE's pale one went through rock in the gap, through an idle player and through the diver, all found on paper.
- Before calling a chapter written, check three things in the code: what happens if the player presses Reset, whether gear you put on disappears from where it lay, and what the player can press after the last title. DEAD LINE chapter 1 had all three missing.
- John, Dec 25: "keep going, stop worrying about the charger". Never hold a test or a playthrough back for power, and don't mention the charger again unless the Mac is about to die mid-run. When he asks to see the playthrough, run and record it at once.
- John: the lobby before each chapter was good, KEEP it. Every chapter starts from that lobby. Don't replace it with a direct start.
- John, car scene: better car model (a real ready-made one, or our own), a real road, more realistic, in the style of the games they gave us (THE BLEAK, They remember you), better animation and effects. Judge it against those games before showing it. Plain block stand-ins are never shown as finished.
- Cloning a player's character right after spawning also clones the ForceField: a blue bubble and red stars stay on the copy forever. Remove it from every clone. Also look at real stills of the FIRST run before polishing: numbers said "60 fps, no errors" while the road was black, the poster blank and rain fell inside the car.
- John: "redesign the opening portion in animation, really put effort" + "you can use Forge for the road". The opening is made of designed shots (a waiting camera, a wide, a close one on the people, into your eyes), not one camera flying down.
- John: "not video, I wanna play". When they ask to see the game, they mean a playable build opened in Studio, not a recording. Give one clearly named file, opened and ready to press Play.

## Dec 25, evening: first run of the SUV scene (found by looking at the stills, not by the log)
- Player avatars can wear huge items. Any scene in a tight space (car, tunnel, cage) must be tested with a big-accessory avatar; hide what sticks out, on the copy only.
- Before a camera shot is final, check that nothing (post, leaves) stands between the camera and its subject.
- A light without shadows shines through the car body: keep its range shorter than the distance to the seats.
- When a model is swapped, every test limit that was measured on the old model has to be measured again.
- "0 errors, 60 fps" says nothing about the picture. Look at the stills before passing a scene.
- John, Dec 25: "no need for missing poster", "just keep building the game". The missing poster is CUT from chapter 1; don't bring it back, and don't let one prop hold up the build.
- A test log can say "FPS 60, errors so far 0" while the game crashed at the start and shows a black screen for minutes. Every test must stop with FAILED when the first scene hasn't begun after 15 s, and must count errors caught by pcall.
- Before building a monster from simple shapes, look at the models we already paid for (~/dead-line/models). The Olm fits narrow tunnels and the "pale one" story for free. Egg and ball shapes can't make a scary face; draw a quick preview outside Studio before spending a test run.
- Lua: a function that returns several values must be in brackets when it's the last argument, S.play(..., (frame(s))), or the extra values land in the next parameters.
- When a new body replaces an old one, make sure the wall and camera checks still see it (invisible probe parts).
- Scenes that pass alone can fail when they start from the lobby: EditableMesh/EditableImage memory is shared by the whole game. Always run the final tests lobby to lobby, load only what is on screen, free it before the next scene, and print BAD when a Create call returns nil.

## John, Dec 25, ~20:00, after seeing chapter 1
- "when u leave maya she shouldn't already be going down, it should be after u come back": before someone disappears, the last look must show them safe and staying. No hint of leaving (edge of the hatch, hand on the rope) before the player is away. The disappearance is found on return.
- Parked cars: use the SAME good model in other colours, not covered or built shapes. General: background things must be as good as the main thing, reuse the good model.
- Outside of the station: John wants Forge used where built shapes look weird. Check buildings from outside too, not only the rooms.
- "have the monsters swim": under water a monster never stands or walks. Legs folded back, the whole body drives it, it glides.
- "only give lantern to main character after he decides to go down, u get an air tank and a radio and a lantern": the player's gear comes as a reward for the decision, not earlier. Hale has the only light before that.
- "monsters look so bad when they approach u so motionless, they should not look at u, they should float/swim by and u have to be quiet, slowly": a monster never stands still in view and never stares. It's blind, swims its own way past the player, body and tail take their time. The tension comes from the PLAYER having to move slowly and quietly. My earlier idea (stops beside you and stares) was wrong.
- "check animation during the playthrough, make sure all animation and logic makes sense, during the first part before moving on to the second": judge motion from video or dense frames, never from stills seconds apart.
- "make chapter 2-5 longer, like 20 min gameplay each, with a lot of rooms, mini quests, cutscenes": later chapters are explorable places with loops, 4 to 6 different mini quests with a story reason and 3 to 4 cutscenes, about 20 minutes on a first play.
- Team setup John wants: one agent per chapter, each with specialists (story/logic, environment, mini interactions, animation and cutscenes), each with its own skills. Outside Roblox skill pack: ~/roblox-skills-download (read by path, not installed; its setup step would rewrite CLAUDE.md).
- Models by task: opus for 3D, animation, level design, story reasoning; sonnet for high-volume checks (logs, lines, continuity).
- "make each chapter more interactive, more stuff to do, so it's not the same thing each time": every chapter gets its own main kind of play, taken from research into what is popular now, no main interaction twice.
- Chapter 2, John's design: a maze, a map that only shows what you've explored, tasks to get the key, and the player's first speargun.
- Check that a file is still in force (first lines) before sending agents to it: I had pointed them to two old story files.
- Gear ladder from John: ch 2 pickaxe (mining) and first speargun, ch 3 more shooting, then ch 4 and 5 ours to design, each a step up. "not every chapter is the same".
- John wants one final big reviewer that checks everything constantly. Nothing reaches John without passing it.
- **2026-12-25, John: "we have to explain how did maya go missing???"** Every disappearance needs a full why, shown to the player: what the person saw, what they believed, and why that was believable at that moment. Ours had a hole (Maya saw you go outside, so why look for you below?). Rule: for every character decision ask "what did THEY know right then?"; plant the reason early (old shaft warning), give bits per chapter, show the whole thing once in a cutscene.
- **2026-12-25, John: "have all agenrts running".** Nobody sits idle. When an agent finishes, give it the next useful job in the same turn (review the next piece, check the fix, research the next question).
- **2026-12-25, John: "i feel like 3 is too little ... ur pick" (monsters).** A 5-chapter game needs clearly more monsters: about two per 20-minute chapter, each with ONE own rule, own look and own way to beat it. Use finished models we already own first (the Ram was lying around unused). When John says "ur pick": decide, start, report.
- **2026-12-25, John: "have another if some parts r too blocky ... in depth vfx animate it".** Blocky parts get their own specialist: go through every still, list what looks like boxes, replace the ones seen longest and closest first (smooth mesh, rounded build or Forge). Effects are not decoration at the end: every key moment gets one with build-up, peak and fade.
- **2026-12-25 20:19, John: "work on it all night i ehosuld approve anothign".** Overnight: no questions at all. Decide, build, check, log. Things that still need John's own yes (uploads to Roblox, publishing, spending) are simply left out of the night's work and stand in one line of the morning report.
- **2026-12-25, own mistake: test run at 15 fps.** Studio throttles itself to 15 fps when another window covers it, and then shadows vanish and hands look flat orange. Never judge light or animation from a run under 40 fps; never use Chrome over Studio while a test runs.
- **2026-12-25, own test: player locked after the first monster.** Rewriting a scene dropped the line that gives control back. After every rewrite check: each lock (swim, camera, buttons) has its unlock on every way out, and a watchdog frees a player who pushes for 6 s without moving.
- **2026-12-25, measured (DON'T KEEP THEM WAITING trailer vs our stills): dark is not black.** Target per playable picture: under 30 % nearly black (<8 of 255), middle value 15 to 40, brightest 1 % above 180. Every light has a visible lamp; what you need lies in a pool of light; dark shapes in front of slightly lighter fog; a room you come back to has different light. Measure stills instead of guessing.
- **2026-12-25, reviewer on our mine:** whoever does the right thing must be rewarded (hold your breath = no bubble), or the first meeting teaches the wrong rule. Loudness counts real speed, never a pressed key. Show the monster whole ONCE, then only parts. A lamp that goes out needs a visible cause. A key picture (two lights) stays at least 1 s.
- **2026-12-25, John: "caopy last elevator down graphics on roblox".** The graphics reference for DEAD LINE is now the Roblox game Last Elevator Down: match its light, colours, fog, materials and picture grade in every chapter, measured from real gameplay footage. Newest reference wins over DON'T KEEP THEM WAITING where they differ. Own models only, never take its files.
- **2026-12-25, John corrects the reference:** the game is https://www.roblox.com/games/96449885095939/Last-Elevator-Down (group Elevator Town, not the one by NZY Games). "but i anwa tnimation esp walkgin style like that": from this reference the ANIMATION counts most, especially how characters WALK, then the look. When a name matches several games, compare all of them before settling, and judge movement from moving footage, never from store pictures (they are drawn art).
- **2026-12-25, John: "our gma ehsould be just as high qualty as that", "give this to dsig agents to go back and redeisgn chaoter s as achapter are wokring".** A new quality reference goes to ALL chapters' design and animation agents at once, as one shared file, while building goes on. File: ~/dead-line-next/chapters/shared/REFERENCE_LED.md.
- **2026-12-25, John: "wth buldig basic shi".** Basic never ships. Chapter teams build the working layer (rooms, quests, saves) and design/animation agents raise look and movement on top AT THE SAME TIME; keep build(room) and dress(room) separate so the look can be swapped. Review every plan for "ordinary, seen a hundred times".
- **2026-12-25, own mistake:** the new station outside poked jagged pieces into the room; my filter only removed triangles lying completely inside, and the test robot found nothing. A shell around a room: sample points on every triangle, push to the outer face, 0 left inside, rays through door and window. A clean log isn't a clean picture: always look at the stills.
- **2026-12-25, John: "make the agame more scaryu as well".** Good looks and a clean log aren't fear. Every chapter needs a scare table (what the player believes, what's wrong, sound, consequence): one big scare per 4 to 5 min, a small wrong thing every 30 to 45 s, silence before it, less monster but closer. File: ~/dead-line-next/chapters/shared/SCARIER.md.
- **2026-12-25, my mistake: I called chapter 1's file ready after ONE clean run with a player who did everything right.** The second run (player breathes out near the monster) put the monster into the rock for 71 pictures and too close to the face. Rule: a file for John is only "clean" after a good, a loud/silent and a wrong player. Every reaction of a monster (heard you, turns, comes closer) needs its own check against walls and distance, not only its normal path.

## Running many agents at night (Dec 26, 2026)
- About 25 agents at once used up the 5-hour limit in the evening and everything stood still for 4 hours (23:38 to 3:40), with John's play file unfinished. **Next time:** the thing John will open in the morning gets finished first, with few agents beside it. Wake specialists only for the next concrete piece. Have every agent leave its files in a state that runs.
- A test reader has to get exactly what a player sees. Giving someone only the replacement cards tested nothing.
- **The claws in DEAD LINE's first-person view are John's OWN avatar's hands (third time this was called wrong, Dec 26).** Before ordering a rebuild of something that has been in the game for a while, search this brain and ask the builder why it looks that way. Only the GRIP may be changed (rope in the palm, handle in the fist), tested on John's avatar and on a classic one.
- **Stutter in a scene (Dec 26, drive at the start):** single frames of ~100 ms came from 24 copies of a 5,076-triangle mesh with bones, moved every frame. 900 triangles without bones = smooth. Average fps (58-60) hid it: always read the WORST frame, and compare with / without the suspect before fixing. Moving copies: under 1,000 triangles, no bones.
- **Always look at pictures of the LOW run too (Dec 26):** the log was clean, but the monster was a grey ball-joint doll, because the film's memory stayed reserved. The game can switch to Low by itself, so Low is something John can see.
- **"Plays to the end" isn't "people can play it" (Dec 26):** chapters 2 and 3 passed every robot check, but had no objective on screen, no key shown for holding your breath (stuck for ever), help only within 24 studs, and only 8.5-12 min on the perfect route instead of 20. Before a chapter counts as playable: four clumsy players (reads nothing / late / explorer / presses everything), an objective line always there, every ability shows its key at first use, help at 20 / 45 / 90 s from any distance, nothing longer than 30 s without an event.
