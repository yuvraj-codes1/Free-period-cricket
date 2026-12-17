# Free Period Cricket 3D 🏏

*School khatam ho gaya, par free period abhi baaki hai!*

Turn a classroom aisle into a cricket pitch. Pick up a water bottle, swing at a ball made of crumpled foil, and try to hit a six without getting caught by the principal.

**V20** is a browser game for phones and laptops. Play against the computer, share a keyboard, or start an online match with up to six players and four spectators. The game, low-poly 3D graphics and audio are bundled in [index.html](./index.html).

[Quick start](#quick-start) · [Controls](#controls) · [Online rooms](#online-rooms) · [Match rules](#match-rules) · [Deployment](#deployment) · [Troubleshooting](#troubleshooting)

> [!WARNING]
> Some character names and spoken Hinglish lines contain strong language, including profanity. Preview the clips under **My Locker → Sounds** before sharing with a younger audience. The sound toggle mutes audio. Character names and on-screen dialogue remain visible.

## Quick start

1. Download the repository and extract it. If you have the V20 deployment ZIP, extract that instead.
2. Open **index.html** in a modern browser. If you downloaded the standalone V20 HTML file, you can open it directly.
3. Pick a character and choose **Solo**. For a quick first game, select **Classroom**, **1 over**, **Lunch break** and **Principal & teacher**.
4. Go to the toss. The winner chooses whether to bat or bowl first.
5. Watch the run-up. The delivery starts automatically. Tap the meter when the white marker reaches green.

Want to learn the timing first? Choose **Practice → Bat** or **Practice → Bowl** for unlimited deliveries.

### Run a local server

No package installation or build step is required. If you have Python 3, run this command from the folder containing the game.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

On Windows, you can use `py -m http.server 8000 --bind 127.0.0.1`. Open [the local game](http://127.0.0.1:8000/) on that computer. Press **Ctrl+C** in the terminal to stop the server.

For friends on other devices, share an HTTPS deployment. The local address above only works on your own computer.

## Game modes

| Mode | Players | How it works |
| --- | --- | --- |
| Solo | 1 | Play both innings against the computer. Win to unlock harder levels. |
| Local | 2–6 | Select the roster, draw captains and share one device. A keyboard makes simultaneous batting and bowling easier. |
| Online | 2–6 | Join from separate devices. Each player sees controls for their current role. |
| Watch | Up to 4 spectators | Enter a room code and choose **Watch** to follow the match. |
| Practice | 1 | Repeat batting or bowling without an innings limit. |

Solo difficulty progresses from **Lunch break** to **Free period** to **Last bench**. Multiplayer also supports a **Best of 3** cup. The first team to win twice takes the cup.

## Controls

| Action | Touch or mouse | Keyboard |
| --- | --- | --- |
| Aim a shot | Swipe or drag across the pitch before release | Use the mouse or trackpad |
| Cycle batting style | Tap the shot name | A or Left Arrow |
| Change delivery | Tap the delivery name before release | D or Right Arrow |
| Stop your meter | Tap your meter | Space in Solo or Online |
| Stop separate Local meters | Tap the corresponding meter | F to bat, J to bowl |
| Choose fielding cover | Select left or right | Left or Right Arrow when fielding online |
| Dive or catch | Tap the fielding button after release | Use the on-screen button |
| Run | Tap once for each run, up to three | F or Space |
| Stop requesting runs | Tap **Hold** | Use the on-screen button |
| Return the ball | Tap **Throw** once the ball is collected | J |
| Review an eligible wicket | Tap **DRS** before time expires | R |
| Respond to a school event | Follow the two on-screen prompts | Left / Right, A / D or F / J |
| Pause or resume offline | Tap the pause button | P |

### Batting

Swipe up for a **drive**, sideways for a **pull**, diagonally backward for a **helicopter** shot or straight backward for a **scoop**. You can also tap the shot button and focus on timing. Drives restore stamina. Repeated power shots can narrow the green zone.

| Timing | Batting outcome |
| --- | --- |
| 🟢 Green | Always six runs, even against green bowling. |
| 🟠 Orange | A scoring opportunity. Bowling, shot choice, venue rules and fielders can change the outcome. Be ready to run. |
| 🔴 Red or missed input | Usually a wicket. A dropped catch or successful review can change the decision. |

### Bowling

V20 uses **one delivery button**. Tap it to cycle through Fast, Slower, Yorker, Spin and Bouncer. The game handles line, length and swing, and remembers each bowler’s selection for the round. When the ball is released, the button disappears so you can concentrate on the meter.

In Solo, green bowling gives you a wicket opportunity. In multiplayer, both timing results matter. A batter who hits green still scores six.

### Fielding and running

Cover the side indicated during the run-up, then dive after release. A good stop can keep the ball in play. Once the designated fielder collects it, throw quickly to beat the runner.

The batter can request up to three runs. **Hold** prevents further attempts. If the return reaches the wicket while a run is unfinished, the batter is run out. Completed runs still count.

## Online rooms

### Host a match

1. Open **Online → Create room**.
2. Choose the ground, weather, overs and school events. Enable **Best of 3** if you want a cup.
3. Select **Save & open lobby**. Share the 12-character code or the invite link privately.
4. Wait for everyone to join before choosing **Draft teams**.
5. Two randomly selected captains take turns picking teammates for Gold and Blue. With two players, the game goes straight to the toss.
6. Keep the host tab open and active for the entire match.

### Join or reconnect

Open the same V20 deployment, select **Online**, enter the code and choose **Join room** or **Watch**. An invite link can prefill the code. New players must join before the draft.

If the network drops, leave the tab open while the game retries. If needed, refresh **the same tab**. The game can restore a recent seat or host snapshot from session storage. Recovery is best effort. Closing the tab, clearing storage, switching browsers or leaving the room can prevent it. There is no automatic transfer to a new host.

**Voice chat is optional.** Tap the microphone control to request permission. You can play with the microphone off. Use headphones to reduce echo.

## Match rules

- Each over contains **six deliveries**. Choose **1–12 overs per side**. The minimum rises to two overs for 3–4 players and three overs for 5–6 players.
- Solo and 1v1 innings end at **three wickets** or the ball limit. In larger games, each batter gets one turn. A wicket or the end of that batter’s share brings in the next player.
- Bowlers rotate after every complete over. Other members of the defending team field. A successful chase can end the match before everyone plays.
- The chasing side wins as soon as it passes the first innings score. Equal final scores produce a tie.
- Each side can request one review per round on eligible wickets. Run-outs cannot be reviewed.
- The scoreboard shows runs, wickets and balls. Team results also include individual runs, wickets and fielding stops.

### Grounds and weather

| Ground | Special rule or feature |
| --- | --- |
| Classroom | Board hits score six. Desks can keep the ball in play. |
| Chemistry lab | A pull worth four can become six. |
| Library | Green timing still scores six. |
| School bus | A drive worth two can become four. |
| Corridor | A straight drive worth four can become six. |
| Playground | A scoop worth four can become six. |
| Rainy classroom | Dropped catches can roll for four. |
| Farewell | The last scheduled ball doubles eligible non-green runs. Green stays at six. |

Choose **Winter morning**, **Monsoon**, **Golden hour** or **Changing weather**. Changing weather cycles every two deliveries.

### Classroom surprises

With **Principal & teacher** enabled, the principal normally visits after ball two of the first innings. Sit down, clear the desk and open the book. The teacher can arrive after ball two of the chase if the match is still going. Hide the equipment or follow the escape prompts. You have five seconds after the warning. Getting caught costs two runs.

The first six on a ground with windows triggers a glass break and a classmate’s reaction. The Corridor and Playground have no breakable windows. Each pane breaks only once per round.

## Characters and settings

The six characters are **Don**, **Lola**, **Kalua**, **Chinnar**, **Bokachod** and **Chotu**. Their skills cover power, timing, pace, spin, distraction and catching. Select a player and open **My Locker** to read their skill tip, set a nickname, add a photo or check rivalry records.

- **Sounds** has separate levels for commentary, effects, conversations and cheers. Preview the principal, teacher, window break and match reactions here. Custom conversation clips last until the tab reloads.
- **Graphics** offers Auto, Low, Medium, High and Ultra. Start with Auto. Try Low if the meter stutters or your phone heats up.
- **Guide** explains the controls in the game. The sound and fullscreen buttons are available from the game screen.

## Deployment

Keep the repository root simple.

| File | Purpose |
| --- | --- |
| [index.html](./index.html) | Complete game with embedded CSS, JavaScript, graphics and audio |
| README.md | This guide |

If you have the standalone HTML download, rename it to **index.html**. If you have the Vercel ZIP, extract its **index.html**. Commit one copy of the game alongside this README. Uploading only the ZIP will leave the site without a start page.

### GitHub Pages

1. Create a GitHub repository and commit both files to the root of your main branch.
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select your main branch and **/ (root)**, then save.
4. When publishing finishes, open the site URL shown by GitHub. Share that URL with players.

### Vercel

1. Import the GitHub repository into Vercel as a new project.
2. Use the directory containing **index.html** as the project root. Use the **Other** framework preset and serve the static root directly. No build command or environment variables are required.
3. Deploy, then open the HTTPS URL on two devices. Create a room on one and join from the other.

Both hosting options serve the game files. The **host player’s browser** runs the match. Online play also depends on an external message relay.

## How the game works

The project uses plain HTML, CSS and JavaScript. Search for these functions inside **index.html** to find the relevant code.

| Area | Starting points | Responsibility |
| --- | --- | --- |
| Setup and teams | `setup17`, `drawTeams`, `beginRound` | Match settings, captains, innings and score initialization |
| Match logic | `scheduleBall`, `act`, `score`, `advance` | Timed deliveries, input validation, scoring and phase changes |
| Timing and movement | `pointerAt`, `grade`, `deliveryPoint`, `solveFlight` | Meter position, timing zones, bounce, drag and collisions |
| Rendering | `launch3D`, `runMatch`, `frame` | WebGL scene, animation loop and Canvas 2D fallback |
| Audio | `playClip`, `resultAudio20`, `scheduleTeacher17`, `roomTick16` | Web Audio scheduling, event voices and classroom conversations |
| Networking | `transport`, `send`, `acceptCue`, `reload19` | Room messages, host updates, timing cues and recovery |

The scoring logic determines the cricket result, then the physics code animates the ball. This keeps the green-six rule consistent across devices. Audio and visual cues share match timestamps, but device latency and slow networks can still affect playback.

### Network and privacy

- Solo, Local and Practice use the bundled game assets. Online rooms connect to the public EMQX MQTT relay at `wss://broker.emqx.io:8084/mqtt`.
- Room messages use AES-GCM with a key derived from the room code. Anyone with the code or invite link can derive that key. Treat it as private and use rooms with people you trust.
- Optional voice chat uses WebRTC and Google’s STUN service at `stun:stun.l.google.com:19302`. Some networks block direct voice connections.
- The browser stores preferences, profiles, progression and rivalry records in local storage. Session storage holds room credentials and recovery data. Nicknames and profile pictures are shared with room participants.
- This is a casual game with a player-hosted match. It has no dedicated authoritative server or account-based access control. Keep room codes, personal photos and browser storage out of public bug reports.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| GitHub shows the README instead of the game | Open the published Pages URL. Confirm that lowercase `index.html` is at the publishing root. |
| A friend cannot join | Check that both devices use V20, the host tab is active, the code is correct and the draft has not started. Try another network if the relay is blocked. |
| No audio | Tap inside the game to activate audio. Check the sound toggle, device volume and **My Locker → Sounds → Commentary**. Try a preview. |
| The meter is missing | Check the current role. Online fielders and spectators do not receive a batting or bowling meter. |
| The game feels slow | Select Low graphics, close extra tabs and try a browser with hardware acceleration enabled. |
| No principal or window break | Enable school events before the toss. For the window, try a green hit in Classroom on a fresh round. |
| Voice chat fails | Use HTTPS, grant microphone permission and check the network. The match can continue without voice chat. |

## Testing and contributing

Before sharing a change, try a one-over Solo match, a Local match and an Online room on separate devices. Check the green six, the third-wicket switch, a fielding throw, school events, sound previews and reconnecting in the same tab. Test portrait and landscape layouts.

For a bug report, include the game version, browser, device, mode, ground, innings, ball number and steps to reproduce. Describe what happened and what you expected. For a pull request, include the controls or rules affected and the devices you tested.

## License

No license is included in the V20 game package. The project owner has not specified reuse or redistribution terms.
