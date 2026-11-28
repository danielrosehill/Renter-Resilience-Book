# Cleaned transcript: long voice note, 2026-11-28

Recorded in Jerusalem on 2026-11-28, 98:40 long, phone recorder, one take. This is the AssemblyAI transcript
(`transcript-raw.txt`) with fillers, false starts and repetitions removed, obvious mishearings fixed and
headings added. Nothing is summarised. The headings carry mm:ss timestamps into `voice-note.mp3`. Corrections
are listed at the end of each part. The cleaning was done by four model passes (one per quarter, Claude Sonnet,
2026-11-28) and spot-checked, not proofread line by line against the audio.

### 00:00 — Recording from Jerusalem, and how I got into voice

All right, so today is 28 November 2026, and I'm recording this voice note in Jerusalem, looking at the Knesset, Israel's parliament. Not metaphorically, I'm actually looking at the Knesset from across Jerusalem, at our undisclosed recording location, which we can say is in Jerusalem city center. What I wanted to do with this voice note was try something a little bit different. I've been tinkering and experimenting with various voice workflows for the past couple of years. My wife, Hannah, and Ezra are in the US, and Claude, before you tell me, "Are you sure you want your child's name and your wife's name in the public domain?", I say yes, it's happened before.

It's okay, it's done [unclear: "with my frequency"]. And Claude, calm down. You're amazing. When I want you to check for stuff, I tell you, and you do a great job, but this is not one of those occasions.

So they're in the US, and about two years to the day, roughly, they also went to the US to visit. Well, just Hannah, Ezra wasn't in the world yet. It was around Thanksgiving, and that was when I really got into Whisper. I discovered that Whisper was a thing and that voice recognition was suddenly reliable.

### 01:17 — Parakeet fine-tune and the training-data app

That began a journey that I'm still on to this day. I'm currently working on a fine-tune of Parakeet for code-switching. This week I passed 100 hours of recorded voice notes. It's a huge undertaking, but I'm doing it because I've essentially replaced the keyboard with my voice for two years now, and not a single day in those two years have I gone back to typing at a keyboard. Not one. So it's a lot of work, obviously, recording yourself speak. I'm trying to find imaginative ways to record the target vocab.

I'm currently reading history about David Ben-Gurion, which is super interesting. So I've created an app that makes reading training data just like reading a book, except you're recording yourself and sometimes have to start again. It's working out quite nicely and it's enjoyable. I haven't read in a while, so I thought, no, this is a nice solution.

And the accuracy is improving, which is the important part.

### 02:26 — Skills, plugins and MCPs

I've been really into voice tech for a couple of years now. I've done different workflows that I've identified as very common patterns. I'm using the part of AI that I think is really exciting and useful at the moment, and what I'm focused on is skills and plugins. Skills are the modular units.

Plugins are the wrapper. MCPs are kind of challenging at the moment. There's a lot of interesting things happening there with Anthropic. Pushing skills over MCP makes a lot of sense to me, actually. I think the ecosystem's moving parts, which ones to keep, are going to sort themselves out, as there's a vast number of people using this every day. I started developing a lot of MCPs and said, wait a second, if I can just ship environment variables and skills, what do I need MCPs for?

And then gradually over time I began to see reasons where, oh wait, this actually fits together nicely. So I expect that's probably what's going to happen. In the meantime, I'm in a phase where I define skills as I identify anything that's recurrent. Say, "Hey, I want to book an appointment at the post office." Great.

So I'll walk Claude through how to do that. Then we've got a skill. Then I wrap that in a plugin called Israel Post Skills. I'm iterating at the moment, and voice workflows are important there.

### 04:13 — Why voice was transformative: context

What I found transformative about ASR, once I discovered that Whisper was reliable enough, is that it's a blurry line, but at the same time a fairly tangible one: you don't spend more time fixing dictation than you do recording it. Once that threshold was crossed, and that was about two years ago when I discovered it had been crossed, and once the cost was minimal, and it really is minimal, the first thing I began doing was realizing this. The value of AI is greatly, I'm not going to say unlocked, but exponentially enhanced by context about the unique specificities of your life and your situation. It's very hard to supply that typing into a keyboard, and a lot easier to do it speaking to a microphone and then transcribing. Then the second stage is what you do with that information: vector databases, memory stores.

But the conduit for me, the bridge between this realization and capturing it, was voice. It wouldn't be possible without it. Essentially, I began simply recording much longer prompts where I seeded context, and getting much, much better results. To this day that's my main AI hack, as it were. People ask me what I recommend doing, or how they get better results.

### 05:35 — Advice to a friend: context and data sovereignty

My friend is trying to create a therapy bot with Grok, and he's like, "You use AI for mental health?" I'm like, sure, I think it's one of the most amazing use cases. And he's like, "Well, how does it work for you?"

I told him the key is context. You don't want to have to tell your life story over and over again, much as you wouldn't want to tell it to a new therapist over and over again. So my advice to him was very simple. Sit down with a microphone. It doesn't have to be a Neumann studio condenser, it can be your phone. Pour yourself a cup of tea, or a glass of wine, whatever suits.

Maybe do sessions with each, because each has its place. I think that's when you want to be really pulling stuff out of your soul, as it were. I told him that, and I can kind of skip the rest. I can tell you about stuff like AI agents and ChatGPT agents and self-hosting and the rest of it, but I could whittle it down to this: I will always advocate for data sovereignty.

That context is your personal imprint. Keep it yourself, treat every platform as a platform and import it there, but always keep your own copies. The rest is commentary.

### 06:59 — Voice to action

But I'm getting off script here. When I discovered that voice was this conduit, I began using it for everything, which is an app I'm currently working on very much: a voice-to-action app, which I think is the second phase of voice tech, as I see it. ASR is now mostly a solved problem, obviously with the exception of code-switching and tech vocab. There's still very much room for ingenuity and improvement, but it's at a very high baseline level of accuracy for most use cases.

The second stage, as I see it, is what I call voice to action, which is taking the transcribed text and converting it into things you want to do with the text. Otherwise you just wind up with a bunch of text, which is the failure mode, to use a word that AI overuses a lot. I discovered that very quickly. I'm a big fan of voicenotes.com, which is what I actually began using two years ago. But suddenly you've got a stack of 1,000 perfectly transcribed notes, and you know that in there are ideas for blogs, ideas for job pitches, client pitches, whatever, but it's all in a vast sea of unsorted information. So my contention, and my interest for a while, has been in what my current prototype is trying to do.

### 08:35 — Classifier and orchestrator design

I'm starting with the classifier saying, okay, if I look through 1,000 voice notes that I've recorded, which is what I did recently, and we had to define 10 categories, what are those 10 categories? I think I came up with a list like: to-do list, shopping list, tech. A lot of minor prompts, actually, and a lot of minor editing instructions for development, for Claude Code, and a few more discrete types. The next question my app tries to answer, or the idea that I have, is that after the classification step you define the workload.

So it's an orchestrator-subagent process in which the classifier sorts by type, and then that gets passed to the specific actuator, the subagent who actually does that task, and that has an MCP connection to whatever's relevant. If it's a to-do list, it connects to a subagent that receives the identified text and has instructions to create a to-do from it. Currently the prototype is a press-the-button one, where the user does it themselves.

Like you say, "create shopping lists in my Todoist", and the idea is that that will actually become autonomous operation.

### 10:07 — An aside: waking up, and why these long notes are public

I'll just pause for a second to say I'm just waking up. I was out with a friend last night, so it's a slow morning, but I really want to get this properly recorded today.

So the transcript will bear testimony to my asides. These long voice notes are also very useful as exhibits, which is why I open-source them. The training data that I gather for the short-form stuff is kind of polished. I'm reading from a screen. That's how I got to 100 hours for the most part, except for the long-form dictations.

This is more like, okay, this is the real stuff, the type of thing I actually record. There I jump across topics, and I stop for a second to say, crap, I'm tired, and I lose my train of thought, and then I pick it up.

