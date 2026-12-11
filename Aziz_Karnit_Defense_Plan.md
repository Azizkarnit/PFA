# Aziz Karnit - Online Survey Data Collection Web Platform Defense

This document contains the complete structured presentation plan, stage directions, vocal archetype mapping, and synchronized script for Aziz Karnit's PFA defense.

## Section 1: General Presentation (The Dynamic Opening)

**The Walk-On (Before you speak)**
*   **Body Language:** You are "ON" the second you are visible. Walk to your predetermined center spot. Plant your feet straight, keep a long neck, and put your shoulders back. 
*   **Action:** Look at the jury. Give a warm, genuine smile. **Pause completely** for 2 to 3 seconds before opening your mouth. Do not adjust your clothes or shift your weight.

**1. The Hook & Connection** 
*   **Vocal Archetype:** **Friend** (Conversational, increased melody, relaxed).
*   **Body Language:** Open palm gestures. "Look, hold, move on" eye contact with individual jury members.
*   **Prop Idea:** Hold up a thick, messy stack of paper forms, or drop them heavily on the podium.
*   **Speech:** "Good morning. Imagine managing a national survey that generates thousands of these paper forms. Every single one needs to be mailed, tracked down, physically collected, and then manually typed into a computer. It is a slow, exhausting process." 

**2. The Problem & The "Why"** 
*   **Vocal Archetype:** **Motivator** (More volume, legato/linked words, inspiring tone).
*   **Body Language:** Move purposefully one step forward to amplify your point. Stop walking before you start speaking again. Use larger, expressive hand gestures.
*   **Speech:** "For the National Institute of Statistics, data is the pulse of our economy and public decision-making. But relying on this physical mail distribution and manual data entry creates massive collection delays and introduces critical human transcription errors. We had to eliminate these bottlenecks."

**3. The "What" (The Solution)** 
*   **Vocal Archetype:** **Educator** (Decrease rate of speech, pause more, drop to a matter-of-fact pitch at the end of your sentences).
*   **Body Language:** Step back to your original center spot. Decrease your movement. Turn slightly sideways to acknowledge your title slide, but keep your eyes on the audience.
*   **Speech:** "My name is Aziz Karnit, and for my End-of-Year Project, I designed and developed the Online Survey Data Collection Web Platform. This solution replaces the manual paper workflow with a secure, centralized web portal that connects INS administrators directly with external enterprise respondents in real time."

**4. Leading the Listener (The Roadmap)**
*   **Vocal Archetype:** **Coach** (Stronger volume, staccato/separated words, 0% filler words, highly assertive).
*   **Body Language:** Stand perfectly still. Use structured hand gestures (e.g., counting on your fingers) to divide the space and the concepts.
*   **Speech:** "Today, I will walk you through this transformation. First, we will map out the system requirements and the technologies that power it. Then, we will dive under the hood to see exactly how we engineered secure passwordless access, asynchronous bulk imports, and a real-time notification engine to make this platform a reality."

---

## Section 2: Requirement Specification (The "What" and the "How")

**Slide 2 Visual Concept:** 
Keep the slide clean and visual. On the left, display four simple icons representing the four main actors. On the right, display the logos of your core tech stack (Angular, FastAPI, Redis, Celery, Brevo). Do not write full sentences on the slide.

**1. The Transition & The People (The "What")**
*   **Vocal Archetype:** **Friend** (Conversational, increased melody, relaxed).
*   **Body Language:** Stand in your center spot. "Speak to many as you speak to one" — look directly into the eyes of one jury member, hold for a sentence, then move to another.
*   **Speech:** "To build a system that actually works, we first had to understand exactly who would be using it. We mapped the entire INS survey ecosystem down to four key actors."

**2. The Actors & Capabilities (The "What" continued)**
*   **Vocal Archetype:** **Educator** (Decrease rate of speech, pause between each role, matter-of-fact ending pitch).
*   **Body Language:** Turn slightly sideways to face the slide, extending an open palm toward the actor icons. Keep your eyes on the audience, not the screen.
*   **Speech:** "Internally, we have the System Administrator and the Account Manager securing the platform and managing registries. We also have the Survey Manager, who configures the survey passages and tracks real-time progress. Externally, we have the Company Contact, who needs a frictionless way to consult their assigned surveys and upload results."

**3. The Pivot (The "Why" behind the tech)**
*   **Vocal Archetype:** **Motivator** (More volume, legato, inspiring).
*   **Body Language:** Move purposefully to a new spot on the stage (divide the space to transition from "Requirements" to "Technology"). Stop completely. Plant your feet straight.
*   **Speech:** "Supporting these users required more than just a basic database. It required an architecture capable of handling heavy data loads, like bulk Excel imports and automated batch emails, without ever freezing the interface for the end user."

**4. The Technology Stack (The "How")**
*   **Vocal Archetype:** **Coach** (Stronger volume, staccato/separated words, highly assertive, zero filler words).
*   **Body Language:** Assertive, grounded posture. Use precise hand gestures for each technology to show absolute command over your technical choices. 
*   **Speech:** "Here is how we built it. The administrative and enterprise portals are powered by Angular. The backend logic is driven by a high-performance Python FastAPI REST API. For data persistence, we rely on MySQL. And to prevent API blocking during massive operations, we integrated Redis as a message broker and Celery for asynchronous background processing, alongside Brevo for transactional email delivery."

