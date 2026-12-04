Kavin Chezhiyan (kavinc): Individual Writeup
1. What changed from the spec, and why?

Party needed getMissedAt() and an arrival time, because the 15-minute no-show rule has to know when a party missed, not just whether. We built the GUI in Deliverable 3 instead of after the MVP, and moved its pop-ups from GuiController into GuiView, since opening a window is view work. We also dropped wait-time quotes to spend the time on no-shows and tests, and because with two controllers they'd have been written twice.

2. What does "separation of concerns" mean to me now, versus Week 10?

At Week 10, I thought it meant putting the model and view in different classes and not printing from the model. Our scope only got a Meets for that split. Now I think of it as each class answering one question. Waitlist owns every rule and doesn't know a screen exists, views only read copies of the line, and only controllers change it.

3. Where did keeping the model and view apart pay off?

The GUI needed no model changes; it was just a second view on the same Waitlist. For no-shows, LinkedQueue didn't change, and TextView changed by one menu line. It also made testing easy. Our 105 model tests never create a view, and because Waitlist takes its clock as a LongSupplier, we tested the 15-minute rule with a fake clock.

4. What did adding the D4 feature reveal about the design, and what would I draw differently?

Our D3 prediction held: no-shows touched six of seven classes, each where we said it would. The only surprise was getMissedAt(). The bigger lesson was that every feature gets written twice, because we have two controllers. If I started over, I'd draw one shared class, WaitlistActions, that both controllers call. It would return a result like "duplicate" or "moved to back," and each controller would only turn that into its own message.

5. Where did MVC feel like overhead, and how did we handle it?

In the controllers. handleNoShow(), the expiry check and the add validation exist in both WaitlistController and GuiController. We shared what we could: the GUI reuses WaitlistController.parseSize. Pop-ups were also awkward. A Yes/No before seating feels like controller logic, but it's a window, so confirmSeat lives in GuiView while the controller makes the decision.

6. How did my approach to GenAI shift across all three projects?

Across the three projects, I moved from asking Claude to produce work to using it mostly to check work. In Priotask, I asked it for whole sections, and it invented classes we hadn't planned and wrote tests in the wrong style, which taught me not to trust its output without checking it. In Pure21, I gave it our own design to match, and we caught a test that passed on broken code. In TableReady, I mainly used it to review our code against our spec and check whether everything made sense together: whether Waitlist matched our method signatures, and whether it would work with Party and LinkedQueue once my teammates finished them. It also helped with test cases, and it created skeletons of the classes I needed that my teammates hadn't written yet, so I could keep working and run my tests. It went well when it planted bugs to check our tests; all 24 were caught. It went poorly when its own test runs missed a failure that only Eclipse caught, so now I always run everything myself.