These are much more realistic material that I want to point to, which is why they're intentionally public. And I'm really jumping all over here today, but there are lots of things I've tried to train for in my ASR training, because I said, well, if I'm going this far, I may as well do all the things I want ASR to do.

So one of them is false starts and word repetition, where I say "go, go". It's really hard to read that kind of stuff synthetically. It just sounds wrong. So this recording also gives some disfluencies. It's very hard to actually read scripted disfluencies, so this voice note is a bit of training material there.

### 11:48 — Text transformations, and the purpose of this recording

Getting back to what we were talking about, voice workflows. The other purpose for this recording is this. One of my early first moves in voice to action was defining what I call text transformation. Very simple system prompts for what we now call post-processing. Saying, this is an email, this is a calendar entry, make this a formal blog post, combining stylistic instructions with target formats, and I created a wide variety of permutations for those. What I've tried to do lately is write skills for the ones that I use that are very important to me.

So the reason I'm recording this is that we're going to get to the central purpose, which is what you could call voice note to blog post, sorry, voice note to book, and maybe some other outputs as well. There's a lot that I want to capture, and a lot of ideas in my head at the moment for what I might be able to spin out of this and do with it, because it's a very weighty subject for me.

### 12:47 — Our new apartment, and renting in Israel

I'm currently recording this in our new apartment in Jerusalem, my wife and I. I'm 37 years old and my wife is very close in age. Our son Ezra is currently 16 months old.

This apartment was really never meant to happen. I moved to Israel in 2015 from Cork in Ireland, and Hannah grew up in Dallas. We met fairly soon after I arrived in Israel, in 2015. So I've been renting here for more than 10 years.

I've thought about this a lot: how can I reconcile myself to renting indefinitely? There are a few versions of this that I actually can. That's one thought I want to get across: how that could be viable, and what's not viable about the way things currently go here in Israel. And I mention once more, I'm looking at the Knesset.

### 14:21 — Seeing the Knesset

It's weird to be able to see the Knesset from where you live, which is the one thing I'll say about where I live without identifying exactly what pinpoint on the map. I've never lived where you can see a parliament before.

It almost gives you a sense of gravitas. You're like, oh, I woke up and I see the Knesset. And it's failing so badly in this regard. In general, I think part of the reason for so much dissatisfaction, or just depression, among my generation of young people is the feeling that you can't see your parliament. It's a faceless, unaccountable institution that doesn't listen to you and doesn't understand your life.

So there's something about being able to see it, even if it doesn't make any concrete difference to my day-to-day life, other than friends coming over and saying, oh, that's cool, you can see the Knesset. I'm like, yeah, it is kind of cool. It has that effect: it's visible. And once it's visible physically, you tend to...

I feel it's making me more civically minded in a very subtle way.

### 15:34 — How we ended up in this rental

We didn't plan to be in this apartment, because we planned that our last apartment would be our last rental. We said we were going to do just about everything in our power to get onto the property market. Clearly that did not happen, because we're in another rental.

Here's the story of how we got to this particular rental. We were living in the last place for, I'm going to say, two years. I have the exact dates, obviously, and Claude can help me out with any little factual updates later, because I have the old contract and everything there. Two, three years, I think. It would have been three years if we had made it to the summer, but we were deposed between years two and three.

### 16:34 — The leak

That tenancy ended, or became acrimonious, basically when, going up on a year ago, there was a leak. It was a winter storm in Jerusalem and we were in bed in our bedroom. Ezra was just a few months old at the time. He was born last summer, so about six months old. And it's leaking.

So we go up to the neighbors, because there was an apartment on the roof of this old place. A very nice couple lived up there.

We said, just FYI, there's a leak. Is it coming from your place? Because we thought it was coming from their place. He said, no, it's not coming from our place. Okay.

So we notified the landlord literally the same night, several hours later, that there's a leak, and hopefully it'll stop, but if it doesn't stop, we're going to need to get on it. To cut to the chase, the leak gets worse. So I begin sending photos to the landlord, because I'm like, I don't know, maybe you care about your property. This is not getting better.

It's spreading. It begins spreading across the roof. You can literally see the water. So I'm documenting this. I found an app called ProofMode.

I begin taking daily photos and whatever, and I begin pressing the landlord: are you going to send someone?

### 18:10 — The landlord's response

After two weeks it becomes clear that the landlord is not a very pleasant person. He gets in touch with the guy upstairs and intimidates him. He's like, you need to fix this.

It's your problem. You built your apartment illegally. So the guy upstairs is frantically bringing in rappellers, all sorts of people, to try to figure out what's gone wrong. But it doesn't fix it.

It doesn't fix it. At this point, this is where it gets ridiculous. I don't know, had the war started then? I think it straddles when the war actually broke out, the war with Iran. But the situation is deteriorating in the bedroom, and I have asthma, and there's mold forming because of the prolonged... At this point I'm like, shit, this is a lot of moisture in those walls.

And now it's dripping onto the bed, and I just can't sleep with water dripping onto my body. I'm not doing this.

So we move out to the couch. My wife and I are now sleeping on a couch. I'm really worried about Ezra because he's in the adjoining room, and he's six months old. He's vulnerable. So we're waiting on the landlord, waiting on the landlord, and he finally comes to the place after two weeks.

### 19:41 — Recording the landlord: "find somewhere else to live"

I decided, okay, I already know this guy is... I don't want to use the word slumlord, but I do want to use the word slumlord. He's not a pleasant person. I thought, I should record this.

So I have my phone in my pocket, recording. He goes into the bedroom, and he sees, and he's like, wow, that's worse than I thought. And I recorded it.

I have this on tape. He says, I'm going to fix this immediately, I'm going to take care of it.

But then we ask him, okay, you're going to do that, but what about where we live? What are we supposed to do? How long is this going to take? And he shrugs and says, I can't tell you to keep living here.

If you want to leave, find somewhere else to live. That interaction was really telling for me, because you're dealing with someone who, as I later found out from the lawyer we went to see, owns lots of investment properties. This is just an asset for him. He doesn't have to think about where he lives, or what happens if it isn't a habitable place to live.

And he doesn't know that the process of finding a place to live in Jerusalem is torturous. It's weeks of being led along by agents, paying illegal fees, trying to get a place, signing on, arranging movers, disconnecting, moving back in. The way he says "just live somewhere else", it's like, does he think we have an inflatable tent that we can just pop up?

### 21:25 — Staying with Hannah's relative, and the termination email

I thought that was really telling. It's one of the most telling moments I felt in my interactions. So we eventually stay with Hannah's relative, and now the war is happening, so there's a safe room there, which is nice, but our place is not good. There's paint chipped off the wall onto our furniture, onto our belongings.

There are two buckets that we're having to fill and empty all the time. So we're doing literally unpaid work for the landlord. But wait, I jumped ahead there. The day after he comes to visit, the landlord says, "I was very disappointed by the condition of the apartment yesterday, and I've decided to end your lease now."

When he came to visit, he didn't say a word about the condition of the apartment. We kept his apartment, I would say, very well. We fixed things on his behalf, sometimes even out of our own pocket.

And it was just like, wait, what the hell? It was the craziest email.

### 22:48 — Tenancy law: no reason needed to end a tenancy

So this is the problem, basically. In Israel there's a tendency here: you do not need any reason to end a tenancy. And typically tenancies are one year long.

So when this happened, which was, I think, in January. Yeah, January.

### 23:16 — Aftermath: no repair, damage, and moisture readings

At this point it's acrimonious. He never did anything about the leak, by the way. We had to literally repair it ourselves.

He then told us that we can't repair it ourselves, but he's not going to repair it either. So the leak dried up eventually. But there was literally a chip taken out of the column by our bed, exposed concrete hanging off the column, and I was like, this could fall on my head or my son's head. I'm not saying it would kill us, but still. So we consulted with the lawyer, because we're like, this is an insane situation where the landlord says we can't make it safe.

