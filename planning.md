# TakeMeter — Planning
 
## 1. Community: 
**Community**: r/soccer

**Why**:\
The community that I chose to go with is the r/soccer thread. A couple factors make this community a good fit for a classification task:\
- With the world cup going on currently there is a high amount of volume on the thread, this will making finding 200 baseline posts very easy
- Within each thread there is lots of varying discourse: technical breakdowns, emotional reactions to a goal or penalty, or ungrounded tkaes on a teams performance.


## 2. Labels

| Label | Definition |
|---|---|
| `analysis` | The post makes a logical argument about tactics, formation, match decisions, or player performance by citing specific verifiable details/stats|
| `hot_take` | The post makes a claim without any supporting details, regardless of how true the claim may or may not be, any proof is withheld.|
| `reaction` | A raw emotional response to an event (red card, penalty, goal, injury). No argument or claim being made just expressing how they feel|

### Examples

**`analysis`**

> "The breaks have become systematic and integrated, and anytime something becomes systematic, it gets exploited for its dependable regularity. 'Oh there's going to be two extra breaks every game? That's new advertising space' and if it goes on long enough, the cowards in charge of the football associations don't roll it back. It's the advertisers break now. It really should have remained circumstantial. Cooling breaks are a good thing on occasions where heat is extreme, that is not the case with a lot of these games."

> "It was 25 degrees celsius and lower in all four games so far. So the breaks were definitely not because of the high temperature."

**`hot_take`**

> "Dropping Nico in the game you start Guehi is a bit dumb."

> "We should all hope Ronaldo never retires. When he does, he's gonna miss the spotlight and become a right wing politician to chase that attention high, and he'll probably get elected too."

**`reaction`**

> "Must be a bit embarrassing to not get a hattrick against a team like Uzbekistan"

> "Been watching the world cup since 2002. Cant explain it but every achievement at this world cup feels extremely tinpot"

## 3. Hard edge cases

I found a good example of this in a real r/soccer thread about FIFA's World Cup cooling breaks. Two comments make basically the same point, but only one backs it up:
 
> "Should only make sense if it's actually hot." (u/Hungry-Afternoon7987)
 
> "It was 25 degrees celsius and lower in all four games so far. So the breaks were definitely not because of the high temperature." (u/dejvipasco)
 
Same underlying claim: cooling breaks should depend on temperature, and right now they don't seem to. The first one just states it. The second backs it up with an actual number from the games. That's the boundary I'm using: it's not about how strong the opinion is or how long the post is, it's about whether there's something checkable behind the claim.
 
There was a trickier version of this in the same thread:
 
> "The breaks have become systematic and integrated, and anytime something becomes systematic, it gets exploited for its dependable regularity... It really should have remained circumstantial." (u/TheLimeyLemmon)
 
No hard stat here, but there's a real chain of reasoning (systematic things get exploited, this became systematic, so it's being exploited). This is the case that made me realize "evidence" can't just mean "has a number in it." It needs to be a real argument, not just a confident statement.
 
**Decision rule:** If you strip out the opinion and the reasoning/evidence still leaves something checkable behind, it's `analysis`. If nothing's left once you remove the opinion, it's `hot_take`.

## 4. Data collection plan

I'll use a mix of manual collection and scraping with PRAW.
 
From looking at a few real threads already, I noticed something that's actually going to shape this plan: not every thread type gives you every label. Daily Discussion threads and goal-clip reaction threads were full of `hot_take` and `reaction` comments but had basically zero `analysis`. The one thread that actually gave me clean `analysis` examples was a debate-style post (people arguing about whether cooling breaks are really about heat or just ad breaks). So I'm picking sources by label instead of just grabbing random threads and hoping it balances out.
 
**Where I'll collect from:**
- `reaction`: goal-clip threads and live match threads. These are basically reaction farms, easy to get a lot fast.
- `hot_take`: Daily Discussion threads, and posts/threads with titles like "unpopular opinion," "is finished," "should be sacked," "overrated."
- `analysis`: post-match threads, player ratings threads, and debate-style discussion posts (tactical breakdowns, "why did X lose," manager/tactics criticism posts). This is the label I expect to be hardest to fill, so I'll prioritize collecting it first.
**Plan:** scrape larger threads with PRAW for `reaction` and `hot_take` since those are high-volume and easy to pull in bulk, and manually pick through analysis-heavy threads for `analysis` since those need more judgment to spot and there's less volume to work with.
 
