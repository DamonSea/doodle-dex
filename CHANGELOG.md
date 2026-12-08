# Changelog

Every version of Doodle Dex, newest first. Versions before 1.0 were played and tested along the way and were never released on their own.

## v1.0 - Demo release (Dec 7, 2026)

  - First public release, playable on GitHub Pages
  - The Dex counts only the five creatures you can find in the demo. The rest show up as "Coming in the full game" cards
  - A thank-you screen appears once you have caught every demo creature, found your house key and roasted marshmallows with Penny. It shows your stats and teases what's coming next
  - The shopkeeper's mission board says when you've finished every job in the demo
  - Version tag next to the title
  - Removed leftover code from older minigames (Feeding Frenzy, the meter versions of the dance and slobber moves)

## v59 - Run from the dance-off on controller (Nov 23, 2026)

  - FIX: in Boogie's dance-off, Circle is also the RIGHT arrow (Square /
    Cross / Triangle / Circle = left / down / up / right), so tapping it
    could never run away. Now HOLD Circle for half a second to run away;
    tapping it still hits right-arrow notes
  - The dance-off's hint line shows the controller layout and "Hold Circle
    to run away" when a controller is connected

## v58 - Sticker Book controller cursor (Nov 23, 2026)

  - With a controller connected, the Sticker Book gets an on-screen cursor
    (a yellow pointer that turns into a grabbing hand over stickers)
  - Left stick moves it (analog with a little acceleration, so small pushes
    are precise and full pushes are fast); D-pad nudges it slowly. Moving
    near the bottom edge scrolls down to your sticker tray
  - Cross works like a mouse click: click a creature in the tray to add its
    sticker, click a tool button, click empty page to deselect. Hold Cross
    on a sticker to drag it around
  - Right stick: smoothly spin (left/right) and resize (up/down) the
    selected sticker
  - Shortcuts: L1 / R1 rotate in steps, L2 / R2 smaller / bigger,
    Triangle flip, Square bring to front, Circle back to exploring
  - Controller help for the book shows under the tool buttons

## v57 - Squanch's Snack Attack (Nov 23, 2026)

  - Squanch's minigame is now SNACK ATTACK (replaces Feeding Frenzy): food
    rains from the sky and you steer Squanch left and right under it
  - Good food fills his belly, and catches in a row build a combo that fills
    it faster. Junk (sock, rock, soap, shoe, broccoli) gets spat out with a
    "PTOOEY!", knocks 12 off his belly and makes him grumpy (he shakes)
  - Rare GOLDEN PIZZA: a big boost
  - Food falls faster and more often as time runs down, and later some of it
    zig-zags. Fill his belly in 30 seconds
  - Squanch leans into his movement and squashes on every chomp; little
    "+7" / "BLEH! -12" pops and a combo counter show how you're doing
  - Win: food coma and the worn-out catch (no junk eaten = perfect run).
    Lose: a massive burp and he waddles off
  - Controls: left stick (analog, so you can creep or dash) or D-pad,
    arrow keys / A-D, or drag your finger / mouse on the screen. Circle runs
  - Controller rumble on chomps (light) and junk (heavy)

## v56 - Planthony's Bush Shuffle (Nov 22, 2026)

  - Planthony now has his own minigame before you can catch him (like
    Boogie's dance-off): BUSH SHUFFLE, a prankster's shell game
  - He pops up from a bush, dives back in, and the bushes swap places
    (arcing past each other, one in front, one behind). Then pick the bush
    he's hiding in
  - 3 rounds: 3 bushes / 4 swaps, then 4 bushes / 7 faster swaps, then 5
    bushes / 10 swaps. In the last round he pulls a prank: a fake leaf
    sprouts on the WRONG bush to throw you off
  - Right pick: he pops out ("Hey! No fair!"). Wrong pick: leaves fly out of
    an empty bush and he pops up from the real one, laughing
  - Win 2 of 3 rounds and he's too dizzy to run (worn-out catch; 3 of 3
    counts as a perfect run). Lose 2 and he slips away into the hedges
  - Leaf tracker at the bottom: green = found, grey = missed
  - Controls: D-pad / stick or arrow keys to move the yellow arrow, Cross /
    Space / Enter to pick, or just tap a bush. Circle runs away
  - Shiny Planthonies keep their shiny colours in the minigame
  - His move card is now "Bush Shuffle" (shown the first time you meet him)

## v55 - Controller shop fix (Nov 22, 2026)

  - FIX (controller): pressing Cross a few times to leave the shop could walk
    you straight back in ("Welcome back! What'll it be?"), because you were
    still facing the shopkeeper and the extra press talked to him again.
    Now leaving the shop turns you away from the stand, and Cross waits a
    moment after any menu or dialogue closes before it interacts on the map
  - Menus highlight a button automatically when they open, so the first
    Cross press always does something (no more "first press just moves the
    highlight"). In the shop it prefers a finished quest note, then the
    shopkeeper's prompt buttons
  - When a press brings up a new prompt in the shopkeeper's bubble (Claim
    reward, What's next?), the highlight jumps to it
  - Boogie's picture on the quest note is bigger (he's tall and was getting
    squished into a small square)