He won't pay a shekel. I'm concerned because I found mold beneath the wall as well. The leak has stopped, but there was active water intrusion for, I think we counted, about three weeks. And that's not good. It's penetrated. I bought a moisture meter and the readings I got were 90 to 100% even after the leak had ostensibly cleared. We were also down with a cold at this time.

#### Corrections (part 1)

- voice work clothes → voice workflows (00:00)
- whisper → Whisper (00:58 onward)
- parakeet → Parakeet (01:17)
- Mcps → MCPs; anthropic → Anthropic (02:47)
- cloud code → Claude Code (08:35)
- Grok Bot → Grok (05:35; uncertain, could be a product called "Grok Bot")
- Todoist capitalised (09:55)
- "I fell out with a list" → "I came up with a list" (08:35)
- "I just fluencies" → "disfluencies" (11:34)
- "voice note curve" → "voice note" (11:48; "curve" unclear, possibly "corpus")
- "tendency" → "tenancy" (16:34; 22:48 first use; second "there's tendency it will here" rendered "there's a tendency here", unclear)
- "Proof Mode" → ProofMode (18:01)
- "repellers" → "rappellers" (18:25)
- "let along by agents" → "led along by agents" (20:57)
- "acrimonia" → "acrimonious" (23:16)
- "deposed" kept as heard (16:34; likely "evicted" or "displaced", not changed)
- "it's done with my frequency" left flagged as unclear (00:46)
- "Oh, he left a chip" → "there was a chip taken out of the column" (23:22; unclear)
- "Neumann" and "voicenotes.com" kept as spelled

### 24:32 — The lease ends and the search begins

We're asking ourselves, what are our lives coming to?

At this point we know we have a few months to sort out a new place to live, so that we can remain housed in the city, because he's made it clear that he will not be renewing the lease. Around the same time, one of my main freelance contracts comes to an end. The client moves back to a different country, so now I'm also dealing with reduced income. Everything is ratcheting and compounding, which is horrible, horrible. But at least we have a place to sleep until the lease is out. Now we have to go straight into looking mode.

We spend the next while looking for apartments. This is where my wife and I differ a little. She's a big fan of urbanism: walkability is central. She's been in Jerusalem for a long time. I'm not such a big fan of Jerusalem. There are some things to it, but all the work I've found in Israel, and my clients, have been in Tel Aviv, because I work in the AI and tech space broadly speaking. And the religiosity is a bit over the top, off-putting and alienating. I just want somewhere where I've got a bit of space and can set up a home office. So we extend the radius out a bit, but we're still looking in Jerusalem, because we don't think we can handle moving city on top of all the upcoming disruption. It's just too much.

### 25:26 — The apartment hunt, realtors and the agent-fee scheme

I would say this was the worst. I wouldn't call it slim pickings. It was grim, it was depressing. This has been true of most apartment searches in Jerusalem. Before we signed for the last place, after two weeks of trudging around, we went to a bar, because you reach the point where you think, I can't see another crappy place like this. The disappointment is too much. It's grim.

You see the worst apartments, ones that shouldn't be on the market, basically borderline. And we're not looking at such a small budget; we're pushing it out. We're asking our parents whether they could help us a little bit. And still we're seeing, to be honest, garbage, from realtors who don't even pretend to care. The funniest thing is that the realtors now say the images are generated, generative AI. In the fine print it now says they're using AI image-to-image to make the apartments look nicer. One guy did a remote viewing.

The agents basically want to get paid a month. They created this illegal scheme whereby you have to pay them a month's rent plus VAT. Effectively it's almost impossible to get an apartment without going through an agent. Not strictly impossible, but almost anything halfway livable, from an already depressingly bad stock, is cornered by an agent or several. The legal ruse they pulled is that you, as the renter, have to pay one month plus VAT. That could be a multi-thousand-dollar transaction. Usually they don't give a receipt for something you shouldn't be paying, which the law says you shouldn't. If you say, no, I'm not paying that, they say, okay, I'm not showing you the apartment. So the law is useless: you can either not live somewhere, or you pay it. That's why people pay.

### 28:31 — Why I'm recording this: the cumulative cost of moving

The reason I'm recording this, or just trying to get all my thoughts in one place, is to say that the cost of cumulative moves is the issue. It's not that one move has been individually devastating. It's the pattern of them. I'm beginning to feel, whoa, there needs to be a lobby about this, because this is an insane situation. It's literally an insane, I'm going to say bankrupting, situation as well. But the financial bankruptcy isn't the problem, although that's a big problem, and I'm not bankrupt, just to be clear. But it did get us into a very uncomfortable financial position because of this move.

### 29:35 — The summer self-move

We were trying to rebuild a client base while parenting. Our parents don't live in Israel. We were doing our best to parent a 5-month-old who doesn't have daycare yet, look for a new place to live, and pack up our boxes. Because of the financial pressures I ended up doing most of a self-move, which was brutal in the middle of the summer in Israel. I bought moving boxes and, sorry, I want to get to the positive I can try to draw from this experience later.

But those weeks broke me. My back was in bits for about a month afterwards, and I was in great shape. It was a marathon. Sleeping a few hours a night, trying desperately to make the old place, the one we'd been kicked out of, as pristine as possible so that our deposit wouldn't be stolen. Frantically doing that, while also taking care of Ezra and setting up the new place and work. We were living on fumes. I didn't have time to eat. I was literally living for a while on protein bars, a couple of cups of coffee a day, and an AI podcast I created, [unclear: "my Word Prompts"], which is one of my proudest creations. I was listening to those episodes while unboxing, the whole summer basically.

### 31:26 — Previous move: the landlord's gift to his daughter

The move was, as I mentioned, not planned. We were hoping to save in our old place and then escape this cesspool of misery.

The last move was also unplanned. We were living in another part of Jerusalem, and the landlord of the place before the one we were removed from announced to us one day that he was going to gift the apartment we were living in to his daughter, who, I think, turned out to live there for six months. It was a retaliatory end of lease, whatever you'd call it. We had paid every single shekel due. So we had to upend our life again and move, because the apartment was being gifted by a guy who doesn't live in the country and maybe has multiple apartments.

As this process wears you down literally physically, with your knees hurting from moving boxes and your soul being crushed, and your hopes of ever owning property moving further and further away because these successive moves are eroding everything you'd saved, it's very hard not to fall into a deep depression and a state of hopelessness about the situation.

### 32:47 — Nobody cares: the municipality and the movers

And nobody cares. I remember in our last place, when we were first sleeping on a couch and then staying at a relative's, we contacted the city services to ask for help and there was none to be had. We didn't know what to do. We didn't know when our place would be habitable. We contacted every single Jerusalem municipality office there was, from every different direction. The answer was basically silence, or, even worse, skepticism. We told one person that the last move, from their place in south Jerusalem to central Jerusalem, cost us 10,000 shekels. That's two to three thousand dollars to move the contents within a city. The person said, you're exaggerating. This was the person who's supposed to be helping, literally the caseworker at the Jerusalem Municipality. She said, God should help you. I thought, oh, that's a nice sentiment, after telling us we were making up the moving costs.

The mover, after he finished moving our things that day, said, please try to find a place to buy. So we're having these baffling conversations with people who are much older. That's the commonality: maybe in their 40s or 50s, from before things got incredibly tough here. And we think, do you think we want to be paying you 10,000 shekels and moving into a new apartment that we could just be kicked out of? Do you think we want this? Do you think it hasn't occurred to us, oh, you know, [unclear: "Hannah"], we could try to buy a place? Seriously. I didn't say I wanted to punch the guy, because I'm not a violent person. But I don't know why you roll your eyes. How do you even react to that?

### 34:49 — The worst experience: the toilet and the sewage

Okay, that's been my experience. Actually, the worst one was the first summer I moved here. I lived in a little shoebox in the city center. I went to work in the morning, and the landlord says the neighbors say there's a leak into their apartment, and he needs to send in his repair person. The repair person, and this is not a choice of words or an exaggeration, decides to remove my toilet, as in physically take it out of the ground, to diagnose a leak. I come back from work to discover that my bathroom is literally rubble. Then he sends over his cousin, supposedly to fix it.