**Target:** roughly 70 examples per label (210 total, gives a bit of buffer over the 200 minimum), no label over 70% of the total. Given what I've seen so far, `reaction` is going to be the easiest to overshoot, so I'll cap how much I pull from goal-clip threads once I hit around 70.
 
**If a label is underrepresented after collecting:** go back to the source type that worked for it specifically (debate-style threads for `analysis`, daily discussion for `hot_take`) instead of just scraping more threads at random.

## 5. Evaluation metrics

I'll use a mix of manual collection and scraping with PRAW.
 
From looking at a few real threads already, I noticed something that's actually going to shape this plan: not every thread type gives you every label. Daily Discussion threads and goal-clip reaction threads were full of `hot_take` and `reaction` comments but had basically zero `analysis`. The one thread that actually gave me clean `analysis` examples was a debate-style post (people arguing about whether cooling breaks are really about heat or just ad breaks). So I'm picking sources by label instead of just grabbing random threads and hoping it balances out.
 
**Where I'll collect from:**
- `reaction`: goal-clip threads and live match threads. These are basically reaction farms, easy to get a lot fast.
- `hot_take`: Daily Discussion threads, and posts/threads with titles like "unpopular opinion," "is finished," "should be sacked," "overrated."
- `analysis`: post-match threads, player ratings threads, and debate-style discussion posts (tactical breakdowns, "why did X lose," manager/tactics criticism posts). This is the label I expect to be hardest to fill, so I'll prioritize collecting it first.
**Plan:** scrape larger threads with PRAW for `reaction` and `hot_take` since those are high-volume and easy to pull in bulk, and manually pick through analysis-heavy threads for `analysis` since those need more judgment to spot and there's less volume to work with.
 
**Target:** roughly 70 examples per label (210 total, gives a bit of buffer over the 200 minimum), no label over 70% of the total. Given what I've seen so far, `reaction` is going to be the easiest to overshoot, so I'll cap how much I pull from goal-clip threads once I hit around 70.
 
**If a label is underrepresented after collecting:** go back to the source type that worked for it specifically (debate-style threads for `analysis`, daily discussion for `hot_take`) instead of just scraping more threads at random.

## 6. Defintion of success

Given this is a subjective, 3-class task with only ~200 training examples, I don't expect anything close to 95%+ accuracy, and if I see that, it's more likely a sign of leakage or labels that are too easy than a genuinely good model.
 
What I'd consider "good enough" to call this a real success:
- Fine-tuned model clearly beats the Groq zero-shot baseline (not just by a point or two, a real gap)
- Every label hits at least 0.65 F1, so no single class is a total blind spot for the model
- The errors it does make are explainable, meaning when I read the wrong predictions, I can point to *why* it's confusing two labels (short posts, sarcasm, a specific pair of labels that overlap) rather than the mistakes looking random
If a label is stuck under 0.65 F1 and the errors don't show a clear pattern, that tells me the issue is probably in my label definitions or my annotation consistency, not just something more training data would fix.

## 7. AI tool plan

- **Label stress-testing**
I'll give an AI tool my label definitions and the cooling-breaks edge case from section 3, and ask it to write 5-10 posts that sit right on the boundary between two labels. If I can't cleanly label what it gives me, that means my definitions still need work, and I'd rather find that out now than after annotating 200 examples.
 
- **Annotation assistance**
I'm planning to skip LLM pre-labeling and label everything myself. The dataset's small enough (200ish examples) that pre-labeling wouldn't save much time, and I'd rather have full control over the early labels while I'm still sanity-checking the taxonomy itself.
 
- **Failiure analysis**
Once I have the fine-tuned model's wrong predictions, I'll paste them into an AI tool and ask it to look for patterns (a label pair it keeps confusing, post length, sarcasm, etc.). I'll treat whatever it finds as a starting hypothesis, then go back and actually re-read the flagged examples myself before putting anything in the eval report.