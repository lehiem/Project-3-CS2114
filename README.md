# TableReady

Group 96 · Harrison, Kavin, Lehiem · CS 2114 Project 3, Deliverable 5 (Final Build)

TableReady is a waitlist for walk-in parties at a restaurant host stand. The host can add a party, view the line, peek at who's next, seat the next party, change a waiting party's name or size, and restart the night. Parties are seated first come, first served from our own linked queue, `LinkedQueue<Party>`, which holds up to 50 parties.

Our D4 change feature is **no-shows**. When the party at the front doesn't answer, the host marks it, and it moves to the back of the line once. A second miss, or 15 minutes after the first miss, removes it.

The code is split into three packages:

- `tableReady.model`: `LinkedQueue<T>`, `Party` and `Waitlist` (the line and every waitlist rule), plus their tests
- `tableReady.view`: `TextView` (terminal screen) and `GuiView` (window)
- `tableReady.controller`: `WaitlistController` (text menu) and `GuiController` (window buttons), each with its own `main`, plus `WaitlistControllerTest`

Nothing in `tableReady.model` imports from the view or controller packages.

## How to compile and run

**Setup:** Import the project into Eclipse. The tests extend `student.TestCase`, so the `CS2-Support` project must be in your workspace and on the build path (right-click the project → Build Path → Configure Build Path → Projects → Classpath → Add → CS2-Support).