To cut this horror story short, the place basically flooded. The wastewater was coming up. I had to throw out clothes because they were covered in sewer water. I remember the contractor, when he saw I was still living there, saying, I think you should probably leave. I don't think I ever got my deposit back. Deposit theft. I didn't know how to chase that up. All I could do was photograph it. I made it into a blog; I still have the video of that living situation.

Each of these is just not a normal situation in a developed country at all.

### 36:29 — The home office and the noise

The hardest part, though: I'm looking at my home office right now, and I'm very much hoping that my friend can be bribed with sorbet to help me flip the desk so that I can get my desk back in order. Before this, it took a huge amount of effort to get internet into the home office, which is going to be shared with the nursery. It's a safe room, where the internet doesn't really get in. For the past month or two I've been working anywhere I can: the edge of a couch, the beds.

There's insane construction noise in this place. When we moved in, the agent said, see, it's quiet, we've got great double-glazed windows. And of course, as soon as we moved in, construction all day. The last place, the one we were removed from, was traffic noise all day, the same thing. We went to view it with an agent, we had to pay one month plus VAT, they told us everything was wonderful, and then we discovered we were living basically at a traffic junction. You can hear the honking in the bedroom, everywhere. This place is the same.

### 37:32 — Using Claude for an exit plan

I'm talking to my wife and using AI tools, using Claude, whom I will defend to the end of the earth, because I think how empowering they are in a situation like this, where you're not a fluent speaker. Whatever my level in Hebrew is, it's always going to be so much harder, especially dealing with legal matters. All I did the other day was ask Claude to make me an exit plan, because the worst feeling, the one I'm very familiar with, the one that makes me cave, is feeling trapped. You say, oh my God, this is my life, I'm stuck in it. I'm now going to be listening to bars at nighttime and construction in the daytime. The city is challenging the bars in the Supreme Court, which isn't much consolation. I doubt anything will change.

So I'm working with Claude to say, okay, give us an exit plan, and give us a plan to just have a normal quality of life. The only day we can sit out in our current place and use the balcony is today, Shabbat, because every other day, if you want to sit out on the balcony while listening to jackhammers all day, you can do that. I was covered in dust from the site.

### 39:09 — Cigarette smoke, asthma and the state of the rental market

Cigarette smoke coming up, too. In our last place, every time I went out to the balcony there was cigarette smoke. I mentioned I have asthma. Look, I grew up in Ireland, and I keep thinking to myself that there's so much that's good in Israel, so much that's highly developed, but something in the standard of housing, in the standard of behavior in the rental market, has gone catastrophically wrong. And in a place where rental stock is as expensive as in Israel, that's hard to wave away with "whatever, that's an edge issue, a peripheral issue."

Judging by the elections, that's exactly the conclusion any reasonable person would come to, because it doesn't feature in any of the campaign manifestos. No one makes serious commitments about it. The rental law failed, and no one, it seems, is doing anything or has any plan to push a meaningful reform through. So what other conclusion could you draw? That they don't care. Nobody cares.

### 40:17 — Why I'm recording: organising renters

Part of the reason I'm recording all this is to get my story recorded, because I think the movement to reform will need to come from organisation among renters. I've heard so many crazy stories, maybe some of them a little less warped than the ones I've been through, but they would not be hard to collect for anyone so motivated.

So the hardest part of this disruption, and here's why I think it's a life-disrupting issue: as I stand today, I live in a place where, after another case of agent misrepresentation, I know that tomorrow is the last day I can enjoy the mere dignity of walking around an apartment without listening to construction noise all day. The construction starts reliably at 7 in the morning and runs through to about 4. Then, starting at about 6, the noise from the bars begins, and at about 1 a.m. the music, the thuds, stop. That is not a normal quality of life.

### 41:38 — The process of moving: bureaucracy, arnona and the va'ad bayit

And then the process of moving into a new place. People who rent out their places as investment properties think that moving is just a case of getting some moving boxes and undoing the moving boxes. I would tell them, you're delusional. That's stage one. After you've been extorted to pay for an expensive move, or you break your body moving your own boxes like I did, and after you've been extorted by the agent fee, if you have any money left in your bank account you now need to set up your life again in a completely new place and deal with a whole other world of bureaucracy. You've got the va'ad bayit to pay, you've got the arnona to pay. The Jerusalem municipality does nothing in its power to be renter-friendly. You have to pay for a year regardless of whether you rent or own, and the city has no provision for monthly installments that reflect the reality of renting.

Again, that's another reason I'm not a Jerusalem fan. The municipality is backwards in every respect I've seen, including the way they're developing the city, or running it into the ground. They're building up and running it into the ground at the same time.

### 43:05 — The burden on renters, class and inequality

So all this burden falls on the renters. I come from a fairly middle-class background, and suddenly you begin feeling like a pulverized member of the underclass, and you begin thinking about class inequality and income inequality a lot. It wasn't really on my radar before, because the starkness of the situation is so hard to ignore.

Your life is being arbitrarily and repeatedly disrupted. There's no other way to put it. If you have a family and you're asked to move with a kid and a job... My wife is self-employed, I'm self-employed. She's a business owner; I'm humble. My business structure is osek murshe, but hers is a two-person company. That's not just "oh, let's get some moving boxes." That's looking around: we have an oven, and Israeli rental apartments generally come unfurnished, so our oven, our dishwasher, coffee machine, fridge, server cabinet. Not a normal thing to own, I concede. A speaker. A mixture of things that just make me feel like a human. We don't even have a TV or a place to watch TV in our current place, because there's nowhere to hang one yet.

### 44:30 — Unpaid time, utilities and landlord power

So the disruption is the unpaid time that gets sunk into each of these moves. It gets sunk into dealing with utilities simply to have a water connection, and then being responsible for disconnecting them for somebody else's property, whom you are basically funding, their investment. But this is the place you need to live. And, for no reason at all, in a typical one-year contract the landlord can decide within the notice period, no, you're out, and you're back to square one again.

### 45:20 — Why it matters: disillusion, Ronald Cohen and the "lying flat" movement

What's really damaging about this, and one more small thing, because I think the depravity of this system is in both the big things and the small things. The big details are the massive blows to your savings and the bigger picture. The reason I think this is not just a problematic dynamic is that it creates, you know, the Chinese "lying flat" movement is a really interesting movement, and it propels one towards that. I worked for Sir Ronald Cohen for a number of years, and his work is really interesting because he's thought a lot about this and has articulated well the idea that the current dynamics can't go on any longer, that the fundamental contract is broken. I don't think he has experienced the actual real-life repercussions of what that means concretely. And, I guess I'm more at liberty to say this now that I'm not working for him anymore, I'm not sure the reforms he proposes go anywhere near far enough, or are as radical as they are presented. But I'm thinking less in terms of financial reform in the developing world and more about this country that I live in, and much more practical issues of stability.

The problem I see with this dynamic, and this is why Sir Ronald came to mind, is that you begin to feel that the whole system is just not worth it. What's the point of working, as it were? I'm not saying that's anything I've ever thought. I love work; it's a huge part of my value system and who I am, fulfilling work. But every job has its moments of tedium, and you extrapolate from these dynamics. You watch your savings be eroded by moves, thousands of dollars handed over to surly agents who don't even pretend to care, and the dream of ever being able to get out of the system slipping slowly out of grasp. You begin to think, what's the point of any of this? You begin googling living in Svalbard. This doesn't make any sense.

Once you don't feel that working pays off... Put it like this: in our experience, we work as hard as we can. We don't live lavishly. I spend a bit of money on electronics because I love electronics and tech. But working hard hasn't gotten us anywhere close to affording a down payment in Israel. And if I were to point to any one thing that's made the whole thing so much harder, it's the moves. I'm just talking about my business.

