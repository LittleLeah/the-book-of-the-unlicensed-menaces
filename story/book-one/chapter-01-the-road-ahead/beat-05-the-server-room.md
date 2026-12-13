---
status: draft
canon: false
---

# Beat 5 — The Server Room

Story text: [beat-05-the-server-room-prose.md](beat-05-the-server-room-prose.md).

The player is Nadia again for this scene. The chapter ends with Kristina finding her in the infrastructure hub.

## Arrival at the infrastructure hub

Nadia reaches Hell's infrastructure team before Karim's later attempt to reach the keyboard. Production is still running when she arrives. There is no outage branch on entry: the incident cannot happen until Karim is revealed after Bobby and Kristina arrive.

The route into the hub depends on how Nadia left reception:

- **With the 1987 map:** she follows its old, imperfect directions through the service corridors. The map gets her into the right part of the building, though not necessarily by the most direct route.
- **Without the map:** she follows intermittent HellNet signal through the corridors. Her phone can see the network, but the connection is unreliable and authentication does not complete. The signal becomes stronger near the infrastructure hub.

Both routes lead physically through Hell's corridors to the same operational floor. Nadia does not teleport into the room.

The infrastructure team are competent server and systems administrators, not a general IT helpdesk. Hell is functioning normally at this point.

## Looking around: Polling

