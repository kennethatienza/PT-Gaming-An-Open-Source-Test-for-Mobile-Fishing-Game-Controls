# PT Gaming: An Open-Source Test for Mobile Fishing Game Controls
> A fish game on a phone can react to a touch in ways that seem odd. The fault may lie in **the way the screen deals with taps** rather than the fish. A small test can show how a web page **tracks taps, drags and when each touch ends**.

<img width="1536" height="1024" alt="Retro arcade comic for mobile fishing controls" src="https://github.com/user-attachments/assets/13ee40e2-c6f9-4780-ac68-8ebc00175b61" />
<br>
<br>

The **[PT Gaming](https://ptgamingph.ph/)** site describes arcade games, but **does not supply the source code for their controls**. This guide for Filipino adults aged **21 and up** uses a test that keeps data locally. **It uses no cash, bets or prizes, and it does not test any firm's own game code.**

## What the Small Test Is Designed to Measure

The test treats a touch as a set of events that can **start, move and end**. Each event has a type and an **ID that links it to one finger or input tool**. The code uses that ID to keep track of **one active touch at a given time**.

A touch starts when a finger goes down and **ends when that same finger leaves the screen**. A drag starts in the same way but adds **move events while the finger stays in contact**. The test keeps these events apart so **a drag does not count as a new start**.

The sample uses a **plain test pad** in place of fish, shots and other game art. The pad lets a tester study the input path without the noise of sound or moving targets. **This means that the test cannot tell how a real fish game deals with hits or scores.**

## Why Touch Coordinates Need a Shared Frame of Reference

A phone browser reports the touch spot in web units **relative to the visible page area**. The code reads **the bounds of the pad** to find its top edge and left edge. It then takes those values away from the touch spot to find a point relative to it.

The next step **divides each gap by the width or height of the pad** in web units. The result ranges from **zero to one on each axis** when the touch stays inside the pad. A point at the center should give **one half on each axis**, even after a size change.

## How to Run the Test Without Extra Software

The code below forms a small web page that can be saved as a plain text file. A tester can save it as **test.html** and open it in a browser with **pointer events**. No game engine is needed, so the test can run **without a build step or server**.

The pad shows the **touch state and the number of starts, ends and cancels** it has logged. A tester can **press the pad, move a finger and lift it** to see those values change. The **built-in checks test the state rules with sample events** when the page first loads.

The sample uses the **CC0 terms** so others can reuse the code or build their own checks. A public copy should include **the full legal text in a file that sets out those terms**. The code stands on its own and **does not contain any parts from a named fish game**.

**Source Code — Mobile Touch Control Test**

```html
<!DOCTYPE html>
<!-- SPDX-License-Identifier: CC0-1.0 -->
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width, initial-scale=1">
<title>Mobile Touch Control Test</title>

<style>
  body {
    font: 16px system-ui, sans-serif;
    max-width: 640px;
    margin: 24px auto;
    padding: 12px;
  }

  #pad {
    height: 240px;
    background: #14536b;
    color: white;
    border-radius: 12px;
    display: grid;
    place-items: center;
    touch-action: none;
    user-select: none;
  }

  pre {
    padding: 16px;
    background: #e8f4f8;
    white-space: pre-wrap;
  }
</style>
</head>

<body>

<h1>Mobile Touch Control Test</h1>
<p>Local test only. No accounts or stakes.</p>

<div id="pad">Touch and drag here</div>
<pre id="output"></pre>
<p id="checks"></p>

<script>
const fresh = () => ({
  id: null,
  x: 0,
  y: 0,
  starts: 0,
  ends: 0,
  cancels: 0
});

function step(s, type, id, x = s.x, y = s.y) {
  if (type === 'start' && s.id === null)
    return { ...s, id, x, y, starts: s.starts + 1 };

  if (s.id === null || s.id !== id) return s;

  if (type === 'move')
    return { ...s, x, y };

  if (type === 'end')
    return { ...s, id: null, x, y, ends: s.ends + 1 };

  if (type === 'cancel')
    return { ...s, id: null, cancels: s.cancels + 1 };

  return s;
}

function point(x, y, r) {
  return [
    (x - r.left) / r.width,
    (y - r.top) / r.height
  ];
}

function selfTest() {
  const a = step(fresh(), 'start', 1, .5, .5);
  const b = step(a, 'move', 1, .7, .4);
  const c = step(b, 'end', 1, .8, .3);
  const d = step(a, 'cancel', 1);

  return [
    a.id === 1 && a.starts === 1,
    b.x === .7 && b.y === .4 && b.starts === 1,
    step(a, 'start', 2) === a,
    step(a, 'move', 2) === a,
    step(a, 'end', 2) === a,
    step(a, 'cancel', 2) === a,
    c.id === null && c.ends === 1 &&
      c.x === .8 && c.y === .3,
    d.id === null && d.cancels === 1 &&
      d.ends === 0,
    step(c, 'end', 1) === c,
    step(d, 'cancel', 1) === d,
    point(60, 45, {
      left: 10, top: 20,
      width: 100, height: 50
    }).every(v => v === .5),
    point(120, 0, {
      left: 10, top: 20,
      width: 100, height: 50
    }).every((v, i) => v === [1.1, -.4][i])
  ];
}

const pad = document.querySelector('#pad');
const output = document.querySelector('#output');
let state = fresh();

function render() {
  output.textContent = [
    `Active: ${state.id !== null}`,
    `Pointer ID: ${state.id ?? 'None'}`,
    `X: ${state.x.toFixed(3)}`,
    `Y: ${state.y.toFixed(3)}`,
    `Starts: ${state.starts}`,
    `Ends: ${state.ends}`,
    `Cancels: ${state.cancels}`
  ].join('\n');
}

function coordinates(e) {
  return point(
    e.clientX, e.clientY,
    pad.getBoundingClientRect()
  );
}

pad.addEventListener('pointerdown', e => {
  if (state.id !== null || e.button !== 0) return;

  const [x, y] = coordinates(e);
  state = step(state, 'start', e.pointerId, x, y);

  try {
    pad.setPointerCapture(e.pointerId);
  } catch {
    state = step(state, 'cancel', e.pointerId);
  }

  render();
});

pad.addEventListener('pointermove', e => {
  const [x, y] = coordinates(e);
  state = step(state, 'move', e.pointerId, x, y);
  render();
});

pad.addEventListener('pointerup', e => {
  const [x, y] = coordinates(e);
  state = step(state, 'end', e.pointerId, x, y);
  render();
});

for (const type of ['pointercancel', 'lostpointercapture']) {
  pad.addEventListener(type, e => {
    state = step(state, 'cancel', e.pointerId);
    render();
  });
}

document.addEventListener('visibilitychange', () => {
  if (document.hidden && state.id !== null) {
    const id = state.id;
    state = step(state, 'cancel', id);

    if (pad.hasPointerCapture(id))
      pad.releasePointerCapture(id);

    render();
  }
});

const results = selfTest();
const passed = results.filter(Boolean).length;

document.querySelector('#checks').textContent =
  `State checks: ${passed}/${results.length}`;

render();
</script>

</body>
</html>
```

*Original demonstration code dedicated under CC0 1.0 Universal. The twelve automated checks validate state transitions and coordinate calculations, not physical touchscreen performance or input latency.*

## What Should Happen During a Drag or Touch Cancel

A drag can leave the pad before the finger comes up, which can cause **lost end events**. **Pointer capture** lets the pad get events for that finger while the drag moves past its edge. The pad can **clear the active state when the finger lifts or the touch is lost**.

The browser may also send a **cancel event** when the system takes control of a touch stream. The code clears the state on that event and **when the pad loses its pointer capture**. **A shift to a hidden tab clears the state** so the next touch can start afresh.

## How the Test Handles More Than One Finger

A second finger can touch the pad while the first one still has control of its state. The sample **ignores that start until the first touch ends or its stream is cut off**. This rule helps avoid a change of control that could look like a fault in the pad.

This rule means that **a move or end from the second finger should not clear the first**. Each event must match the **active ID** before the code uses it to change the state. The built-in checks cover this case as well as **a valid start, move, end and cancel**.

Some games let two fingers control two parts of the screen, but this test does not. Those games would need **a set of active IDs and rules for which control owns each touch**. **The sample cannot prove that a game with more than one control works well on phones.**

## What Real Phone Checks Can Add to the Results

A laptop browser can help test the code, but **it does not replace a real phone**. A run on a phone can show how the test behaves with **real touches and screen changes**. The tester should note **the phone model, the browser version and the way the screen was held**.

A run in **wide and tall screen modes** can reveal faults that a fixed view might hide. A test near the pad edge can also show **if the browser takes over the touch**. A failed check should be logged with **the steps that led to it, not just a score**.

**Manual Mobile Test Cases**

| Test Action | Expected Result |
|---|---|
| Touch the center | Active state; coordinates near **0.5, 0.5** |
| Drag across the pad | **Coordinates change without another start** |
| Lift the finger outside the pad | Active state clears; ends increase by one |
| Add a second finger | **Original pointer retains control** |
| Switch tabs during an active touch | **Active state clears; cancels increase by one** |
| Rotate the phone and start again | Coordinates use the pad's current dimensions |

*Expected results for this demonstration only. Coordinates may fall outside the zero-to-one range when a captured pointer moves beyond the pad. These are manual test expectations, not measured results from physical phones.*

## Where the Test Stops and Game Rules Begin

The test tracks touch events but **does not measure the time from touch to a drawn frame**. A true delay test would need a way to **match input to the change on screen**. **The time it takes for data to reach a remote game server is outside this test.**

A pass means that the sample met **its own state rules in the checks that were run**. **It does not prove that a real game will deal with a touch in the same way.** It says nothing about **game odds, cash returns or whether a game has been approved for use**.

The **[PT Gaming fishing games](https://ptgamingph.ph/fishing/)** page describes mobile play, but **it does not publish touch test data**. A tester can share the steps, test file and results **without sharing account or cash data**. A clear record of those steps can help a team find and fix a touch fault.