### 49:00 — Back to the micro: layout, fiber and Ethernet

So, to come back to the micro: the thing about renting a new space is that you get a layout you don't decide, the fiber is at a random point, and you can't drill into the walls. So I've been trying to figure out how to get Ethernet here. Every move like this, which is what I was going to say about the moving boxes being just step one, is a whole logistical challenge. And when you

#### Corrections (part 2)

- apartment churches → apartment searches (26:39)
- one month VAT plus vat → one month's rent plus VAT (27:51); "one month VAT plus two" → "one month plus VAT" (41:52)
- my Word Prompts → left as [unclear]; possibly the name of his AI podcast project (30:54)
- Hannah → left as [unclear] (34:09)
- Mershah → murshe (osek murshe) (43:57)
- vadbai → va'ad bayit; ARNONA → arnona (42:06)
- ing articulated → has articulated (46:28)
- pulverized member of the under society → underclass (43:05)
- Chinese movement of lying down → "lying flat" (tang ping) movement, wording kept close to his (45:20)
- co divided with the nursery → shared with the nursery (36:29) [guess]
- server, cabinet → server cabinet (44:08) [guess]
- I will concede that speaker → "A speaker" (44:08) [guess]
- trying desperately to remit to make → trying desperately to make (30:08)
- "Straight fix it" → "supposedly to fix it" (35:30) [guess]
- "so he sends. He's sending over his cousin" resolved to one sentence (35:12)
- Self-correction resolved: "Not impossible, but almost" kept as "almost impossible / not strictly impossible" (27:51)

### 49:22 — Baby-proofing the new place, and the cameras

Now we've got to figure out how to baby-proof a new place.

I have IP cameras in the house. We set them up after Ezra was born, so that when my wife and I are working at home we can keep an eye on him and make sure he's safe in the bed. So I have to set those up again and connect them again. I got into Home Assistant in the last place because there were some smart switches. I'm looking at the display screen that I rigged up.

### 49:47 — DIY everything, and the cost to my business

All this is DIY. I did the electrical runs here myself because, to be honest, in the summer we didn't have money to do those. I've never found a place that doesn't need more electrical runs. I was telling my accountant, who asked whether my business had been performing over the past few months, that overall I feel I'm just starting to recover. But honestly, since this whole fracas began, I've barely had time to eat, let alone think about growing or even maintaining my client base, because every moment of my day has gone into DIY, setting up this room, and parenting before we got daycare. I think that if it continues, it's going to be disastrous. Disastrous for this generation [of renters].

### 50:54 — The ratcheting effect, and not feeling at home

There's no recourse for the months lost due to moving. I think "ratcheting effect" is probably the best term when these moves happen repeatedly, because each one leaves you more depleted, mentally and financially, than the last. And I never feel attached to my living space anymore, in a way that's hard to articulate. The space I'm wandering around in doesn't feel like home.

How can it feel like home when it's someone else's? I remember signing this contract. It was a very unemotional process. And how can you ever trust tenancy and renting again?

### 51:39 — Moving with Ezra

So this is where I get to the part I really wanted to begin recording about, after that very long introduction. Wind the clock back a few months, to our last place. I have my home office, I'm working, we're managing. And now we learned that, shit, we're back to this: we have to move. And now we have to move with Ezra, which made everything so much harder. I was moving boxes on a handheld trolley while minding Ezra, making sure he didn't get hurt by the moving boxes while we were packing. Then there was unpacking and making an apartment safe while childproofing it at the same time, and keeping him fed and putting him to sleep. Honestly, for me it was just hell. Maybe I have ADHD; maybe my sensory threshold is lower than some people's. But it was just such an overwhelming experience. It was a crisis, basically. And that's not to mention the war, the month of war with Iran, which was its own thing as well.

### 52:49 — Discovering the Eurobox

When I was looking at the old place and at what we had, I looked at the shelving in my office, which was IKEA shelving with boxes, and began with a simple query to ChatGPT: what do proper businesses use for storage? Half the boxes were broken, they were different sizes, and it wasn't a very good system. I discovered something called the Eurobox, which in the US is called an industrial tote.

These are basically the modular components of industrial storage. You have shelving that is 60 centimeters deep, which is standard here and in Europe, and these boxes fit four to a Euro pallet. They're a qualitatively different proposition from an IKEA or home-center bin, much as an enterprise router is a different thing from, I don't know, something pfSense could probably give a better comparison for.

They're tanks. They're brilliant. Maybe at the time it was not the most financially prudent decision, but my logic was that to have any semblance of peace of mind, I want to always be in a position where, if a tenancy is disrupted, we can get out as quickly and effectively as possible.

### 54:48 — Using the new boxes for the move itself

What I can point to from the move is this. After I bought these boxes, the immediate rationale was that I looked at the old boxes and thought there was no sense in moving them. So it was "let's buy the new ones now", because I can use them as containers for the move, to physically move the contents between the apartments. They're super strong and stackable, and during the move out of the old place, getting everything into this tiny, tiny elevator, the boxes were just the best thing. I think I injured my back moving a cardboard box and I said never again.

### 55:26 — The posture of always being ready

Basically the position I'm trying to get to, for peace of mind, is a posture whereby you're always ready for that call. You don't just set that posture up and hope you're in it; there's some mechanism for proactively checking the posture. This might sound crazy to someone who lives in a stable rental market, which is why I hope all the foregoing information gives some reason for it. For me, this is an extreme reaction to an extreme situation.

### 56:18 — The inventory system (Homebox)

To get concrete for a second, here's part of my to-do list for today. I'm going through my big boxes, and I try to be as lean as possible. I use AI, I use Claude, and I have my inventory system, which I set up after the last move for exactly this reason. That's the other thing: if you're self-employed, you've got camera gear, photo gear, it's like your whole little warehouse, and suddenly all the boxes are different ones.

So that was when I set up the inventory system, and I reset it after this last move because I started the boxes from scratch, basically. The inventory system is a fork of HomeBox. Simply put, there are stickers for storage units, which I call boxes, and stickers for assets, meaning things. It's a database: I look up where something is and I find it in the box. Essentially that's the system.

One utility of this, besides decluttering and being ready for the next move, is that if your items are in a box and you move the box, you can put it on a new shelf in a new place and you know where everything is; you don't have to do any re-sorting. If you put stuff into moving boxes, it gets jumbled up, you move it out to new boxes, and everything has changed place. So I think that's one of the most foundational reasons for the system.

### 58:01 — Using Claude to declutter

So I'm going through these boxes, hopefully not to an excessive extent. The reason I mentioned AI is that I'll ask Claude things like "go through the inventory and identify anything that's legacy that I just don't need", duplicates especially. It'll say ABC in box DEF, and I'll go find them and throw them out. The next prompt might be "tell me which things I have that I just don't need". Those could be sold or donated. I sell very little secondhand because my experience in Israel has not been very positive in that respect. So most things I either need, or if someone wants them, beautiful, or they get thrown out.

So I go through the boxes and make sure everything is together. I use little Ziploc bags to keep similar items together. Within the electronics box there's a 12 volt AC/DC Ziploc and a 9 volt DC/AC Ziploc. The idea is to make this well organised for use and also for moving.

### 59:19 — Aesthetics, and the logistics lesson

On the posture: no one wants to live in a warehouse that looks like a Uline depot. My wife is an architect and has very nice aesthetic taste, so we've found a nice compromise. I think our living areas are balanced and nicely designed, and all the stuff you don't see, like under the shelf in the bathroom and in my office, is industrial storage boxes. We also use attached-lid containers, the ones with flaps, outside, the 45 centimeter ones.

What I discovered in the move, and I'm sure anyone who works in logistics or a warehouse learns it in the first five minutes of the job, is that the way to move a lot of heavy stuff and bulk without injuring yourself is this: if you've got a decent moving trolley, a platform truck, even a pallet jack, it's not that much harder to move a lot of boxes than a couple. So the whole name of the game is consolidation, and then moving more at a time.

