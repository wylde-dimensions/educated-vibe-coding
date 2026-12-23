# Build Your First App With AI: video transcript

Lesson 1 of Educated Vibe Coding. This is the full spoken text of the lesson video (9 minutes 55 seconds), for anyone who would rather read than listen. Times are minutes and seconds into the video.

**0:00** Looks like everybody's here. Good morning. Welcome back, guys. Thanks for coming back.

So think of an app you wish existed, one that would make your life easier, more productive, more interesting. You can build it, even if you've never written a single line of code. AI built me one in about four minutes while I was rehearsing this lesson. Thirteen tests, all passed. The app was done, it said. It wasn't. And it had no idea.

**0:27** That gap, between an AI saying "done" and your app actually working, let alone achieving your vision, is this whole course. This is Educated Vibe Coding, where you're going to learn how to make sure that what the Djinn delivers and what you actually wanted end up being the same thing, by adherence to a few simple rules of wish making.

**0:45** You all know me in this class.

Here's a useful example: the flashcard app. As a template exercise, before you build your apps, we're going to build this app quickly. It's just one example of countless apps, tools, and skills that you can build for itself or to help you build other things.

**1:03** If a class ever moved too slow for you, too fast, or just lost you, that could be a design or interface problem. Here's how this class tries to optimize that out.

Why this topic? I have two reasons on screen.

You guys have two ways to interact with me and with each other, and you can go at your own pace. The whole course is six 90-minute lessons, ending with your own finished app that you can take and use and work on.

**1:31** Here's what we're hitting today. Everyone should have set up their free Claude trial and done the other setup steps. If you haven't, not a blocker; worry about it later.

**1:40** Quick check, so I know where you guys are starting. In the chat, four questions. Have you used an AI chat tool? Have you ever written code? Then, one to five: how confident are you that you could build an app from scratch right now? What about designing one? Low numbers are no worries. They're fun to beat.

**2:00** Ones and twos on building, higher on design. That's good. Hold on to those numbers. We're going to check them again at the end.

**2:07** AI is a generalist. Left to its ways, it'll hand you the average answer. It'll be fast, confident, and sometimes wrong. Your domain knowledge, research, and clear writing skills are what can push it past average. So let it engineer. You design, direct, and inspect.

**2:26** So in the chat, name one mundane task that takes a lot of time or that you do over and over. That could become your own real app by the end of this course.

**2:37** Five guardrails keep a fast build from turning fast into a mess. Got a brain hack for this one, a mnemonic checklist: say it, slice it, test it, see it, save it. Helps to say it out loud.

**2:50** On top of them, one more: safety. Because safety first, always. So passwords, keys, accounts, financials, anything sensitive: always check before upload. We'll cover that in the next class.

**3:04** Say it. Semantic specificity is a superpower here, because the AI builds what your words are actually saying, right? And not what you only meant to say or knew you meant. Example: "make it better" could mean anything. "Make the buttons bigger so they're easier to tap on a phone" means one thing, and it's immediately fixable.

**3:26** Four things that can help here are giving a reason, referring to an example, naming limits or variables, and refining ambiguous wording.

**3:34** The spec. This is the beacon you're having the AI chase, but that beacon has to be aligned with your vision, right? So it goes in a spec: who it's for, what it does, and what "done" actually means. Done isn't "it works," right? Done is the specific functional asks. Simple stuff, even: I add a card, I reload, it's still there.

**3:56** Any blanks that you leave, the AI will fill in for you. And AI is a sophisticated probability estimator that's going to estimate a more or less polished average. Remember that.

**4:08** Slice it. Never ask for the whole app at once. One small piece. Build it, check it, save it. You get a quick win, and problems are easier to isolate.

**4:21** Before it builds, have it tell you its plan in plain words and ask you clarifying questions. Slow is precise, and precise is fast. You're catching the mistakes before they're committed, because you're not inadvertently asking for them.

**4:35** Test it. Let's say for the flashcard app, we're modeling it after Leitner's design, where you get a card right and it comes up less often, or you miss it and then it's more often. If the math holding that design up is wrong, nothing crashes, there's no error message; your cards just quietly come back on the wrong days, right? You might never know without testing it.