---

## Section 3: System Details & "Under the Hood" (The Deep Dive)

**1. Subject One: Access & Adaptive Security (Center Stage)**
*   **Vocal Archetype:** **Friend** (Conversational, engaging, increased melody).
*   **Body Language:** Stand at center stage. Open hand gesture toward the audience. Look directly at one jury member.
*   **Speech:** "Let’s look at how this system actually works under the hood, starting with the gateway: Access and Security. For internal INS staff, we built a robust authentication flow. When an admin logs in, the system generates a One-Time Password (OTP) and stores it in an in-memory Redis data store with a strict Time-To-Live (TTL) expiration. If they fail the OTP three times, dynamic security settings kick in, automatically locking the account for 24 hours to prevent brute-force attacks."
*   **Vocal Archetype:** **Coach** (Staccato, assertive, stronger volume).
*   **Body Language:** Step slightly forward. Use sharp, precise hand movements.
*   **Speech:** "But for external enterprise contacts, requiring another password creates friction. So, we engineered a passwordless access system. When a survey is assigned, the system generates an anonymous UUID token. This isn't just a random string; a UUID is cryptographically secure and mathematically virtually impossible to guess. They click the link in their email, and they are instantly and safely authenticated to their specific questionnaire."

**2. Subject Two: Data Ingestion & Processing (Left Stage)**
*   **Vocal Archetype:** **Motivator** (Legato, more volume, inspiring).
*   **Body Language:** Move purposefully to the left side of the stage. Stop completely before speaking to signal a new subject. 
*   **Speech:** "Once the platform is secure, it needs data. The INS manages registries with thousands of companies. If you upload a massive 100-megabyte Excel file into a standard synchronous API, the server blocks the main thread. The screen freezes, and no one else can use the platform."
*   **Vocal Archetype:** **Educator** (Decrease rate of speech, matter-of-fact pitch, pause for emphasis).
*   **Body Language:** Turn slightly sideways to reference the architectural diagram on your slide. 
*   **Speech:** "To solve this, we decoupled the architecture. We integrated an asynchronous Celery task queue with a Redis message broker. Now, when a manager uploads that massive file, the FastAPI server instantly returns a success response and hands the file to background Celery workers. These workers parse the data in 2,000-row chunks in the background, keeping the main platform incredibly fast and responsive for everyone else."

**3. Subject Three: The Core Workflow & Enterprise Portal (Right Stage)**
*   **Vocal Archetype:** **Friend** (Conversational, engaging, relaxed).
*   **Body Language:** Walk smoothly to the right side of the stage. Open your stance to the jury to invite them into the user's perspective.
*   **Speech:** "With our companies securely in the system, how do we manage the actual survey workflow? Before, an enterprise contact received a thick envelope in the mail and mailed it back without any way to track their own data. It was a black box." 
*   **Vocal Archetype:** **Educator** (Decrease rate of speech, matter-of-fact pitch).
*   **Body Language:** Gesture to the portal UI on your slide. 
*   **Speech:** "We transformed this into a transparent digital workflow governed by a strict state machine. The INS manager uploads reference templates and assigns samples, moving the survey from 'Draft' to 'Active'. On the other side, the enterprise contact logs into their dedicated 'My Surveys' web portal. They instantly see their active campaigns, download templates, and submit their questionnaires. We even built a 'Consult Results' interface, allowing them to finally download their past submissions and historical reports directly from the platform."

**4. Subject Four: Communication & Traceability (Center Stage)**
*   **Vocal Archetype:** **Motivator** (Legato, inspiring).
*   **Body Language:** Walk smoothly back to your center spot. Plant your feet straight to deliver the final technical punch.
*   **Speech:** "Finally, a digital workflow is completely useless if users are disconnected, and the old system had zero real-time tracking."
*   **Vocal Archetype:** **Coach** (Assertive, zero fillers).
*   **Speech:** "To fix this, we built a dual-channel notification engine. When an event occurs, the system fires a transactional email via Brevo. Simultaneously, it publishes a payload to a Redis Pub/Sub channel, pushing a live WebSocket alert directly to the user's dashboard. And because official statistics require strict legal compliance, every single action—every login, every file upload, every export—is recorded in an immutable audit log, giving the INS complete traceability over the entire data collection lifecycle."

---

## Section 4: Ending & Conclusion (The Closing)

**1. Project Resume (The "So What?")**
*   **Vocal Archetype:** **Educator** (Matter of fact, summarizing).
*   **Body Language:** Open stance, eyeballing the audience warmly. Slower speaking pace.
*   **Speech:** "In conclusion, this platform fundamentally modernizes the INS data collection process. We eliminated physical paper workflows, replaced a rigid process with automated batch imports and passwordless access, and gave companies the transparency they need."

**2. Future Perspectives**
*   **Vocal Archetype:** **Motivator** (Slightly increased energy, forward-looking).
*   **Speech:** "But this is just the foundation. Looking ahead, integrating a dynamic questionnaire builder directly into the platform will give administrators even more autonomy, and an offline-capable Progressive Web App could support field agents during on-site visits."

**3. Closing**
*   **Vocal Archetype:** **Friend** (Warm expression, conversational).
*   **Body Language:** Big warm smile. 
*   **Speech:** "Thank you for your time and attention today. I would be happy to answer any questions you might have."
