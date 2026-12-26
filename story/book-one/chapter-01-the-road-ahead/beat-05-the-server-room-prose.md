---
status: draft
canon: false
---

# The Server Room

*Story text for [Beat 5](beat-05-the-server-room.md). Each heading is one screen. You are Nadia again.*

---

## The old map

*Only if you have the 1987 map.*

**You are Nadia again.**

The map is old enough that some of the labels have stopped being useful.

One route, though, is still marked through the service corridors. You follow it past doors with labels you don't understand and signs that look as if they have been there for several hundred years.

Eventually, one of them points towards **INFRASTRUCTURE**.

Well. That's promising.

→ [Follow the sign](#the-server-room)

---

## Following the signal

*Only if you do not have the 1987 map.*

**You are Nadia again.**

Your phone catches one bar of signal.

Then two.

Then none.

You look at it.

"Helpful."

A moment later, it catches the signal again. The network name appears, disappears, then returns.

There are signs overhead. Most of them are perfectly ordinary. One points towards **INFRASTRUCTURE**.

You follow it.

→ [Follow the sign](#the-server-room)

---

## The server room

The door opens onto a warm room full of humming cabinets.

It is also full of demons. Horns, black T-shirts, lanyards, mugs that have seen things. They are gathered around screens and terminals, talking quietly. Someone has their hooves up on a desk.

Most of the team haven't noticed you yet. At the far end of the floor, Crowley is already there, jaw set, dealing with the situation on his screens.

It is a quiet shift. Everything appears to be working.

You take a moment to look around.

→ [Look around](#look-around)

---

## Look around

Cables. Cabinets. A calendar that stopped in 2003.

You take in the room: the humming cabinets, the cables, the terminals, the demons at work.

> **Perception check.**

→ [The roll succeeds](#the-corner)
→ [The roll fails](#just-cabinets)

---

## The corner

You notice him properly.

An inflatable demon. Sitting in an office chair. With a lanyard.

There is something faintly wrong with the fact that nobody else is looking at him.

→ [Go and talk to someone](#syslog)

---

## Just cabinets

It's a server room. It looks like a server room.

You are fairly sure you are in the right place.

→ [Go and talk to someone](#syslog)

---

## The lanyard

*Only if you have the visitor's lanyard.*

A demon notices the **VISITOR** badge around your neck.

The room changes.

Somebody sits up. Somebody else closes a window on their screen.

"Is this an audit?"

"No," you say. "I'm lost."

Nobody looks reassured.

A little further along, one of the sysadmins looks up.

→ [Go over](#syslog)

---

## Syslog

You spot him a little further along.

Burly. Short dark hair. A chipped horn. A really kind face. A black T-shirt with a unicorn on it. In glitter.

![Syslog at his desk, horns and unicorn shirt](../../../game/mockup/img/syslog.jpg)

![Syslog at his desk, horns and unicorn shirt](../../../game/mockup/img/syslog.jpg)

He looks up.

Smiles.

Oh.

You were sure you had a sentence ready. Then he smiles, and your brain goes brrr.

**What do you say?**

→ ["Hi."](#say-hi)  
→ ["Nice horn."](#nice-horn)  
→ [Hold up your phone and say nothing.](#hold-up-the-phone)

---

## Say hi

"Hi," you say.

A beat.

"Sorry. Um."

He puts his mug down, turns towards you, and waits.

"Hey. You all right?"

→ ["Mostly. I think."](#mostly)

---

## Nice horn

"Nice horn," you say.

A beat.

"Sorry. Is that rude? That might be a rude thing to say."

He touches the chip.

"Argument with a door."

He puts his mug down, turns towards you, and waits.

"Hey. You all right?"

→ ["Mostly. I think."](#mostly)

---

## Hold up the phone

You hold up your phone, like a very small shield.

Syslog looks at it. Then at you.

He puts his mug down, turns towards you, and waits.

"Hey. You all right?"

→ ["Mostly. I think."](#mostly)

---

## Mostly

"Mostly. I think."

His eyes flick down to your phone. The screen is still trying to connect.

"You trying to get on HellNet?"

"Trying. My phone keeps saying it is, and then it changes its mind."

"Can I see?"

You hand it over.

→ [Hand it over](#the-handshake)

---

## The handshake

Syslog turns the phone over once, then studies the screen.

"Ah."

"That sounds ominous."

"It's not you. HellNet is made for people who live down here. Your phone can see it fine. The network just doesn't know who your phone is."

"Right."

He glances at you.

"That wasn't a criticism."

"Good. I was about to apologise to it."

He gives a small laugh and turns back to the phone.

A few taps. A terminal window. A pause while he checks something.

"Hang on. I've had an idea."

→ [Let him get on with it.](#a-new-network)  
→ ["Is that allowed?"](#is-that-allowed)  
→ ["You don't have to get into trouble for me."](#trouble-is-the-job)

---

## Is that allowed

"Is that allowed?"

"Define allowed," Syslog says. He is already typing.

→ [Let him work](#a-new-network)

---

## Trouble is the job

"You don't have to get into trouble for me."

"Trouble's most of the job," Syslog says, in the voice of a man who has never been happier.

→ [Let him work](#a-new-network)

---

## A new network

He makes you a brand new guest network. It lives in its own little VLAN, walled off from everything important, with a door to the outside world and nothing else.

He does it properly.

He does it without asking anyone.

He looks delighted about that part.

"There."

You look at the screen.

**Connected.**

"Oh! You fixed it!"

"Yeah."

"Just like that?"

"Well. A few steps. Some of them were even allowed."

"Thank you."

"No problem."

He hands your phone back.

> **+1 relationship with Syslog.**

→ [Continue](#a-small-configuration-change)

---

## A small configuration change

Across the room, Crowley looks up.

He has been watching the operational floor with the expression of a man who has already had a very long evening. His attention is now fixed on a new configuration event.

"You gave an unregistered human access to HellNet?"

"Guest network," Syslog says.

"There is no guest network."

"There is now."

"It's isolated."

"I KNOW WHAT A VLAN IS, SYSLOG."

Nobody moves.

Crowley looks at you. Then at the phone in your hand. Then back at Syslog.

"That is not the point."

Syslog looks as if he might say something else.

He thinks better of it.

→ [Continue](#rude-guy) *(only if you met him at reception)*  
→ [Ask Syslog about the inflatable demon](#polling) *(only if you noticed him and have not met him at reception)*  
→ [Carry on](#on-his-desk) *(only if you have not met him at reception)*

---

## Rude Guy

*Only if you met him at reception.*

You recognise him now.

The well-dressed man from the corridor. The forehead incident.

"Oh, it's you," you say. "Still got that broom up your arse?"

A strangled noise comes from beside you.

Crowley turns his head very slowly.

"Syslog."

"Sorry, sir."

He is not sorry.

→ [Ask Syslog about the inflatable demon](#polling) *(only if you noticed him)*  
→ [Carry on](#on-his-desk)

---

## Polling

![An inflatable demon at a desk](../../../game/mockup/img/polling.jpg)

![An inflatable demon at a desk](../../../game/mockup/img/polling.jpg)

*Only if you noticed him.*

You glance back towards the inflatable demon.

"So who's that?"

Syslog follows your gaze.

"Oh. That's Polling."

"What does he do?"

"Substitutes. Whenever somebody's out."

"Who's out?"

Every demon in the room becomes extremely interested in their own keyboard.

Polling squeaks gently in the air conditioning.

You decide not to ask.

→ [Continue](#on-his-desk)

---

## On his desk

Things settle back into whatever Hell counts as normal.

Syslog's desk is a landscape of mugs and cables. In the middle, where a person might keep a stapler, is a rubber bone the size of your forearm.

It has been chewed. Thoroughly.

→ [Ask about the bone.](#the-hellhound)  
→ [Leave it. Some things are not your business.](#the-cookie)

---

## The hellhound

Syslog has his phone out before you have finished the question.

He has clearly been waiting a very long time for somebody to ask.

The hellhound is the size of a small van. It has three rows of teeth, eyes like hot coals and, in this picture, a bobble hat.

![A three-headed hellhound in a bobble hat](../../../game/mockup/img/hellhound-sitting.jpg)

![A three-headed hellhound in a bobble hat](../../../game/mockup/img/hellhound-sitting.jpg)

"Oh my *god*," you say. "Look at his little face."

"Right?" Syslog's whole face lights up. "Nobody gets it. They just see the teeth."

Swipe.

The hellhound asleep on his back with his paws in the air.

![The hellhound asleep on his back](../../../game/mockup/img/hellhound-asleep.jpg)

![The hellhound asleep on his back](../../../game/mockup/img/hellhound-asleep.jpg)

Swipe.

The hellhound looking very sorry, next to half a sofa.

Swipe. Swipe. Swipe.

There are four hundred and twelve pictures, and you want to see every single one.

→ [Continue](#the-cookie) *(only if you saved it)*  
→ [Continue](#the-reunion) *(only if you no longer have the cookie)*

---

## The cookie

*Only if you still have the cookie.*

Your phone is on three percent. Syslog notices.

"Want a charger?"

He opens a drawer. It contains every charger that has ever gone missing, from anyone, anywhere.

He finds yours on the first go.

You look at the charger. Then at the cookie.

→ [Trade the cookie for the charger](#the-charger)
→ [Keep the cookie](#keep-the-cookie)

---

## The charger

You offer him the cookie.

He takes it in both hands, like it's a baby bird.

"You're all right," he says.

> **Phone charged. +2 relationship with Syslog. Cookie lost.**

→ [Continue](#the-reunion)

---

## Keep the cookie

You tuck it away.

Syslog slides the charger back into the drawer.

You have already earned +1 relationship with him.

→ [Continue](#the-reunion)

---

## The reunion

The door opens.

It's Kristina, in her coat, with Bobby behind her.

Crowley looks as if the evening has personally offended him.

"I followed the diversion!" you say, before anybody can start.

"YOU DROVE INTO HELL!"

"APPARENTLY!"

"DID YOU NOT THINK IT WAS ODD THAT THE SIGN WAS ON FIRE?"

"I THOUGHT IT WAS ROADWORKS!"

"WHOSE DIVERSION?"

"I DON'T KNOW, KRISTINA, I DIDN'T STOP TO INTERVIEW THE SIGN!"

Halfway through, Kristina digs in her bag, pulls out the spare she brought and shoves it at you. You take it without asking why.

→ [Something moves](#the-bag)

---

## The bag

Something moves.

Kristina looks down.

The bag moves again.

A paw emerges.

Then Karim.

He has apparently decided that this is an excellent time to be somewhere else.

He spots the nearest keyboard.

Syslog spots him.

"Oh, no you don't—"

→ [Watch](#change-request-denied)

---

## Change request denied

Karim makes a run for it.

Syslog moves to catch him.

→ [The catch succeeds](#caught)
→ [The catch fails](#production-down)
→ [Let Karim reach the keyboard](#production-down)

---

## Caught

Syslog catches Karim before he reaches the keyboard.

The room exhales.

Karim does not look remotely sorry.

Production stays up.

→ [Continue](#two-of-them)

---

## Production down

Karim reaches the keyboard.

For a fraction of a second, nothing happens.

Then every screen goes black.

The hum stops.

A red light begins to flash.

Somewhere, an alarm starts.

Crowley makes a low, involuntary growling sound.

Syslog gets hold of Karim, but it is too late.

> **INC-002 — The Keyboard Incident registered.**

→ [Continue](#two-of-them)

---

## Two of them

Crowley watches you and Kristina for a long moment.

"Are they always like this?"

"You have no idea," Bobby says.

"Wonderful," Crowley says. "*Two* of them."

*End of chapter one.*

→ [On to Chapter 2](../chapter-02-narrative-compliance/beat-01-the-door-prose.md)