**Compile:** Eclipse compiles the project every time you save, as long as Project → Build Automatically is checked. To compile the program from a terminal instead, run this from the project folder (the tests need CS2-Support, so they're left out here):

```
javac -d bin src/tableReady/model/LinkedQueue.java src/tableReady/model/Party.java src/tableReady/model/Waitlist.java src/tableReady/view/TextView.java src/tableReady/view/GuiView.java src/tableReady/controller/WaitlistController.java src/tableReady/controller/GuiController.java
```

Then run the text version with `java -cp bin tableReady.controller.WaitlistController` or the GUI with `java -cp bin tableReady.controller.GuiController`.

**Run the tests:** Right-click `src` → Run As → JUnit Test. All 136 tests pass:

| Test class | Tests | What it covers |
| --- | --- | --- |
| `LinkedQueueTest` | 28 | Every queue method, including order after interleaved enqueues and dequeues |
| `PartyTest` | 36 | Every `Party` method, including the no-show constructor and methods |
| `WaitlistTest` | 41 | Every `Waitlist` method, including `markNoShow` and `removeExpiredNoShows` with a fake clock |
| `WaitlistControllerTest` | 31 | Every bad-input case from our scope, plus the N command, fed in as typed text |

The three model test classes build only model objects. They never create a view, a `Scanner` or a controller.

**Run the text version:** Right-click `WaitlistController.java` → Run As → Java Application, then type commands in the Console:

| Key | Command |
| --- | --- |
| A | Add a party (name, then size 1–12) |
| V | View the line |
| P | Peek at who's next |
| S | Seat the next party |
| C | Change a waiting party's name or size (press Enter to keep a value) |
| R | Restart the night (asks y/n first) |
| N | Mark the front party as a no-show |
| E | End the night and quit |

Commands work in upper or lower case. Ending input (Ctrl+Z on Windows, Ctrl+D on Mac) also quits cleanly.

**Run the GUI:** Right-click `GuiController.java` → Run As → Java Application. Type a name and size and click **Add Party**, or use **Edit Party** (select a row first), **Seat Next**, **Peek Next**, **No-Show**, **Restart Night** and **End Night**. The floor plan on the right is a sample layout only; table occupancy isn't tracked.

## Final build

### Stretch goals

| Stretch goal | Status |
| --- | --- |
| No-shows | Built. It became our D4 change feature. |
| GUI window | Built in Deliverable 3, with a No-Show button added in Deliverable 4 |
| Wait-time quotes | Not built. Our D4 README planned it for the final build, but we spent the time on no-shows and tests instead, and with two controllers it would have had to be written twice. |

### What changed from our spec

| Our spec | What we built | Why |
| --- | --- | --- |
| `Party` has `hasMissed()` and `withMissedAt(long)` | Also `getMissedAt()` and an arrival time | The 15-minute rule needs to know *when* a party missed, not just whether |
| The GUI is a stretch goal, built after the MVP | Built in Deliverable 3, beside the text version | A second view on the same `Waitlist`, with no model changes, showed the model stands on its own |
| Every window belongs to the view | Our first `GuiController` opened its own pop-ups, so we moved them into `GuiView` (`promptNewName`, `promptNewSize`, `confirmSeat`) | Opening a window is view work, not controller work |
| Wait-time quotes as a stretch goal | Not built | See the stretch goals table above |

`LinkedQueue`, `TextView` and `WaitlistController` match the method signatures in our spec, and every bad-input case in our scope is handled without crashing.

### Known limitations

- Neither the GUI table nor the text list (V) shows which parties have already missed a call. The host only sees it in the message when it happens.
- Expired no-shows are removed when the host types a command or clicks a button, not on a timer, so an expired party stays on screen until the next action.
- The GUI has no automated tests. Its handlers are private and open pop-up windows, so we check it by clicking through every button. All of its rules come from model methods and `WaitlistController.parseSize`, which are tested.
- The no-show logic is written twice, once in each controller. Our writeups and slides describe the shared class we would add to fix that.

## Individual writeups

Each member's writeup is in the `writeups/` folder.

## Attribution

| File | Who | How |
| --- | --- | --- |
| `LinkedQueue.java` | Harrison, Kavin | D3: Kavin committed the GenAI-generated skeleton; Harrison wrote every method. D4: unchanged. |
| `Party.java` | Harrison, Kavin | D3: Harrison wrote it. D4: Kavin committed a GenAI-generated skeleton of the no-show methods so `Waitlist` could compile; Harrison replaced it with the real fields, 4-argument constructor and four methods. |
| `Waitlist.java` | Kavin | Kavin wrote it (D3) and its no-show methods (D4) from our spec. Claude reviewed and tested it. |
| `TextView.java` | Lehiem, Kavin | D3: Lehiem wrote it. D4: Kavin added the N menu line |
| `WaitlistController.java` | Lehiem, Kavin | D3: Lehiem wrote it. D4: Kavin added the N command, `handleNoShow()` and the expiry check in `run()` |
| `GuiView.java` | Lehiem, Kavin | D3: Lehiem wrote it. D4: Kavin added the No-Show button, `onNoShow()` and the "1 party" fix. |
| `GuiController.java` | Lehiem, Kavin | D3: Lehiem wrote it. D4: Kavin added `handleNoShow()`, the expiry check and the switch to `WaitlistController.parseSize`. |
| `LinkedQueueTest.java` | Harrison, Kavin | Harrison wrote all 28 tests, including the D4 interleaved-order test. Kavin fixed `testWorksWithLong` in D3 (GenAI-assisted). |
| `PartyTest.java` | Harrison | Harrison wrote all 36 tests, including the 16 no-show tests added in D4. |
| `WaitlistTest.java` | Kavin | Kavin wrote it (D3) and the 12 no-show tests (D4) from our test plan. |
| `WaitlistControllerTest.java` | Kavin | New in D4. Kavin wrote all 31 tests from our scope's bad-input cases. Claude reviewed and ran them. |


## GenAI note

We used Claude for this deliverable:

- **Planning:** we gave it our D3 README, our spec and the D4 instructions and rubric, and made sure we were doing the correct work we had left like said in the previous deliverable's READme.
- **Code:** it helped with the D4 no-show code in `Waitlist`, the N command and No-Show button in both controllers and views, and the two D3 leftovers, checking with our prediction in our D3 Next Steps. It also generated the `Party` skeleton Kavin committed so `Waitlist` could compile; Harrison wrote the real `Party` code.
- **Tests:** it helped write and check the 12 new `WaitlistTest` cases and all of `WaitlistControllerTest`.
- **Checking:** it compiled the project for Java 8 and ran every test with a stand-in for `student.TestCase` that rejects numbers passed as objects, the way CS2-Support does. It broke the new `Waitlist` and controller code on purpose in 16 ways, and the tests caught every one. It also checked Harrison's `Party` against what `Waitlist` calls and broke it in 8 ways; his `PartyTest` caught every one. It ran the text version through the MVP path, no-shows and every bad-input case, and clicked through the GUI on a virtual screen. Kavin then ran all 136 tests in Eclipse with the real CS2-Support library and got a green bar.
- **This README:** it checked over the README from our code, our D3 plan and the rubric, after Kavin made it.