## v54 - PS5 controller support (Nov 22, 2026)

  - Works with a PS5 DualSense (Bluetooth or USB) or any standard gamepad in
    Chrome, Edge or Safari. Press a button once it's paired and the game
    says "Controller connected!"
  - Map: left stick / D-pad walks. Cross talks to / reads / opens / sits on
    whatever you're facing (and stands you up). Square casts and reels the
    fishing rod (Cross reels too). Moving cancels a cast
  - Dialogue: Cross advances; choices get a yellow highlight you move with
    the D-pad
  - Menus (shop, Collection, Sticker Book buttons, pop-ups, evolution):
    D-pad / stick moves a yellow highlight (hold to scroll quickly), Cross
    selects, Circle goes back
  - L1 / R1 switch between Explore, Collection and Sticker Book. Options mutes
  - Encounters: Cross skips the intro and throws; Circle runs away
  - Minigames: Dance-off uses the D-pad or the face buttons (Square / Cross /
    Triangle / Circle = left / down / up / right). Puddle Chase uses the stick
    or D-pad. Feeding Frenzy: left/right picks a flying food (it gets a
    yellow glow and a marker), Cross tosses it to Squanch
  - Cross also closes the KEY / STICK ACQUIRED reveals and junk catches
  - Rumble (where the browser supports it): fishing bites, encounters
    starting, catches, PLOPs in the Puddle Chase, and item reveals
  - When a controller is connected, the on-screen help shows the controller
    buttons (drawn icons) instead of keyboard tips
  - Note: dragging stickers around the Sticker Book still needs mouse/touch

