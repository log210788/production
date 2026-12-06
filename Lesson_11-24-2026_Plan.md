# Lesson 08 Plan — Bárbara G.: Panic-Proof Technical Interview & Angular/TS Simulation
- **Date:** Tuesday, November 24, 2026 • **50 minutes**
- **Interactive Study Lab:** [lesson-08-technical-interview-sim.html](./lesson-08-technical-interview-sim.html) ([Live on GitHub Pages](https://log210788.github.io/production/lesson-08-technical-interview-sim.html))
- **Preply Canvas Kit:** [Lesson_11-24-2026_Preply_Canvas.md](./Lesson_11-24-2026_Preply_Canvas.md)
- **Prerequisite / Companion:** Builds on [Lesson 07](./Lesson_11-20-2026_Plan.md) (`lesson-07-js-angular-prep.html`) with **all-new** JS/TypeScript/Angular drills and directly tackles Bárbara's #1 fear from Nov 18: *"I've never done a technical interview before... I'm really good talking, but I'm not really good programming... and it's in a different language."*

---

## Facilitator Rules (For Louie — No Angular Expertise Needed!)
1. **Weaponize Her Superpower:** Bárbara is a natural communicator. Today's goal is to prove to her that **talking clearly through your reasoning** is 50% of a junior technical interview.
2. **Use the 5-Second Rule:** After asking a question, stay silent for 5 full seconds so she can breathe and use her **Panic-Proof Phrases** instead of apologizing.
3. **Ban Self-Deprecation:** If she says *"I'm not good at programming"*, gently buzz her and ask her to reframe using: *"I haven't used that exact API recently, but conceptually..."*
4. **Enforce the 3-Point Rule:** Every technical explanation should hit:
   - **1. Definition** (1 crisp sentence)
   - **2. Why it matters** (engineering purpose / bug it prevents)
   - **3. Real example** (Sopra Steria or her DAW strategy game)

---

## 00–05 min | Quick Warm-Up & Nov 18 Phrasing Cement (5 mins Max)
*Paste **Canvas Block 1**. Clear 4 high-value polishes from Nov 18 in 3 minutes, then check in on her December referral status:*
1. *"I was in like a **grant**"* → **"...a work-study grant / student assistantship."**
2. *"Do a **colloquial** after the movie"* → **"Host a post-screening Q&A / round-table discussion."**
3. *"Pay for my brother **mortgages**"* → **"Pay off my brother's mortgage."**
4. *"My friend is looking forward to **collocate** me"* → **"My friend referred me internally / put in a good word for me."**
- **Quick Check-In (2 mins):** *"Any update from your friend on the December Junior Frontend role? Have you had a chance to look at Lesson 07's study lab?"*

---

## 05–17 min | Part 1: Panic-Proof Technical Speaking Toolkit (Tab 1)
*Open **Tab 1 (`1. Panic-Proof Toolkit`)** in `lesson-08-technical-interview-sim.html` & paste **Canvas Block 2**.*
- **Core Mindset Shift (3 mins):** Junior technical interviews do **not** expect you to be a human compiler. They test how you **think**, **clarify**, and **stay calm when you don't know**.
- **Drill the 4 Panic-Proof Phrases (5 mins):** Have Bárbara read and customize each phrase out loud so it feels natural in her voice:
  1. **Buy Thinking Time:** *"Let me break this down step by step before I answer."*
  2. **Clarify Constraints:** *"Before I jump in, should this handle empty or null values?"*
  3. **Reason When Stuck (No Apologizing!):** *"I don't recall the exact syntax off the top of my head, but conceptually what we need is..."*
  4. **Compare Trade-Offs:** *"Option A is simpler to read, whereas Option B scales better if the list grows."*
- **Mini Drill (4 mins):** Ask her a deliberately tricky question (*"How would you implement WebSocket reconnection with exponential backoff?"*). Her job is **not** to know the code—her job is to use **Phrase 1 + Phrase 3** calmly in 30 seconds!

---

## 17–30 min | Part 2: Fresh JS & TypeScript Live Debugging Drills (Tab 2)
*Switch to **Tab 2 (`2. JS & TS Drills`)** & paste **Canvas Block 3**. Have her narrate what the code does **line by line** before revealing the hint/answer.*

1. **Drill 1 — Array & Object Immutability (`users.push` vs. Spread):**
   - **Prompt:** *"In Angular/reactive UIs, why might `this.users.push(newUser)` fail to update the screen, and how do we fix it?"*
   - **Answer Key (For Louie):** Mutating the array in place keeps the **same memory reference**, so change detection (`OnPush` / Signals) may not notice anything changed. Fix: create a new array reference with spread: `this.users = [...this.users, newUser];` (or `.map()` / `.filter()` for updates/deletes).
   - **Green Flags:** Mentions "reference" vs. "new array", explains clearly without rushing.

2. **Drill 2 — TypeScript Null Safety (`?.` Optional Chaining & `??`):**
   - **Prompt:** *"Look at `getCityLabel(user: User | null)`. Where could this crash at runtime, and how do you make it safe?"*
   - **Answer Key (For Louie):** `user.address.city.toUpperCase()` crashes with `Cannot read properties of null/undefined` if `user` or `address` is missing. Fix: `user?.address?.city?.toUpperCase() ?? 'Unknown city'`.
   - **Green Flags:** Asks *"What should it return if the city is missing?"* (Clarifying first!).

3. **Drill 3 — Async Loading Spinner (`try / catch / finally`):**
   - **Prompt:** *"A user clicks Save, the API fails, and the loading spinner spins forever. Why?"*
   - **Answer Key (For Louie):** `this.isLoading = false` was only placed after `await api.save()` inside `try`, so when an error is thrown it jumps straight to `catch` and skips turning off the spinner. Fix: put `this.isLoading = false;` inside a `finally { ... }` block so it **always** runs.

---

## 30–43 min | Part 3: Fresh Angular & Stage 1/3 Bridge (Tabs 3 & 4)
*Switch to **Tab 3 (`3. Angular & Architecture`)** and **Tab 4 (`4. Pitch & Scorecard`)** & paste **Canvas Block 4**.*

1. **Angular Question 1 — `@Input()` / `@Output()` vs. a Shared `Service`:**
   - **Answer Key (For Louie):** Use `@Input()` (parent → child) and `@Output()` (child → parent) for **direct parent-child** communication so components stay reusable. Use an **injectable Service** (often with Signals or RxJS `BehaviorSubject`) when **distant/unrelated components** need to share state (e.g., logged-in user, shopping cart).
2. **Angular Question 2 — Why `@for (...; track item.id)` / `trackBy` Matters:**
   - **Answer Key (For Louie):** Without `track` / `trackBy`, if one item in a 100-item list changes, Angular may destroy and re-create **all 100 DOM nodes**. Tracking by a unique `id` lets Angular update **only the changed item**—much faster and preserves input focus/animations.
3. **Stage 1 & 3 Curveball — 60-Second "Why Junior Frontend + Why You?" Pitch + 2 Smart Questions:**
   - Have her deliver a calm 60s pitch connecting **Film Art Direction (deadlines, cross-team communication, visual UX eye)** + **Sopra Steria (Angular/TS)** + **DAW Strategy Game**.
   - Practice asking **2 smart questions** at the end of the interview (e.g., *"What does the onboarding and code-review process look like for a junior developer in the first 90 days?"*).

---

## 43–50 min | Silent-Scribe Debrief, Scorecard & 2-Min Micro-Homework
*Paste **Canvas Block 5** and fill out the interactive **Scorecard** on Tab 4 together.*
- **Ask Bárbara first:** *"Which part felt easiest? Which moment made you want to panic—and did the phrases help?"*
- **Score 1–5 on:** Clarifying First • Thinking Aloud • Panic-Proof Composure • Technical Clarity.
- **Under-2-Minute Micro-Homework:** Send a **60-second voice note** on Preply answering: *"Why should we avoid mutating arrays directly in Angular, and how do we update a list safely?"* using the **3-Point Rule** (Definition → Why → Example).

---

## 🎬 Fun Activity (8–10 mins — Tab 5): "Debug the Movie Set!"
*Use this as a high-energy **brain break** in the middle of the lesson OR as a fun **last-10-minute closer** (combining her Film Art Direction background with today's JS/Angular concepts!).*
1. **Round 1 — Explain Tech Like a Film Director (4 cards, 30s each):**
   - Bárbara draws a card on Tab 5 and explains the scary tech concept to a confused Movie Director using a **cinema metaphor** (before peeking at the hint!):
     - **Memory Leak (`ngOnDestroy`):** Leaving the fog machine / boom mic running after the scene wraps.
     - **Array Immutability (`[...users, newUser]`):** Shooting a clean Take 2 on a fresh reel instead of painting over Take 1.
     - **`trackBy` / `track item.id`:** Giving 100 movie extras call-sheet IDs so you don't fire & re-hire all 100 when 1 extra changes their hat.
     - **`try / catch / finally`:** Making sure the red *"FILMING IN PROGRESS"* light turns off even if an actor forgets their line.
2. **Round 2 — "Save the €50M Film Shoot!" (2-Min Improv Roleplay):**
   - Louie plays a panicking Movie Director whose digital clapperboard app froze on `null` and whose loading spinner won't stop. Bárbara calms him down in **45 seconds** using **2 Panic-Proof Phrases** and explains the fix in plain English.

---

## 🎭 Fun Activity 2 (Tab 6): "Who Am I?" — Cinema & Tech Edition (8–10 mins)
*Builds on her love of Cinema 20 Questions from Nov 18—now with both a **🎬 Cinema Deck** and a **💻 Frontend/Angular Tech Deck**!*
- **How to Play:**
  1. Choose **🎬 Cinema Deck** (*Bruce Wayne / The Batman*, *Thanos*, *Tony Stark*, *Paul Edgecomb / The Green Mile*) or **💻 Tech Deck** (*Optional Chaining `?.`*, *Spread Operator `...`*, *`try / catch / finally`*, *`ngOnDestroy`*, *`@Input() / @Output()`*, *`trackBy`*).
  2. Click **Draw Secret Card** (use **🙈 Hide** if screen-sharing, or let Bárbara draw and you guess!).
  3. The guesser has **10 Yes/No Questions** to figure out *"Who Am I?"* (with 3 progressive clues if stuck).
  - **English Target:** Clean Yes/No question formation (*"Am I...?"*, *"Do I...?"*, *"Would you use me when...?"*).