That's basically the system I'm working towards. Other things we have are what are called Arcalit [spelling uncertain]. These are picking bins and tilt bins as well; they tilt forward and you can put stuff in like that.

### 61:04 — The goal: a practical project and a mental health project

The objectives, and what I'm thinking of asking Claude about tomorrow: this is as much a practical project as a mental health project. That's why I mentioned all the pain of moving, because the pain is really the lack of control, the lack of agency, and the dread of "I'm stuck here and I don't want to do this again", which is a justified feeling. If your previous moves were terrible, you don't even know where you'd start. So the balance I'm trying to find is: how do you enjoy living in a place, with your stuff, not like you're living in a tent, but also knowing that if you were told tomorrow you have a month left on the contract, you'd have a roadmap? A runbook. I think that's the word, or the thing, I'm looking for: a runbook for exactly where to start, so that you don't have that stomach-turning feeling we're all familiar with.

### 62:14 — Ongoing practical activities

The practical activities as I see them at the moment are offered not as point-in-time things but as ongoing ones. Going through stuff and my storage bins: is everything together? Do I have duplicates? Can I give away, can I throw away? Is everything stored?

I'm looking at the stuff above the oven here, and a lot of it is just loose because we don't have a lot of storage space in this place. I'm looking at two lovely Euro boxes on top of the fridge. I bought a whole bunch of anti-slip tape. I told Hannah that the industrial boxes are kind of pricey, so we gather them bit by bit, a few boxes here, a few boxes there, mostly driving out to the industrial plastic supplier. My idea is to keep doing that incrementally. There's no point having a bunch of empty boxes you don't have space to store.

### 63:16 — Box sizes, colours and HDPE

Another idea for them that Hannah mentioned, which I think is really smart: we bought a few sizes. 60 by 40 is the standard, and they're the best in my opinion, 23 centimeters tall. There are also 40 by 30 and 60 by 40 half-height boxes [as heard: "34 and 40 30, which are the half boxes"]. Hannah's point was that they look super industrial, because they mostly come in this very distinctive blue colour. But she asked whether there's a reason they have to come in that colour. As far as I know there isn't; you could go on Alibaba, but the problem is that as a private person you won't hit the minimum order quantity. The key thing is that it's HDPE, high-density polyethylene, the super strong plastic, and you can get it made in different colours, like cream.

Hannah has storage above our wardrobe, and those are really brittle fabric boxes. It's an IKEA wardrobe that's 50 centimeters deep; we tried to get it at 60, but they wouldn't do it. But there are solutions for all of these things, and I asked whether we could try. She was open to the idea if we could find a nice colour, maybe down the road. Again, we have to do this incrementally, mostly for cash-flow reasons, because it's super expensive.

I'm looking here in our apartment: the bathroom stuff and the stuff under the fridge are terrible. The bathroom drawers here suck; they don't hold anything. All the stuff on the ground could be in a box. All the under-bed stuff too: they actually do make industrial boxes that fit under a bed. So I think the industrial stuff is compatible with domestic storage.

### 65:34 — Why standardise on the Eurobox

The main reason my objective is to get everything possible onto the Eurobox standard isn't that I like it or that it's a lot stronger. It's because it's interlocking and stackable, and it's a standard dimension. Those three properties mean it can be consolidated and moved in and out. So the more things that are random fabric boxes from some store, even if they're perfectly fine as storage for winter clothes or whatever, the more they introduce complications in moving.

### 66:15 — The next move as a military operation

When we get to our next move, and I have to say I'm kind of excited about it when we get to it, my idea is that maybe I'll rent a pallet jack. Literally the runbook: all the boxes go together, they stack, maybe they're wrapped in pallet-sized units. Then they go onto a truck, then they come off the truck, then they get cut out of their bubble-wrap stuff, then they get moved into the new layout. Before that, you plan out the layout so you know where they'll go. It's almost like a military operation, like you see an army filling up a C-17.

### 67:04 — The technical side: server, network, runbook

The other thing that's been really challenging about moves is all the technical stuff. I have a home server, and I have a communications cabinet, as mentioned, with its own IP range.

I did an episode for my AI podcast before the last move asking how people who move frequently do it. I thought about who moves unusually frequently and also brings networks with them. Three groups came to mind: for people who move frequently, diplomats, military and roadies; and for those who deploy networks repeatedly all over the world but don't have time to redo the configuration every single time, military and roadies as well, since they have very networked stage crews. I asked ChatGPT, or the podcast, to do an episode about it: how do these guys do it? If you know you're going to be doing this repeatedly, what do you do differently from a home consumer? I'm still not there with the kernel of it.

It's quite expensive to do all the little things in networking, like setting up a patch panel and cables in different colours. I have the gear, and I don't think I can justify replacing every ethernet cable and patch panel I own, though I would love to. Right now my networking is very makeshift. It accreted rather than being planned, as we went from 1 to 2 gigabit internet and joined a couple of four-port switch panels together. It's a terrible setup: it works, but it doesn't make logical sense.

### 69:32 — Switches, and documenting the network

One investment I'd like to make as soon as I can is replacing the switches I currently have. Looking at this, the OPNsense box goes out to a 2.5G switch, because I need PoE and 2.5G, but then that goes off to a second switch because I need more exit ports. If money weren't an object, I'd just buy one beefy 16-port switch with PoE and 2.5G, so there's one switch and everything is a whole lot less cluttered and complicated. That's a pretty feasible objective to aspire towards.

In the meantime, what helped me immensely during the previous times we had internet problems or our stuff broke is that I took photographs of the box and wrote detailed documents: if you're facing the OPNsense box, left to right it's eth3, eth2, eth1, eth0, because they're not labelled. Every single time before that, so many times, I couldn't remember what they were. I had to bring over a crash cart and lose an hour, or two or three hours, trying to figure out which cable was in the wrong thing. I learned from that experience. Then you think to yourself, wait, this is way over the top, and then you read about how the army does it and your method seems like child's play. Every cable has an ID, an input and a terminus. I'm not at that level at all.

But I have created documentation about the network. I have a home server where the internet comes in, the OPNsense box, a NAS, an AP providing internet, and a run out to my home office with the second switch, the phone and my computer. So it's not insanely complicated. But then you've got the other software stuff, like AdGuard and DNS.

### 71:48 — The PDF runbook for the network

Again, I asked Claude: could you give me one PDF with my photos plus all the software stuff, so that when I have to pack it up and start it again I know what goes into what, exactly? Dummy-friendly, like "connect the output of the fiber ONT into WAN1, which is the second port from the right on the OPNsense box". Those are things I didn't do and didn't have, and they would have been super helpful. So that's been a while recording all my grievances about renting in Israel.

### 72:33 — Lessons from three years of the inventory system

On my inventory system, which I set up in the last place: I've learned a lot from using it for three years. A lot of it is that I started by literally saying, okay, I'll get everything that we own. Then I realised you don't need most things. I don't need an ID number for a freaking Sellotape. But I might want to say this bag is office supplies and is in this box.

I've used Sharpies, permanent markers, engravers, NFC tags, QR codes, basically whatever works. I have a great thing: the TZe-231 printer is probably the most indispensable, the industrial label printer. Industrial is the greatest thing in the world; I've become a huge fan of everything rugged, industrial, durable. That's the stuff I like. You don't need to do everything or label everything, but the key things are in the system and have a known place and stay there, and you put them away in the same place they're supposed to be. I think we've done that ad nauseam.

### 73:44 — Finishing the setup, and not sliding into complacency

And now, when I say finish the last setup here, I just mean there's a last level of chaos that I don't know how we can finish in our current place. I'm looking at these acrylic boxes [as heard], which we need, and I don't know where they're going to go. But by this time next week, I think it's actually pretty realistic that I'll have the last of it made nice and in order. When Hannah comes back, everything will have its little place and be put away. I've been cleaning a lot. I'll have my desk set up, and once I'm at the place where the latest fire has been put out and I'm back in business, I'm back working.