## v53 - Roasting stick + pond backdrop (Nov 17, 2026)

  ROASTING STICK
  - The first Planthony you catch shakes a twig loose: after the GOTCHA the
    orb wobbles, then "STICK ACQUIRED! A perfect roasting stick. Go toast
    marshmallows with Penny!" over golden rays (same style as the key)
  - With the stick, sitting on the campfire log roasts your own marshmallow
    next to Penny's: it toasts white -> golden, then you eat it
    ("Perfectly golden! Nom."). About 1 in 4 catch fire: FWOOSH, Penny
    yells "Blow on it!", it smokes, and you eat it anyway ("...Extra crispy.
    Crunch."). Then a fresh one
  - Penny reacts the first time ("Ooh! Is that a twig from a Planthony?")
    and before you have one she hints that Planthonies have twigs in their
    leafy hair
  - Roasting Stick shows with your items
  - Penny's hints are now a checklist: she gives the first useful one you
    haven't heard yet
  POND BACKDROP
  - Encounters from the pond (Dribble) have their own scene: a big lily pad
    for him to lounge on, a pond with drifting shine and a ripple ring,
    floating pads and a pink lotus, reeds on the far shore, and cattails
    swaying in the foreground
  - The key reveal now shares the new "item acquired" moment

## v52 - A cozier home, inside and out (Nov 17, 2026)

  OUTSIDE
  - Shingled roof in scalloped rows with cream trim and a lit round attic
    window; brick chimney with a stone cap
  - Log-cabin walls with highlighted logs and log ends stacked at the corners,
    on a stone foundation
  - Windows with pink curtains, warm light and flower boxes
  - Covered porch over the door (on posts), an autumn leaf wreath, a little
    round door window, steps, bushes either side
  - A lantern by the door that flickers, and warm light spilling onto the grass
  INSIDE
  - A stone fireplace on the back wall with animated flames, embers and a
    warm glow across the floor; mantel with candles and a framed photo of two
    sticky notes (you and Penny)
  - A green armchair with a knitted throw. You can sit in it!
  - Mochi the cat, curled up asleep on the rug, breathing, ear twitching,
    z's floating up (walk into her: "Purrrr...")
  - A pendulum wall clock, a nightstand with a glowing lamp, a ceiling beam
    with twinkling string lights
  - Soft shadows along the walls and under the furniture, so the room has depth
  - The fireplace crackles now and then along with the clock's tick

## v51 - Penny at the campfire (Nov 17, 2026)

  - New NPC: Penny, a pink sticky note with a red bow, sits on the log across
    the campfire, feet swinging, toasting a marshmallow on a stick (it goes
    golden, she pulls it back, repeat). A "..." bubble floats over her when
    she has something new to say
  - Sit on the other log and she starts chatting; you can also walk into her
    (or tap her). She has her own voice and portrait in the dialogue box, and
    her mouth moves while she talks
  - What she says: an intro the first time, then the most useful hint for
    where you are (mailbox -> shop -> catching -> Boogie -> fishing for the
    key), each once. After you get your house key, she mentions your
    grandpa's chest: its key "fell from the sky"
  - After that, campfire talk on rotation: marshmallows vs. sticky notes,
    "do you ever wonder who drew us?", a shooting star that yelled
    "Captain's log!", Squanch eating the bag, a very short ghost story,
    Planthony's bush prank, and more

## v50 - Smooth sitting (Nov 17, 2026)

  - Sitting down is animated: you hop up onto the log in a little arc,
    squash as you land, then settle in with your feet swinging
  - Standing up hops you back down to where you were (the shadow fades in
    and out along the way)

## v49 - Log seats + signpost moved (Nov 17, 2026)

  - Sit on the log seats by the campfire: walk into a log (or tap it) and you
    perch on top, facing the fire, gently breathing with your feet swinging.
    Move in any direction (or tap) to hop back up
  - The arrow signpost moved from the shop screen to the home screen, next to
    the path, pointing east: "EAST to the Shopkeeper's Stand."

## v48 - Smoother Puddle Chase + PLOP (Nov 17, 2026)

  - No more creatures crossing: the chase is now pure river crossings (logs
    and lily pads) separated by grass strips
  - Smoother:
      the camera glides after you instead of snapping a row every hop
      logs and lily pads wrap around the edges seamlessly (no popping in)
      a tap during a hop is remembered and done the moment you land
      hops ease in/out with a stretch in the air, a squash on landing,
      and a shadow underneath
  - Falling in: you sink into the water, a big "PLOP!" pops up, droplets
    spray out and rings spread, the board gives a little shake, then you're
    back on the grass. Dribble's landings make little splashes too
  - Rebalanced for an all-river course: slightly gentler late-game current
    and denser logs/pads. Tested with bots: perfect reflexes win every time
    in ~20s; human-speed reactions win about 3 in 5 in ~30s

## v47 - Cozy house interior (Nov 17, 2026)

  - With your house key, walk into the cabin's front door (or tap it) to go
    inside. Walk out over the doormat to leave
  - The room: wood plank floor, striped wallpaper with wood paneling, two
    windows with pink curtains and warm light pooling in, a patchwork-quilt
    bed, a desk (sticky notes, pencil cup, lamp) with a spinny chair, a
    bookshelf, two houseplants, a big red rug, and two paintings: a sunny
    landscape and a portrait of Boogie (drawn from your art)
  - A padlocked wooden chest: "It's locked tight, and that keyhole is a funny
    shape..." (for a future quest)
  - Walk into (or tap) anything for a little line about it
  - Indoors: no wind, butterflies or cloud shadows; a soft clock tick instead,
    plus a door sound going in and out
  - Tapping doors, signs and furniture now walks you up to them

## v46 - Fishing + the house key (Nov 17, 2026)

  - FISHING. Stand at the water's edge and tap the Fishing Rod button (or press
    F / Space). Your character swings the rod and casts; the red-and-white
    bobber arcs out and lands with a plip
  - Waiting: the bobber bobs, with little fake-out nibbles. When it's a real
    bite the bobber gets yanked under, "!" pops up and the button turns into a
    pulsing red REEL IN! You've got about a second: tap the button or anywhere
    on the map (or Space). Too early = nothing; too slow = it got away.
    Walking cancels the cast
  - Tap anywhere on the pond to walk to the nearest shore and cast there
  - Ripples are now fishing hot spots: cast near one for a much faster bite.
    (Walking into a ripple no longer starts an encounter. Dribble only comes
    from fishing now)
  - What you reel in: a Dribble (the full cinematic encounter + Puddle Chase)
    or junk. Junk shows a card that starts as a shaking silhouette with a big
    claim, then reveals the truth with a sad trombone:
      tin can, old boot, soggy sock, "legendary Seaweed Monster", rubber duck
    Sometimes there's an orb stuck inside (+1)
  - KEY ACQUIRED: your first Dribble catch is guaranteed, and after the
    GOTCHA, the orb rattles, HURK!, and your house key shoots out over golden
    rays with a fanfare: "KEY ACQUIRED! Your house key! Dribble must have
    swallowed it." (Tap to continue)
  - House Key shows next to your rod; the cabin door now opens with it
    (inside is coming soon)
  - New hand-drawn icons: tin can, seaweed, rubber duck
  - New sounds: cast, nibble, tug, reel, hurk, fanfare, wah-wah

## v45 - "Catch a Boogie" mission (Nov 17, 2026)

  - Mission 2 (the Fishing Rod one) is now "Catch a Boogie. Bring your dancing
    shoes!" and the note shows Boogie's art. Only a Boogie counts
  - Already have a Boogie? When he posts it (or the next time you visit the
    stand), the shopkeeper does a double take: "Wait a second... you ALREADY
    caught a Boogie?! Well, I'll be." and hands over the rod right away
  - Old saves partway through v40's "catch 3 creatures" start the new mission
    fresh (or get the surprise if they own a Boogie)
  - Board hint shortened to "Tap the note to hear the request."

## v44 - Less text in encounters (Nov 17, 2026)

  - Encounters show one line of text instead of three boxes
  - The yellow move box (e.g. "Bounce House: ...") only appears the first
    time you meet each creature; after that the creature just does its thing
  - The grey "Tap Throw while the needle is in the green" tip disappears
    after your first 3 throws
  - Worn-out catch after a minigame: just "Perfect run! Squanch is worn out.
    Throw!" (no extra box)

