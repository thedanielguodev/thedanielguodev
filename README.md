# Daniel Guo

I build software, embedded systems and drones, and I study how AI models behave when they have to estimate something they were not shown.

<br>

## Selected work

### Shepard

A drone system meant to help one shepherd keep a flock of about 200 sheep inside its grazing area. GPS collars report over an authenticated LoRa link, a ground station decides whether a boundary has really been crossed, and a person approves every launch. The dispatch logic runs against ArduPilot's flight simulator, and the collar radios work on the bench. The aircraft is assembled but has not flown, and nothing has been tested with animals.

Python · C++ on ESP32 · MAVLink · ArduPilot<br>*Private while in development*

### Baseline

Turns a phone video of tennis or pickleball into a written coaching report. Most of the engineering goes into restraint: each shot is logged with a timestamp before any advice is written, claims that contradict the log are rejected, and a side or spin call that two readings disagree on is marked unclear.

React · Node.js · Cloudflare Workers and D1 · Gemini<br>[baselinecoach.app](https://www.baselinecoach.app)

### Bigger Fires, Stronger Correlations?

My paper on how AI estimates the link between wildfire and homelessness in California. I gave three AI models the fire history of the state's 44 homelessness regions and compared their guesses to the actual data. One model's average was almost exactly right, but it guessed higher for places with more buildings destroyed, which the data doesn't show. A good average can hide a wrong regional pattern.

Python · D3 · MapLibre<br>[abstract and interactive map](https://research.danielguo.xyz) · [code and data](https://github.com/thedanielguodev/wildfire-homelessness-ai)

<br>

## Smaller projects

- [**Claude Usage Widget**](https://github.com/thedanielguodev/ClaudeUsageWidget): a native macOS menu bar app and desktop widget for Claude.ai usage limits. Swift and WidgetKit. Unofficial.
- [**Mitosis**](https://github.com/thedanielguodev/mitosis): a cell-division lesson for the browser or a VR headset, with hand-written Three.js models.
- [**Learnology**](https://github.com/thedanielguodev/learnology): a prototype for learning health vocabulary in English, Spanish and Chinese.

<br>

## Working with

**Languages** &nbsp; Python, JavaScript, TypeScript, Swift, C++ for microcontrollers<br>
**Systems** &nbsp; ESP32, LoRa, MAVLink, ArduPilot SITL, Cloudflare Workers, SQLite and Postgres<br>
**Interested in** &nbsp; autonomy with a person in the loop, evaluating language models, tools that show their evidence

<br>

[danielguo.xyz](https://www.danielguo.xyz)