**4:54** The pro move here is to work backwards. Write the test before the feature and watch it fail intentionally. Nothing's built yet, so the failure is verifying the test works. The failure is a test. It's like pressing the button on the smoke alarm. You want to know it can go off, right?

**5:10** My real results were 19 tests, 19 fails. And then it built the feature, and it turned to 19 passes.

**5:17** Somebody asked, "How do I know the tests are any good if I can't read code?" You just saw half of it: the test failures. That's the first half, but the other half is research and inspection. So ask it to list every test in plain English and to compare that list to your spec. What's missing?

**5:38** Now here's a mystery. In rehearsal, 13 tests had passed and the AI said it was good to go. Quick guesses in chat: how many times did it open the actual app to look at it and check its work?

**5:50** Yeah, zero. It never looked. Therein lay what it missed. The app worked in one place, but not another. Every test still passed. Human verification caught the actual issue, though.

**6:01** So see it. Tests check the logic, but you check the reality of what's on screen. If something breaks, a vague report like "it's broken" is going to get the AI to give you another guess, right? Instead, say what you did, what you expected to happen, and what result you got.

**6:19** Then run the IDEAL loop from earlier: identify, define, explore, act, look back. And debug your own thinking as much as you do the AI. This is a communication skill. So be prepared to patch your assumptions and the ambiguous language.

**6:33** One of my favorite asks for AI: "What did you decide that I didn't tell you?"

**6:39** I'd asked for a "too easy" button that pushes a card further out. Make a prediction in chat: what do you think it decided for me? Thirty-two days, actually. My plan says 16 is the longest, but I never said how far "further out" was. That's a blank, and it filled it in. Fair enough, I left it open. But is this what I meant? Not this time. In theory, I'd forget the card every month, so I need to change it.

**7:05** And last is saving your work. After every step that works, tell it to make a save point. And now you can try anything, because you can always get back to something that worked.

**7:15** Now you drive for a while. Add a feature. It doesn't have to be from this list. Just pick one, and in chat, write how you'd request it. Try to make it clear enough that you think it can't be misunderstood.

**7:27** Here's the same app with all six features added.

You can ask things like, "What would a professional check?" And then confirm in the official sources yourself, because AI can cite things that don't exist, or that are designed to trick it, actually.

**7:39** One of you asked, "Is AI-written code safe?" Not automatically. Last year, actually, there was a test of over 100 AI models, and just under half the time they were generating code that had a known security flaw in it. So, kind of an amateur mistake.

**7:57** So security is the next lesson. Try to keep it simple until then. You'll have plenty of time to work on your apps. Start low risk. Flashcards on your own computer are fairly simple. And just make sure you're checking for things that you don't want public.

**8:13** Your final project is to create the app you want. Every lesson after this one will help you to build it. Give it at least one tool and at least one skill. Remember, a tool does one job, and a skill teaches the AI how you want it to work on a particular thing.

**8:29** So start thinking about it, and tonight, your homework, after you decide on the app, is to write its spec. Also, make one flashcard per guardrail and study them once tonight. I'm going to ask more interesting questions about all five of these as we go deeper on them throughout this course.

**8:45** Full circle. One to five: how confident are you now that you could build an app from the ground up? And what about designing one? New numbers in chat, please. And let me know what moved those numbers.

**8:58** Building went from ones and twos to threes and a four. The design confidence is huge.

So: seeing how you and the AI work together, seeing the whole process, seeing yourself make something, with a tangible thing. Yeah, and that one is kind of the point, or the goal here, right?

**9:16** All right, time for any unasked questions, guys.

So we made this cheat sheet of everything we covered today, all on one page. Links are in the chat and the forum.

**9:26** Do you guys remember the guardrails without looking yet? One last time, out loud: say it, slice it, test it, see it, save it.

**9:34** So we mostly went over communication habits and best practices today, and therein will lie the heart of this skill. If you can just develop a handful of good habits here, what you can build is otherwise limited only by your domain skills and your design vision.

**9:51** Those apps you wish existed, guys? You can build them.