## v43 - Key fix, habitats, pond ripples (Nov 17, 2026)

  - FIX: buying the gate key on a return visit (after saying "Not yet") hit an
    error that left the offer stuck on screen, so every tap charged you again.
    The key can now only be bought once, and choice buttons only fire once
  - The shop screen has no more tall grass: the fenced field is just meadow
    now, and the gate leads south to Pond Meadow, so you have to reach the
    "Adventure Begins!" moment before you can catch anything
  - Habitats for the current area:
      Pond Meadow tall grass -> Squanch, Planthony, Boogie only
      Pond Meadow pond       -> Dribble only
  - Pond ripples: rings spread on the water near the shore (with Dribble's
    eyes peeking up now and then). Walk into a ripple, or tap it, and Dribble
    splashes out. New "plip" sound
  - Snacks only get used up in a habitat where their creature lives
  - Shopkeeper's tutorial, sign, fence and area text updated to match

## v42 - Cinematic encounters (Nov 17, 2026)

  - Into battle: "!" alert, double white flicker, then black comic stripes
    sweep across the screen and open onto the arena
  - Intro: letterbox bars, the creature rushes in as a black silhouette with
    speed lines, then a flash + camera punch reveals it in full colour and a
    title card slams across ("A WILD CREATURE APPEARS! / GOOBALL") with a
    dramatic chord. Shiny creatures get a rainbow card and a sparkle burst.
    The meter and buttons slide in after. Tap the arena or press Space to skip.
  - Throws: the camera pushes in as the orb spins; a hit flashes white, then
    the camera zooms onto the orb and tightens with every wobble while the
    edges darken, with a beat of silence before the result
  - Catch: latch click, star burst from the orb, a big GOTCHA! stamp
    ("New Dex entry!" on first catches) and confetti
  - Break free: flash and a hard camera shake. Flee: the creature dashes
    off-screen with dust puffs and speed lines
  - Leaving: stripes wipe you back to the map
  - New synth sounds: whoosh, slam, sting, latch, swish
  - Respects the "reduce motion" accessibility setting (skips the big moves)

## v41 - Hand-drawn icons, no emoji (Nov 16, 2026)

  - Every emoji (and emoji-prone symbol like the play/arrow triangles) replaced
    with a set of 46 hand-drawn SVG icons in the doodle style: flat colours,
    thick ink outlines. They look the same on every phone and computer
  - Feeding Frenzy foods are all drawn now: burger, hot dog, donut, pizza,
    caterpillar, cheese, drumstick, cake, and the no-nos (sock, rock, soap,
    shoe, broccoli)
  - Type badges: Grump (cranky face), Groove (music note), Water (drop),
    Plant (leaf), Monster (one-eyed blob)
  - Sound/mute, orbs, hearts, finish flag, Shiny star and sparkle, fishing rod,
    key, book, chat bubble, mission notes, D-pads, dance pads, sticker tools,
    back arrows, shop signs, "tap to continue"
  - Spoken/typed dialogue uses plain words where an emoji used to be
    (e.g. Mom signs off "XOXO")

## v40 - Missions replace achievements + random requests (Nov 16, 2026)

  - Achievements removed entirely (no more list in the Collection, no toasts,
    no achievement orbs)
  - The random 3-note Request Board is replaced by a story mission chain,
    one note at a time:
      1. Catch your very first creature -> 10 orbs (posted when you buy the key)
      2. Catch 3 creatures -> Fishing Rod
    After that the board says "No new requests right now. Check back soon!"
  - The "!" over the stand also shows when a mission reward is waiting
  - Fishing Rod item: shows under the map; casting at the Pond Meadow water
    teases "Fishing is coming soon!" (minigame comes later)
  - Removed the note-swap fee and Shiny Charm rewards; old saves keep any charms
    they already have (the charm dome only shows if you own one)
  - Orb income is now: Mom's 20, mission rewards, level-ups, Grubble paybacks,
    and the shopkeeper's 5-orb safety net when you're under 3

## v39 - Sticker "To back" button (Nov 16, 2026)

  - Sticker Book: new "To back" button next to "To front" sends the selected
    sticker behind all the others

## v38 - Back buttons (Nov 16, 2026)

  - "← Back to exploring" button at the top of the Sticker Book and the
    Collection, matching the shop's back button

## v37 - Pond Meadow + adventure music (Nov 16, 2026)

  - New third area, Pond Meadow: walk through the gate and follow the path south
    off the bottom of the shop screen. More tall grass and a big pond
  - Areas can now connect up/down as well as left/right
  - Adventure theme music kicks in when you arrive: a drum pickup, then a bouncy
    8-bar loop in D major (bass, chords, lead melody, drums). It fades out in
    encounters and when you leave, and the mute button silences it
  - "The Adventure Begins!" ribbon the first time you reach the pond
  - Pond Meadow creature mix leans toward Dribble and Planthony (Droodle shows up more)
  - Frogs ribbit around the pond; bumping the water hints at a jingle out in the middle
  - Signpost updated; the dirt path now runs under the gate

