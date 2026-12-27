# AI build log: Unstuck

Abhinav Madaan, BITS Pilani. Razorpay AI APM Assignment, Track 1: Recover and Grow with AI.

**In short:** I used Claude as a researcher, writer and developer, and made the product calls myself. I dropped its first idea, set the test the next one had to pass, and overruled its main recommendation. Claude wrote the code and the first drafts.

## The decisions that shaped this

### 1. I dropped the AI's first idea
- **AI suggested:** an agent that chases overdue invoices.
- **I asked:** "isnt razorpay already doing this? the point of assignment is to get a new problem right?"
- **What happened:** Claude had checked only a few pages. A wider search found that Razorpay already advertises a Receivables Agent.
- **Result:** we moved from reminding late payers to customers who hold back a whole bill over a small complaint.

### 2. I set a test before committing to the new idea
- **My test:** Razorpay doesn't offer it yet, but bigger companies already do.
- **What the check found:** HighRadius and Esker sell this to large finance teams. I found no public Razorpay feature that does it.
- **Result:** I locked the idea only after that check.

### 3. I overruled the AI on the main product decision
- **The case:** a buyer says 6 boxes were damaged, but his photo shows 4.
- **AI recommended:** accept all 6, so the merchant gets paid faster.
- **I chose:** collect the ₹39,480 nobody disputes now, keep ₹2,520 open, and ask for the missing photos.
- **Why:** the merchant shouldn't give money away without evidence.
- **Result:** the recommendation changed, and the prototype gained a second step where the photos arrive and the rest is settled.

Claude laid out the options and possible reasons. I picked from them, against its own recommendation.

### 4. I chose published evidence over supplier calls
- **AI suggested:** calling one or two suppliers.
- **I chose:** a wide web search for data to back the claims.
- **Result:** the note and deck use published Indian data, such as the 26% of surveyed companies that named invoice disputes as a cause of late payment.
- **The cost:** how a small supplier handles this today is still an assumption, and the note says so.

### 5. I tested the prototype as a first-time user
- **I got stuck on two things:** the "Remember this decision?" screen, and a line about a "draft credit note".
- **Result:** I approved plainer wording for both, and a clear label on the button that only exists for the demo.

### 6. I decided how strict to be with different customers
Claude asked me how three awkward cases should work and gave me options with a catch for each. I chose:
- **The buyer never sends the photos:** ask again after 7 days.
- **He has been a good customer for years:** skip the photos when the amount in doubt is small.
- **He complains on every order:** the merchant works out what to do, not the AI.

**Result:** the first two are now in the prototype. Making the buyer a 5-year customer changes the suggestion. The ₹1,000 limit in the demo is Claude's example figure, and I haven't tested what the right limit is. The third is a design choice and isn't built.

I'm new to fintech, and I told Claude early on that its explanations had too many buzzwords. It started again with a story about Ramesh, a packaging supplier. That story became the example used throughout the submission.

## Tools and models

| Tool | Used for |
|---|---|
| Claude Code desktop app, running Claude Opus 5.6 | Reading the brief, comparing ideas, writing, coding and testing |
| Claude's web search and page-reading agents | Checking Razorpay's public pages, competitors and published data |
| Claude Slides | Pitch deck |

The prototype is one HTML file with no external services. **It does not call an AI model.** The AI output shown in it is scripted.

## Workflow and key prompts

I worked in a loop: Claude proposed, I questioned or chose, and Claude rebuilt and checked.

| Stage | My prompt |
|---|---|
| Understand the brief | "give me a brief about it and then help me figure out which path to choose" |
| Challenge the idea | "isnt razorpay already doing this?" |
| Set the test | "if its good and razorpay doesnt do it yet and its being done by bigger competitors then i'd like to pick it up" |
| Make the product decision | "Suggest collecting ₹39,480 now and keeping ₹2,520 open" (one of Claude's options) |
| Get evidence | "search the web as comprehensively as you want to justify the claims" |

## Who did what

| Area | AI | Me |
|---|---|---|
| Track | Compared both and recommended Track 1 | Chose Track 1 |
| Problem | Proposed ideas and checked competitors | Rejected the first idea and set the test for the second |
| Product | Proposed the flow and screens | Decided what to recommend when the proof is incomplete, and when to skip asking for it |
| Evidence | Found reports and checked figures against their pages | Chose published data over calls |
| Prototype | Wrote the code and ran the checks | Clicked through it and found the confusing parts |
| Note, deck, video script | Wrote the drafts | Supplied the decisions and the reason behind them |

## Checks made

- Claude clicked through the prototype's main paths: the buyer pays, the buyer disagrees, the merchant cancels, the missing photos arrive, no photos come for 7 days, and the buyer is a trusted customer.
- Claude checked the main screens at phone size.
- The 26%, 47% and 8% figures were checked against the pages of the original reports.
- A 2026 regional survey was left out because its text and its chart gave different numbers.

## Known limits and risks

- The "Remember this decision?" box shows how the product would learn. Ticking it changes nothing in the prototype.
- Ramesh, Gupta Stores and their amounts are invented.
- I did no merchant interviews.
- I found no figure for how much money is stuck because of complaints.
- A live AI could misread a message or photo, so the design shows the original evidence and needs approval every time. I haven't tested this with a real model.
- Buyers could complain more often just to delay payment. I'd track complaints per buyer.
- I found no public Razorpay feature that settles these complaints. One may exist that isn't public.

Sources and their limits are in [sources.md](sources.md).