That's what I don't want to happen: to just slide into complacency, which is a weird word, I know, for a place you live in. I would rather just live in one place and be happy and think about keeping up with the mortgage and not have to worry about any of this. But given that that isn't a realistic expectation in this environment, my version of not sliding into complacency would be periodic run-throughs of what we have. Is stuff we don't need identified? Is the network documented? Do we have our runbook?

#### Corrections (part 3)

- frac ass → fracas (50:04)
- the for this gener → "for this generation [of renters]", completion bracketed as the sentence broke off (50:48)
- RSP Sense → pfSense (53:34)
- open box / sorry, homebox → HomeBox (56:54)
- clause → Claude (58:01)
- opn sense / OpenSense / open sense → OPNsense (69:32, 70:43, 71:09)
- htpe, High density pellet → HDPE, high-density polyethylene (63:59)
- acrylic cream → "different colors, like cream" (63:50); "acrylic boxes" → left as heard, flagged (73:44)
- arcalit → Arcalit, spelling unverified (60:40)
- TZE 231 → TZe-231 (73:12)
- adguard → AdGuard (71:08)
- Fiber opt → fiber ONT (71:48)
- 34 and 40 30 → left as heard, flagged; likely 40x30 half boxes (63:38)
- Ezra / Hannah → kept as heard (names)

### 75:17 — Readiness as a practice, and the moving-day simulation

And that's just my partial list. It could be added to and built upon, so that the practice of readiness is not a fixation, and not something that distracts you from enjoying where you live and living your life. It's something you're always prepared for, in the most practical way possible. Think of all the little questions last time, when we did the self-move. I do tend to research things quite in depth, so I was frantically asking ChatGPT: "Okay, this is where we live, this is our new place, this is the distance. Here are some photos of the route. We can't pay 10,000 shekels for a move again. What can I move these boxes in that's legal? Will it get down this descent? Pneumatic wheels, no pneumatic wheels?" We got that gear.

I got a good dolly, although in retrospect I would have got a different one. Those are the kind of small details I won't have to think about next time. So maybe one way to do this is mental simulation. It's moving day. All those Euro boxes you mentioned, Daniel, how are you going to get them out to the lift, to the movers? Where are you going to park? Maybe steel-man it like that and you can identify some missing components.

So that's basically it for my tale of woe. I think this is going to be one of the longest voice notes I've ever recorded in one go, plus one that I've open-sourced. As I mentioned before, the objective is as much about sharing the material as it is about the secondary, ancillary benefit of very scrappy material, where I pause, stop, go off on tangents, return from tangents, and that's it.

### 77:05 — Target outputs: the guide (a book)

I think the target outputs for me are the guide. Let me describe it concretely. The guide means a book. Here's what I'd like to do, basically from everything I've described, with the tale of woe as the color for it: how can we take this shitty rental market and treat it like the shitty beast that it is? Meaning it's going to crush people and treat us like subhumans. We're going to stand up the most crazy efficient logistics operation inside a private home, one that gives us the kind of flexibility you'd normally associate only with professional logisticians or forward-deployed IT teams. You don't just have your apartment decluttered. You know where everything is, you have a plan for move-out day, you're ready when it happens, you've saved money for the move, you know what you're going to do. You even know, if you have to rent a van yourself, what vans are available from which companies, what your license covers and what the maximum weight is. So the idea that appeals to me is taking my own, I think pretty painful, experience as I've described it, and using it as the jumping-off point for adopting this.

The way I'm thinking about it: if money came out of the sky tomorrow and we got a place to own and we were settled, you'd still always have some worries in the back of your head. You could default on the mortgage, you might relocate internationally. So I actually don't even like thinking of this as just a rental-bound thing. It's more: how can you be location-resilient without becoming a minimalist?

### 79:25 — Minimalism, London, and owning enough

In my early 20s I lived in London as a postgrad student and briefly went through a minimalism kick. I'd been living at home up to that point. I think I lived in two places my first year in London, and I thought, "Oh yeah, moving really sucks." But nothing compared to how much it sucks now. As a single person with one suitcase, it still sucks, but it's not life-alteringly sucky, which is how I would describe our last move. I think that's also because London is a better-regulated market.

But I thought, why don't I just own as few things as possible? I remember being down to one frying pan, reading those blogs saying you've got to have under 100 things in your name and taking that literally. And I thought, "Oh, this really sucks. I need more than one frying pan." One deserves happiness in their life too.

So the concept I have is: don't go to either extreme. I'm trying to own as little as possible, but when my mom came over, she said, "You own way too much stuff. Do you really need this tripod?" And I said: a, yes, I use it for work all the time; b, I used it for recording when I used to do YouTube videos. And you know how much joy this little tripod has brought me. It's a nice tripod, a Manfrotto. And I thought, maybe I don't need it. I guess I could just rent one every time.

Regardless, I think of people who have multiple homes, storage spaces, stuff at relatives'. Everything I own is in this apartment. I don't have any family in Israel, I don't have relatives here, and I visit abroad frequently. So this little shell contains everything that brings me joy, material and otherwise, in the world. That's why my path is towards decluttering. But every time I think about throwing out a microphone, I think, "No, I love that microphone." I have a second one, but it's handy to have a spare. I think about that kind of stuff as well.