## v36 - Character voices (Nov 16, 2026)

  - Animal Crossing-style "babble" voices while text types out: a syllable blip
    every other letter (skipping spaces and punctuation) with a little pitch wobble
  - Each speaker has their own voice: the shopkeeper is low and gruff (square wave),
    Mom's letter is softer and higher (triangle wave)
  - The shopkeeper's speech bubble at the stand now types out letter by letter
    with his voice and moving mouth (buttons still appear right away)
  - Louder and clearer than the old blip; the mute button silences it

## v35 - You still have to catch them (Nov 16, 2026)

  - Winning a minigame (Dance Battle, Feeding Frenzy, Puddle Chase) no longer
    throws the orb automatically. The creature is "Worn out!" and the normal
    catch meter returns:
    - its special move stops for the rest of the encounter
    - catch zone 1.8x bigger and needle 35% slower; a perfect run (Full Combo,
      no bad food, no lives lost) makes it 2.4x bigger and 50% slower
    - better odds it stays in the orb, and much less likely to run off
  - Little "huff... huff..." reactions; Squanch stays in his food coma (Z z z)

## v34 - Puddle Chase (Nov 16, 2026)

  - Dribble's minigame is now a long, stressful chase (Crossy Road-style):
    - Freshly generated ~34-row course each time: road blocks, grass rest strips,
      and river crossings that get longer, faster and more crowded as you go
    - Dribble flees: whenever you get within 2 rows he leaps 3-4 rows ahead,
      until he's cornered pacing at his den (🏁) at the end
    - The flood: after a 2.5s head start the screen scrolls up on its own (faster
      as you progress) with a rising wave; fall behind and it costs a life
    - Grubble joins Gooball and Boogie as the fastest road hazard
    - Progress bar shows you vs Dribble vs the den; still 3 lives, no timer
  - Bot-tested: a careful fast bot wins every course (10-15s); a human-speed bot
    wins about half (27-61s), with losses usually near the end

## v33 - Dribble's Puddle Hop (Nov 16, 2026)

  - Dribble no longer uses the catch meter. Instead: a Frogger-style river crossing
    - Start on the bottom bank; Dribble slides along the far bank at the top
    - Two land lanes with creature cameos: rolling Gooballs and dancing Boogies
    - Safe grass strip, then four water lanes of drifting logs and lily pads to ride
    - Splash = miss a platform; swept away = ride off the edge; bonk = get bumped
    - 3 lives, 40-second timer; arrow keys / WASD, on-screen D-pad, or swipe/tap the board
  - Reach Dribble and he's caught; out of lives or time and he dives back in
  - New achievements: Puddle Jumper (+5) and Flawless Hop (no lives lost, +10)
    (replaces "Through the Splash", which needed his old meter move)

## v32 - Squanch's Feeding Frenzy (Nov 16, 2026)

  - Squanch no longer uses the catch meter. Instead: food arcs across the scene
    and you tap the tasty stuff to toss it spinning into his mouth
    (🍔 🌭 🍩 🍕 🐛 🧀 🍗 🍰 = NOM!)
  - Bad items (🧦 🪨 🧼 👟 🥦) get spat back: PTOOEY! + a slime splat on your
    screen to wipe, and his belly loses fullness
  - Belly meter (slowly empties), 25-second timer, combo bonus for back-to-back feeds
  - Full belly: food coma (Z z z) and he's caught. Time's up: giant BURP and he waddles off
  - New achievements: Well Fed (+5) and Picky Eater (win with zero bad items, +10)
  - New sounds: chomp, spit, burp

## v31 - Boogie's Dance Battle (Nov 16, 2026)

  - Boogie no longer uses the catch meter. Instead: a Friday Night Funkin'-style
    rhythm battle on a purple stage
    - Countdown, then 3 rounds of call and response: Boogie dances a phrase
      (pink ghost arrows, he leans into each move), then YOUR TURN to copy it
    - Arrows scroll up to 4 targets; hit with arrow keys / WASD / DFJK or the
      4 big pads on touch screens. PERFECT / GOOD / MISS pop-ups, combo counter
    - Tug-of-war health bar with Boogie's face vs yours; your sticky-note
      dancer strikes poses on every hit
    - Synth beat at 112 BPM with disco lights; each arrow plays a note
  - Win (60%+ of arrows, health left): Boogie's danced out and gets caught
  - Lose (or health hits zero): Boogie shimmies off; you can back out with Run
  - New achievements: Dance Off (+5) and Full Combo (+10)
  - Compact layout on phones so lanes and pads fit on screen

v30.1 - Grubble is now a Grump type (Nov 16, 2026)
  - Grump (😤): Squanch, Symon, Steve, Grubble

## v30 - Typing system: Grump & Groove (Nov 16, 2026)

  - Types regrouped:
    Grump  (😤): Squanch, Symon, Steve
    Groove (🎵): Boogie, Gooball, Riot
    Water  (💧): Dribble, Droodle     Plant (🌿): Planthony     Monster (👾): Grubble
  - Coloured type badges with icons on Collection cards, creature pages, and the
    encounter name tag

