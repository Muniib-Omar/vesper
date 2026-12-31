# ![Vesper — React, TypeScript, Node.js, SQLite and WebRTC](assets/vesper.svg)

**Find the last teammate without breaking up the party.**

Vesper is a Windows gaming app for players who want to form a team, talk during a game and meet again for the next one. A group can advertise an open spot to friends, search for a compatible player or invite someone who opted into standby.

**Alpha 0.22** · Windows x64 · Private technical preview · Fictional accounts

![Vesper Friends screen with direct messages, joined servers and three Play Beacons showing open seats](assets/friends.png)

## What players can do

- **Find teammates.** Browse open seats by game, mode and region, or receive a private offer when a compatible spot opens.
- **Stay connected.** Switch between conversations and community channels while a search runs in the background.
- **Play again.** Save a squad by mutual agreement and schedule another session across time zones.

## One seat left

Imagine four friends ready for a five-player match. One needs text chat. A fifth player declines the invitation. How can the group fill that seat without losing anyone's preferences?

1. **Keep the group together.** Each player sets their own requirements. A party leader cannot relax another member's mandatory choices.
2. **Find a willing replacement.** A Play Beacon advertises an opening to a chosen audience. Private standby lets a player receive a compatible offer without advertising their availability.
3. **Confirm the new roster.** Each player reviews the proposed team and decides whether to accept. A replacement gets a fresh room without access to the previous group's messages.

![A five-person ready check showing compatibility, four confirmed players and the remaining player's decision](assets/ready-check.png)

## Did standby help?

The benchmark measured how many searches produced a fully ready team within **120 simulated seconds**. Each row compares the same 160 synthetic starts with standby off and on. Cancellations, withdrawals, timeouts and missing players all count toward the denominator.

| Player availability | Without standby | With standby | Additional ready teams |
|---|---:|---:|---:|
| Sparse | 75/160 | 119/160 | +44 |
| Usual | 117/160 | 137/160 | +20 |
| Crowded | 147/160 | 147/160 | 0 |

Standby helped most when players were scarce. Under usual conditions, readiness rose **12.5 percentage points** to 85.625%. The 90% target required seven more successful starts. These results describe the simulation. Real-player outcomes remain unmeasured.

## How the Windows alpha works

```mermaid
flowchart TD
    UI["React + TypeScript client"] --> API["Local Node.js service"]
    API --> Rules["Membership, consent and matchmaking"]
    Rules --> DB["In-memory SQLite"]
    DB --> Storage["Encrypted snapshots"]
    API --> Signaling["Authorized call signaling"]
    Signaling --> Media["WebRTC sessions"]
```

**Consent at the moment of action.** A review found that an old recruitment vote could remain effective after a player became inactive. The service now rejects inactive votes when a search begins or a seat is refilled. Twelve regression cases reproduced the defect and passed after the fix.

**Storage and recovery.** The Windows alpha encrypts database snapshots and verification mail with AES-256-GCM. Windows DPAPI protects the key for the current user. This ties recovery to the original Windows environment. The current database limit is 64 MiB.

## Verification and limits

| Alpha 0.22 check | Result |
|---|---|
| Source tests | 300/300 passed |
| Tests from an extracted Windows package | 276/276 passed |
| Message synchronization | 72/72 checks passed |
| WebRTC | Generated audio and video transmitted between local clients |

The test suites overlap. Physical device routing, two-computer calls and extended stability testing remain open. The private alpha has no public installer or external beta.

## Next milestones

- Test headset switching, background voice and screen sharing during gameplay on two trusted computers.
- Break down the 23 missed searches by cause and test whether earlier standby offers improve readiness.
- Run multi-hour stability tests and verify accessibility across mixed display scales.

## Project ownership

**Muniib Omar — Product owner and technical reviewer.** I set the product requirements, reviewed interface iterations and evaluated the engineering results. I used OpenAI Codex agents for implementation, automated testing and packaging.

This repository presents selected engineering decisions and screenshots from the running alpha. The application source remains private.