So it's about striking a balance, and finding a way to be prepared, resilient, flexible and ready to go without confining yourself to an unrealistically small amount of possessions. People, I think including the agents and the movers, don't get that a family just has a lot of possessions. We're in our late 30s, we're not college students. Looking at what we have here: an Instant Pot, an air fryer, a toaster, the appliances, a kitchen mixer (my wife's an amazing cook), a coffee machine. I have my networking cabinets, stuff for Ezra, the bottle cleaner, a keyboard, a screen, a turntable. A turntable is a luxury, right? I got my wife a vinyl player for her birthday. But that's still not an obscenely lavish living situation. A large amount of possessions is just normal. When we were packing up in the summer, I thought, "Oh my gosh, how many of these industrial boxes are we going to fill?" And looking inside them, those are our dishes, cutlery, some books. There's just a lot of stuff. There's no way around it.

### 83:12 — The Euro boxes were the heroes of the move

At least the Euro boxes saved us. I love the Euro boxes. There's a limit to how much even I can talk about Euro boxes, but they're the one thing I can point to where I felt guilty. My wife and I went down to the industrial place, and the guy asked if we wanted a warehouse or... no, I'm not going to explain the whole situation. He asked whether we had the boxes in blue. [Yossi box?] A really cool place, I like them a lot. They were the one thing where I felt, "This is excessive."

But man, they were the heroes of the move. We used them as temporary furniture: you can sit on them, stand on them, stack them to the ceiling. When we know where to put stuff, we know the shelving, then you can put them on a trolley and move them between rooms. They were literally worth every cent. They were transformative. I would happily buy 10 more tomorrow for every little thing we still have loose in these IKEA boxes. I've become an industrial-box purist. All the consumer stuff is inferior.

### 84:30 — Dollies, the awkward move, and movers

The other thing, talking about money: I got a platform dolly, and a push dolly, the hand truck. We had the most awkward last move. Everything was against us. It was brutal. We had to go down a flight of stairs to the lift, in this old building, and the lift was so small that my wife and I had to squeeze into it regularly. With the boxes inside, I don't think there was even room for me. I don't know how it was legal. It was like a coffin. So: unload, take them down the stairs, unload again, then one more flight of stairs, then out to the curb, and then the walk through the city. All these unloads are really hard on your back. I was doing this literally in the middle of the night after a can of beer, because the first time you think, "What the hell am I doing with my life?"

We did end up using movers. I got through maybe half or two thirds of the contents before I said I couldn't do this anymore. The movers took a couple of hours and it was much cheaper. I probably saved something like a thousand dollars that we didn't really have for that expenditure. But would I do that saving again? Honestly, no. I would do the system again: the boxes, the movers packing it into their van. There's no point doing that part yourself, it's just inefficient. It would make their task much easier if it's all modularized and properly stored.

What I do think is genuinely useful, even if you're using professional movers to minimize the disruption, is to do bits yourself. I might do my home office first and get it set up again, because that for me is always the most important thing. It's why this prolonged unboxing process has been very, very painful for me. Once I have my desk set up, my computer and an Internet connection, I figure out the rest. I live on takeout for a few days or even weeks. I'll have coffee. But once I have a workspace set up, it brings me a lot of day-to-day stability and peace of mind. I have somewhere to sit and focus, even while everything around me is being unboxed and set up.

### 87:03 — The internet installation saga

That has been the hardest part of this move: getting the Internet there. The guy had to come out three or four times. Every time he did a run, it didn't work. He took out the cable, did another run, also somehow didn't work. Third time lucky. But each time it took about two weeks of pestering him to come out again. We finally got it connected only a couple of weeks ago. There was literally no Wi-Fi there. That was the most disruptive thing.

### 87:43 — Gear: platform trucks, wheels, ratchet straps

On moving and the trolleys, what's helpful is a platform truck. I was using ratchet straps, with Euro boxes stacked on a hand truck, downstairs into the lift, out the other side onto the hand truck, across town. Then we started using our car and the platform truck for flat movement. On the other side, the car park is much easier, and this place has a decent lift, which was a game changer. The shitty lift and crappy accessibility in the old place made things ten times harder.

It's actually kind of infuriating how poorly thought out some accessibility stuff is, even in our current place. There's a little two- or three-millimeter raise onto a platform, and someone could have put down one of those adhesive leveling strips, and they didn't. Every single time the platform truck got stuck on it, I had to kick it up, hold the door open with one hand and move it in. Think how little thought has gone into this for wheelchair users, people moving, delivery people. Tiny fixes, literally a $3 piece of tape. I was thinking about putting it down myself, commando style, in the middle of the night.

But of all that gear, for the future, wheels are key. Pneumatic wheels, big casters that can go over things. Stacking boxes on a hand truck felt very, very precarious. I can't say that was a good way to go. A platform truck is probably the best one. They make industrial-grade moving equipment in all of these categories. If I were buying again for a move, I would honestly throw the little Stanley thing in the trash and just buy one proper one. Really look at the weight rating. It's the kind of thing you'd expect to see in a warehouse or an airport, and it's going to be more expensive. But that would be my go-to next time, and I would still do it. If part of the strategy, part of this resilience and adaptability to moving, is to have one piece of good-quality moving equipment, I think it's very worthwhile, storage being a constraint.

The temptation, of course, is to buy something that folds. But I've yet to see a folding dolly of any kind that really convinces me it has the strength. I just don't trust them. So non-folding, and find a way to store it between uses.

A few other things. Ratchet straps: I didn't own those before and didn't know how to use them. I bought a few in the summer. They're tremendous, and they work as roof racks for the car.

### 91:39 — Shelving signs, the Uline catalog, and industrial supply

Other stuff for my shelving: big, conspicuous number signs. I have literally a mini warehouse in my home office, with big signs for the shelves. When I was in the US this summer (this is a mega recording session, one and a half to two hours of rambling), I picked up the Uline catalog, asked for another one sent to me, and then a third. My father-in-law thought it was funny. I said, "This is the greatest catalog I have ever seen. This is literature." I asked, "Do you mind if I give your name and ask for a third?" I felt bad, so I actually bought a few totes from them to leave at my in-laws' place, because I felt I owed them for it. But I sat down with that catalog one day with a Biro, and I was thinking, "This is brilliant, brilliant, brilliant."

What struck me about all these solutions, the industrial totes, trolleys and so on, is that for people who work in this area, in B2B procurement, it's hard to get excited about this stuff or see it as revolutionary. But for me in the summer it was, and it still is, revolutionary. It can be totally transformative for not only how functional a space is, but how flexible it is. Just as importantly, the boltless shelving that you need a mallet for deconstructs and goes back up again. Game changer. Give me that over IKEA any day of the week. The shelving is 60 cm deep, beautiful. So are my industrial totes. They slide in, they slide out.

It's a very solved problem in the US. It's not that the parts you need don't exist. It's a lot harder in Israel. There's no real equivalent that I'm aware of to Grainger, no one as friendly and easy to deal with, at least that has a nice printed catalog and everything you need. You can still buy the stuff. It's just, as usual, harder to get, probably more expensive and more spread out. But the stuff is expensive anyway. One thing that did strike me in the summer is that industrial stuff, Euro boxes, dollies, is expensive more or less everywhere. It's not a cheap product in the US either, and not just because it's B2B. It's just expensive: more plastic goes into it, and you pay for better quality. That was the big uplift here, getting everything into it.

For every other little storage solution, maybe I'll ask Hannah to bring back the Uline catalog. She's in the US currently, so I'll send some to her. So that's it.

### 94:58 — Tenants' rights, a lobby, and why the rental market goes unseen

All right, I think that's enough. Now that I've thought about ordering the Uline catalog, I need to go and get one, so I'm being dragged away from my voice notes. So, for the book about preparedness, some grounding thoughts here, or maybe the first inklings of a thought: I keep thinking there needs to be a lobby about this in Israel, for tenants' rights, people in parliament. I don't think most Israelis know how bad the rental market is, and I don't see any reason they would. There's a huge generational gulf in Israel between older families who bought a lot of property when it was cheap and handed it down through generations. It's very common to gift a relative an apartment when they get married, which is something we can't even conceive of, let alone buying one, given the crazy amounts of money required. So why would they understand that world? They might think renting is for poor people.

I don't think so. I think it makes people poor, it makes people poorer. But there was an attempt to raise the issue, and whatever it says on paper, if anyone tries to rent a property in Israel, in Tel Aviv, Jerusalem or any city, without paying a broker fee, you see that the law is not worth the paper it was written on. That's the fact. So the fact that that attempt at reform failed so gratuitously, and no one said, "Oh, that didn't work, we should try again," is just bewildering to me.

### 96:50 — Why I recorded all this, and the cost of rentals

That's another reason I wanted to record all this today, all the various aspects of it. I would say without any doubt that rental, without a second of thought, has been the most negative determinant of my experience in Israel as an oleh, and the thing that has pushed me to think about leaving many times. Not the job market, not the cost of living. Sure, those things are problematic, but rental is the thing that has broken me, so to speak, in terms of not having a sense of place and security. It has made life so, so difficult. If I were to charge my consulting rate for the sheer number of hours I've spent on Facebook groups, dealing with the municipality, boxing, unboxing, putting down Ethernet wire with adhesive clips because I couldn't drill into the wall, undoing it a few years later, putting it down again, all that cumulative time, I think I'd be a millionaire.

It's vast, and it's very hard to move forward linearly and progress in everything that needs to be progressed: as an immigrant, learning Hebrew, integrating, getting on the property ladder, when you've got this constant, repeated uncertainty. There's always an uncertainty, and so much of your time goes towards doing this over and over again, in walls that change, and change after three years. You move and you set up again, and after a while you feel, why are we doing this? So, ending on that unoptimistic note, over and out.

#### Corrections (part 4)

- Intellaviva → Tel Aviv (96:07)
- as an ole → as an oleh (96:50)
- one frame pan → one frying pan (80:05)
- 1, 1, 1, 1 deserves happiness → One deserves happiness (80:28)
- boatless shelving → boltless shelving (93:24)
- Guide (had to come out) → "The guy" (87:27)
- consulting raise → consulting rate (96:50)
- gratitiously → gratuitously (96:07)
- instant pot → Instant Pot (82:22)
- manfrotto → Manfrotto (81:11)
- There's no pointing that stuff yourself → There's no point doing that part yourself (86:16)
- Uncertain, left as heard and flagged: "blue Yossi box" (83:39); "stuff for Ezra" (82:33); "Hannah" (94:45)