## v29 - Mom's orbs, two-section shop, clearer prompts (Nov 16, 2026)

  - New games start with 0 orbs; Mom's letter adds 20 ("P.S. I tucked 20 orbs...")
  - Visit the shopkeeper before reading the letter and he sends you back to the mailbox
  - Shop split into two sections you flip between: Request Board and Snack Counter,
    with wooden arrow signs, page dots, a slide animation and swipe on touch screens;
    the shopkeeper comments when you switch
  - Chat button is bigger and pulses with a "N NEW" count while topics are unheard
  - Dialogue box: clear pulsing "tap to continue" pill instead of a small arrow
  - The "!" over the shopkeeper on the map stays until you've heard every topic

## v28 - Shopkeeper chat + quest hints (Nov 16, 2026)

  - "Chat" button in the shopkeeper's speech bubble with 4 topics (NEW tag until heard),
    each hinting at a future quest line:
    - "I'm locked out of my house." -> jingling in the pond, a Dribble swallowed
      the key, you'd need a fishing rod (not sold... yet)
    - "Any news around the meadow?" -> Riot's ship crash-landed east of the meadow
    - "Who are you, anyway?" -> ex-collector; a golden legendary nobody's caught
    - "What's the deal with Grubble?" -> a Grubble stole his glasses; Grubble stash
  - Lines play one at a time (tap the arrow); "Ask something else" / "Thanks!" at the end
  - Cabin door message now hints you should ask the shopkeeper about your key
  - (Hints only: these quests aren't built yet)

## v27 - No ground pickups, Mom's Sticker Book (Nov 16, 2026)

  - Orbs and snacks no longer spawn on the map. Orbs come from requests,
    level-ups, achievements and Grubble; snacks from the shopkeeper's jars.
  - Safety net: talk to the shopkeeper with fewer than 3 orbs and he gives you 5
  - Sticker Book is now a gift from Mom: new games start with the mailbox flag up
    and a bouncing envelope; open it for a letter (envelope portrait) and the book
  - Sticker Book tab is hidden until you have the book; mailbox flag drops after
  - Existing saves keep their Sticker Book

## v26 - Illustrated shop stand (Nov 16, 2026)

  - The shop is now a scene at the stand instead of menus:
    - Striped awning; corkboard behind the shopkeeper with requests pinned as
      sticky notes (creature, progress bar, reward, green DONE! stamp)
    - Big animated shopkeeper (bobs, blinks, mouth moves when talking) with a
      speech bubble that reacts to everything you do
    - Wooden counter lined with glass snack jars filled with each creature's
      colour, face on the label, price tag and how many you own; dark ??? jars
      for creatures you haven't caught
    - Shiny Charm under a glass dome (glows while active)
  - Tap a note: he explains it, with Claim or Swap buttons in his bubble
  - Tap a jar to buy; tap the dome to use a charm
  - Talking to him now opens the stand directly with a greeting
    (he tells you if a request is ready to claim)
  - Phone layout: notes, jars 4-per-row, charm below

## v25 - Left-to-right journey (Nov 16, 2026)

  - Both maps mirrored so the game flows left to right:
    Cabin Clearing (far left, path leaves off the right edge)
      -> Meadow (enter from the left: signpost home, shopkeeper's stand,
         then the gate to the tall grass)
  - Signpost now points left to the cabin; intro and dialogue wording updated

## v24 - Cabin start, shopkeeper intro, gate key (Nov 16, 2026)

  - New games start at the cabin door (15 orbs); walk west to the meadow
  - Meadow redesigned: pond and shop stand along the path up top, tall grass
    fenced off below with a padlocked gate
  - The Shopkeeper (placeholder art: green cap, big mustache) runs a striped
    stand on the path, with a bouncing "!" until you meet him
  - RPG-style dialogue box: portrait, typing text with voice blips, choices;
    click / Space / Enter to continue
  - His tutorial explains rustling grass, throwing orbs, perfect throws and the Dex,
    then sells the gate key for 5 orbs (you can say "Not yet")
  - Gate swings open once you own the key
  - Shop tab removed: talk to the shopkeeper to open his stand (Request Board,
    Snack Counter, items) with a "Back to the meadow" button
  - Existing saves keep everything and already have the key
  - Reset save now starts a brand-new game at the cabin

## v23 - Overworld sound (Nov 16, 2026)

  - Footsteps that match the ground: soft on the meadow, crunchy on the dirt path,
    a swish when pushing through tall grass
  - Rustling patches are audible: a rustle when one appears and every couple of
    seconds after; louder when close and panned left/right toward the patch
  - Ambient nature: a soft breeze that swells and fades, birds chirping from
    random directions (meadow), campfire crackle that gets louder as you
    approach (Cabin Clearing)
  - Ambience only plays on the map and fades out during encounters/other tabs;
    the mute button silences everything

## v22 - Meadow backdrop on the catch screen (Nov 16, 2026)

  - Replaces the flat peach/pink gradient behind creatures
  - Doodled meadow scene to match the overworld: blue sky warming to the horizon,
    sun, drifting clouds, rolling hill, ink-outlined treeline, flowers
  - Creatures stand on a grassy patch with a soft shadow at their feet
  - Leafy tall grass in the foreground corners sways in the wind
  - Boogie's disco lights re-tuned to glow over the brighter scene
  - Respects "reduce motion" settings

## v21 - Path to the Cabin Clearing (Nov 16, 2026)

  - The meadow path now runs off the right edge (gap in the trees + arrow signpost)
  - Walking off the edge fades to black and loads the next area; you arrive on the
    matching side. Walk off the left edge of the clearing to return.
  - New area: Cabin Clearing (safe zone, no tall grass / no creatures)
    - Log cabin with glowing windows, red roof and a chimney puffing smoke
    - Mailbox, pumpkin patch, campfire with animated flames and log seats
    - Orbs and snacks still turn up on the ground
  - Bump into the door, mailbox, campfire, pumpkins, logs or signpost for a message
    (the cabin door is locked... for now)
  - The game remembers which area you're in after a reload

## v20 - Overworld graphics upgrade (Nov 16, 2026)

  - New map layout with a winding dirt path and a rounder pond
  - Ground: no visible tile grid; soft light/dark patches, little blades,
    flower clusters and pebbles
  - Pond: ink rim, sandy shore, two-tone water with shimmer, lily pads (one
    with a flower) and reeds on the banks
  - Trees: clustered canopies with highlights, trunks and ground shadows;
    canopies drawn on top for depth; soft vignette around the edges
  - Tall grass: leafy two-tone blades that sway in the wind; grass overlaps
    the player's feet when walking through a patch; rustling patches whip around
  - Ambient life: drifting cloud shadows and two butterflies
  - Performance: static scenery pre-rendered once; runs at 60 fps

## v19 - Tall Grass only (Nov 16, 2026)

  - Removed the Sketchbook Desk and Space Station areas (and the area buttons)
  - Every creature now lives in the Tall Grass, rebalanced: Squanch/Boogie ~16%,
    Dribble 15%, Planthony 12%, Gooball/Grubble 9%, Steve 8%, Symon/Riot 7%,
    Droodle rare once unlocked by evolving
  - Removed the Explorer achievement and the "Best spot" line on creature pages
  - Old saves that were in another area start in the Tall Grass automatically

## v18 - Exploration overworld (Nov 16, 2026)

  - The Search button is replaced by a walkable map for each area (15 x 10 tiles):
    Tall Grass (trees, pond), Sketchbook Desk (book walls, coffee mugs, paper piles),
    Space Station (consoles, star windows, glowing space moss)
  - Move with arrow keys / WASD, the on-screen D-pad, or tap a spot to walk there
  - Creatures hide in patches that visibly rustle; step into one for an encounter.
    Any patch also has a small (4%) chance of a surprise ambush.
  - Orbs (sometimes x3) and the odd snack lie on the floor to pick up;
    orbs show up faster if you're out
  - Snacks now last 3 encounters and make patches rustle more often
  - Placeholder sticky-note player character (to be replaced with Damon's art)
  - Wanderer achievement is now "Walk 300 steps"

## v17 - Riot: uncommon + new move Zero Gravity (Nov 12, 2026)

  - Riot's rarity changed from Rare to Uncommon (easier catch, smaller Shop rewards)
  - Replaces "Hyperdrive" (needle direction flips)
  - Zero Gravity: Riot switches off gravity and the interface floats. The meter
    drifts and tilts; the move box, hint, message and buttons float too
  - Riot narrates with "Captain's log" lines in the message box
  - Spacey whoosh sound when he appears; meter always stays on top

## v16 - Idle animations on creature pages (Nov 12, 2026)

  - Creatures now animate subtly when you open their page from the Collection
  - Each has its own idle: Boogie sways, Squanch oozes, Gooball hops, Symon fumes,
    Riot floats, Dribble jiggles, Droodle droops, Steve nods off, Planthony looks
    smug, Grubble shrugs
  - Collection grid itself unchanged; animations respect "reduce motion" settings

## v15 - Squanch's new move: Slobber (Nov 12, 2026)

  - Replaces "Slime Spill" (hidden fast patches on the meter)
  - Squanch drools slime splats onto the screen, mostly over the meter
    (sometimes right on the Throw button). Splat sound on landing.
  - Tap a splat to wipe it off (squeaky wipe sound); otherwise it slowly drips and fades
  - New achievement: Squeaky Clean (wipe 5 splats in one encounter, +5 orbs)

## v14 - Boogie's new move: Dance Fever (Nov 12, 2026)

  - Replaces "Dance Floor" (smooth predictable sway)
  - The green zone hops between 4 dance steps on a beat (kick drum sound)
  - Each routine plays twice, then Boogie makes up a new one
  - Every 16 beats: SPIN MOVE! (the whole meter spins 360 degrees)
  - Disco lights in the arena, meter bops on every beat, Boogie glows pink

## v13 - Grubble joins (Nov 12, 2026)

  - New creature #010 Grubble: Uncommon, Monster type, favorite snack Shiny Pennies
  - New move "Sticky Fingers": he steals orbs off your counter (up to 3, never
    your last one). Catch him: get them back doubled. Let him go: they're gone.
  - Orb flies from the counter to Grubble, "yoink!" bubble, slide-whistle sound
  - New achievement: Caught Red-Handed (catch him holding 3 orbs, +8 orbs)
  - Found in every area; has his own Shop request lines

## v12 - Planthony joins (Nov 12, 2026)

  - New creature #009 Planthony: Uncommon, Plant type, favorite snack Sunshine Seeds
  - New move "Switcheroo": he keeps swapping the Throw and Run buttons
    (wiggle + "hehe!" + giggle sound). Space bar still always throws.
  - New achievement: Not Falling For It (catch him after 3 swaps, +8 orbs)
  - Most common in the Tall Grass; has his own Shop request lines

## v11 - Steve joins (Nov 11, 2026)

  - New creature #008 Steve: Uncommon, Grump type, favorite snack Cold Coffee
  - New move "Nod Off": Steve dozes (needle freezes, Z z z, snore sound),
    then jolts awake and the needle shoots forward
  - Most common at the Sketchbook Desk; has his own Shop request lines

## v10 - Snack Counter (Nov 11, 2026)

  - Buy snacks with orbs in the Shop: 4 orbs (common), 6 (uncommon), 10 (rare)
  - Only snacks for creatures you've caught are for sale; others show as ???
  - Bought snacks go straight to your Explore screen, ready to put out

## v9 - Shop requests + Shiny Charm (Nov 11, 2026)

  - New Shop tab with a Request Board: 3 requests at a time
    - Types: catch a specific creature, land perfect throws, catch any 3
    - Rewards: orbs, snacks, or a Shiny Charm
    - Claim finished requests; swap ones you don't want for 2 orbs
  - Shiny Charm item: use it to make shinies 4x more likely for 10 encounters
    (usable from the Shop or the Explore screen)
  - New achievements: Shiny Collector (a shiny of every creature, +25 orbs)
    and Regular Customer (complete 5 requests, +8 orbs)
  - Tighter tab buttons on phone-sized screens

v8.1 - Quiet achievements (Nov 11, 2026)
  - Achievement pop-ups no longer play a sound (all other sounds unchanged)

## v8 - Evolutions + Droodle (Nov 11, 2026)

  - Evolution system: a creature can evolve once it reaches a set level
  - New creature #007 Droodle: Dribble's evolved form (Rare, Water, Storm Soda)
    - Dribble can evolve at Lv 3 via the Evolve button on his Collection page
    - Droodle only appears in the wild after you've evolved Dribble once
    - New move "Downpour": faster, longer splashes; needle slips while soaked
  - Evolution cutscene with glowing silhouette swap, flash and reveal
  - "Ready to evolve!" badge and pop-up; new achievement: Glow Up (+10 orbs)

## v7 - Achievements (Nov 11, 2026)

  - 17 achievements shown in the Collection tab, each with an orb reward
  - Locked achievements show progress bars (e.g. 13 / 25 catches)
  - Special challenges: On Fire (5 perfects in a row), Cool Head (catch Symon at
    !!! anger), Through the Splash (catch Dribble mid-splash), Never Give Up,
    Captain's Orders (catch Riot 3 times), and more
  - Existing saves get credit for past progress automatically

## v6 - Dribble joins (Nov 10, 2026)

  - New creature #006 Dribble: Common, Water type, favorite snack Puddle Pops
  - New move "Splash Zone": the meter keeps getting splashed, hiding the green zone
  - Splash sound effect; Dribble is most common in Tall Grass

## v5 - Bait snacks, level-ups, sticker book (Nov 10, 2026)

  - Snacks found while searching; put one out to attract its creature for 3 searches
    (Rhythm Gummies, Slime Jelly, Bouncy Bubblegum, Ghost Pepper, Space Ration)
  - Level-ups at 1/3/6/10/15 catches: +orbs on level-up, wider catch zone per level,
    MAX level = gold sticker
  - Sticker Book tab: stick caught creatures (and shinies) on a notebook page,
    drag, rotate, resize, flip, peel off
  - Toasts now queue instead of overlapping

## v4 - Sound effects (Nov 8, 2026)

  - Synthesized sound effects for exploring, catching, moves, unlocks
  - Mute button (remembered per browser)

## v3 - Personality moves + areas

  - Moves: Boogie (Dance Floor), Squanch (Slime Spill), Gooball (Bounce House),
    Symon (Short Fuse), Riot (Hyperdrive)
  - Areas: Tall Grass, Sketchbook Desk (unlock at 2), Space Station (unlock at 4)

## v2 - Damon's Fresco art + Gooball added

## v1 - First prototype with stand-in doodles