As soon as Nadia enters, before she approaches anyone, she has one [Perception roll](../../../game/mechanics/dice-rolls.md#the-server-room).

- **Success:** she notices [Polling](../../../world/creatures/polling.md), an inflatable demon sitting in an otherwise empty office chair in the corner. Unlock [EE-014 — Polling for Answers](../../../secrets/easter-eggs/EE-014-polling-for-answers.md).
- **Failure:** she sees cables, cabinets and the ordinary details of a server room. She does not notice Polling.

This is the only roll required for the initial server-room encounter. Whether she notices Polling has no effect on whether she meets Syslog.

If Nadia noticed Polling, she can ask Syslog about him later. The answer remains that Polling substitutes whenever somebody is out. Nobody says who he is substituting for, or why.

## Meeting Syslog

Nadia notices Syslog: burly, short dark hair, a chipped horn and a kind face. She is immediately a little shy about approaching him, but does anyway. The interaction is guaranteed; there is no Charm/conversation roll.

Syslog responds kindly. He notices that Nadia's phone is struggling to connect to HellNet and asks to take a look. She hands it to him.

HellNet's ordinary authentication expects infernal credentials. Nadia's phone can detect the network but cannot complete its authentication handshake. Syslog understands the problem and creates a separate, human-compatible guest SSID on an isolated guest VLAN. The guest network has outbound connectivity but no route into production or Hell's internal services.

The technical solution is sound. The change is not authorised: Syslog creates the network without a change request, approval or security review. He is trying to solve a small, immediate problem for a lost human, not knowingly expose production.

Nadia's phone connects. She gains the **HellNet guest connection** state. She does not receive a Wi-Fi password.

Nadia gains **+1 relationship with Syslog** for the interaction. If she still has the farmhouse cookie, she can trade it for a charger if her battery is low; the phone becomes charged and the relationship gain becomes **+2**. The cookie trade is separate from network access: Syslog has already connected her phone before she offers it.

If Nadia has the visitor's lanyard, the team initially takes her for an auditor and becomes more guarded. This changes the room's response to her, but does not prevent the guaranteed Syslog interaction.

Syslog's help leads naturally into conversation. He eventually shows Nadia pictures of his hellhound: the enormous animal has three rows of teeth, eyes like hot coals and, in one picture, a bobble hat. There are four hundred and twelve pictures. Nadia wants to see every single one.

The sysadmin is [Syslog](../../../world/characters/syslog.md).

## Crowley notices

Crowley is already on the infrastructure floor, dealing with the first unauthorised human presence in Hell's history. He is not arriving from his office and is not calmly observing from a distance. He is physically present, fuming at the situation and trying to keep the operation orderly.

Syslog's new guest network generates a configuration change Crowley notices. The exchange should preserve the following beat:

> "You gave an unregistered human access to HellNet?"
>
> "Guest network."
>
> "There is no guest network."
>
> "There is now."
>
> "It's isolated."
>
> "I KNOW WHAT A VLAN IS, SYSLOG."

Crowley's anger is not because the guest network routes into production; it does not. He is furious because Syslog has made an unauthorised network change and admitted an unregistered human device to a restricted environment without approval or review.

If Nadia bumped into Crowley in [Beat 3](beat-03-reception.md) by asking the receptionist for the Wi-Fi password, she recognises him. She may greet him with: **"Oh, it's you. Still got that broom up your arse?"** Syslog snickers. Crowley catches him at it.

If Nadia did not meet Crowley earlier, this exchange is skipped.

## The reunion

Bobby and Kristina arrive with their assigned escort, directly into the infrastructure hub. Crowley is already there. The escort does not take them to his office or let them wander through Hell.

Nadia and Kristina reunite in the middle of the operational floor. Preserve the established exchange from [Story Architecture](../story-architecture.md#1-the-road-ahead):

- Nadia: "I followed the diversion!"
- Kristina: "YOU DROVE INTO HELL!"
- Nadia: "APPARENTLY!"
- Kristina: "DID YOU NOT THINK IT WAS ODD THAT THE SIGN WAS ON FIRE?"
- Nadia: "I THOUGHT IT WAS ROADWORKS!"
- Kristina: "WHOSE DIVERSION?"
- Nadia: "I DON'T KNOW, KRISTINA, I DIDN'T STOP TO INTERVIEW THE SIGN!"

Kristina hands Nadia the spare of whatever she brought.

## Karim and production

Karim has remained concealed in Kristina's bag throughout Beat 4 and the journey into the hub. He is discovered only now, after the reunion begins.

Karim makes a beeline for the nearest keyboard. Syslog is the person at the keyboard and attempts to catch him.

- **If Syslog catches Karim:** production stays up. The later monitoring state allows Chomper to be noticed while it is still small.
- **If Syslog misses, or the player lets Karim reach the keyboard:** Karim takes production down, creating [INC-002 — The Keyboard Incident](../../../journal/incident-reports/INC-002-the-keyboard-incident/README.md) and unlocking [EE-013 — Change Request Denied](../../../secrets/easter-eggs/EE-013-change-request-denied.md). Chomper's packet-eating goes unnoticed until the problem is much larger in Chapter 3. Crowley gives an involuntary, low growl when production goes down.

The existing INC-002 archive currently records monitoring as **"Restored. All green."** The later Chomper blind spot must be explained consistently with that record; do not silently change the archived incident report.

The catch attempt is now Syslog's, not Kristina's. The existing item modifiers were designed for Kristina as the catcher and must not be transferred to Syslog without redesign. See the open mechanics question below.

## Chapter end

Crowley watches Kristina and Nadia together.

> "Are they always like this?"
>
> "You have no idea," Bobby says.
>
> "Wonderful," Crowley says. "*Two* of them."

*End of chapter one.*

## Open design questions

- Who is Polling substituting for, and why?
- Where does the +1 / +2 relationship with Syslog pay off?
- What, if anything, does the lanyard change in the server-room interaction? It should not prevent the guaranteed Syslog encounter.
- Finalise the catch roll for Syslog, including whether the target remains 12 and how Kristina's chosen item can plausibly affect his attempt.
- How does Kristina's group locate Nadia on the infrastructure floor? The escort route gets them to the hub, but the exact handoff can be developed in prose.
- The existing INC-002 archive currently lists the location as "Hell, border control", while the story places the keyboard and outage in the infrastructure hub. Reconcile the location before treating the report and scene as final.
- The INC-002 archive also says monitoring was "Restored. All green." The later Chomper blind spot needs an explanation consistent with that recorded status.
