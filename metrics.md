# community metrics: definitions

12 metrics in 4 groups. each one has what it means, how to measure it, and the trap to avoid.

where to get the data:
- **telegram:** group statistics in the admin panel (available for larger groups), or a stats bot
- **discord:** server insights (available for community servers above a size threshold), or a bot
- **sign-ups and users:** your product analytics, filtered by `utm_medium=community`
- if none of that is set up yet, a weekly manual count in a sheet is fine. consistent beats perfect

---

## 1. are people showing up?

### weekly active members (WAM)
- **what:** members who sent at least one message or reaction in the last 7 days
- **how:** telegram group stats / discord insights, or a bot that counts unique senders
- **trap:** counting messages instead of people. 5 people sending 500 messages is not an active community

### engagement rate
- **what:** WAM ÷ total members
- **how:** WAM from above, total members from the group info
- **trap:** big announcement channels will always look low. compare against your own past months, not other communities

### conversation depth
- **what:** % of messages that get at least one reply from someone else
- **how:** sample 100 messages a month and count the ones with a reply. a 15-minute manual check is enough
- **trap:** high message counts with no replies usually means bots, spam or people shouting into the void

---

## 2. are new people sticking?

### activation rate
- **what:** % of new joiners who post or react within their first 7 days
- **how:** list the month's new joiners (bots can export this) and check who has spoken
- **trap:** a welcome message that nobody reads. activation goes up when new joiners get a reason to speak: a question, an intro thread, a reply from a real person

### week-4 retention
- **what:** % of last month's new joiners who are still active 4 weeks later
- **how:** take the new joiners from 4 weeks ago, count how many were active this week
- **trap:** airdrop and giveaway spikes. the joiners from a giveaway week usually have the worst retention. track them separately

### monthly leave rate
- **what:** members who left this month ÷ members at the start of the month
- **how:** telegram and discord both show joins and leaves
- **trap:** a spike right after a big announcement or a price drop is normal. a slow, steady rise is the real warning

---

## 3. is it healthy?

### median first response time
- **what:** how long a question waits for its first reply from anyone (mods or members)
- **how:** sample 20 questions a month, note when each was asked and first answered, take the middle value
- **trap:** only counting mod replies. members answering members is the best sign of a healthy community

### questions answered within 24h
- **what:** % of questions that got a useful answer within 24 hours
- **how:** same sample of 20 questions
- **trap:** "please DM support" is not an answer. in crypto, it also trains people to accept DMs, which is how scammers get in

### spam and scam removal rate
- **what:** messages removed as spam or scams ÷ total messages
- **how:** mod logs or bot logs
- **trap:** a falling number can mean less spam, or mods missing it. spot-check by scrolling a busy day yourself

### mod load
- **what:** active members per active moderator, and open questions at the end of each day
- **how:** WAM ÷ mods who were active this week
- **trap:** a great community with exhausted mods breaks fast. watch this before it shows up anywhere else

---

## 4. is it helping the business?

### community-sourced sign-ups
- **what:** sign-ups that came from community links
- **how:** use a tracked link per group and per chapter (`utm_medium=community`, `utm_content=pune-chapter`), filter sign-ups by it
- **trap:** counting sign-ups only. follow them one step further: KYC done, first deposit, first trade

### event turnout rate
- **what:** people who attended ÷ people who registered, for meetups, AMAs and spaces
- **how:** registration list vs check-in list (or peak live listeners for AMAs)
- **trap:** registrations look great on a slide, but for free events, turnout is often well under half. plan the venue and budget for real attendance

---

## what to leave out of the report
- **total members** on its own. show it, but never as the headline
- **raw message count.** it rewards spam and bots
- **impressions on announcement posts.** that's a channel metric, not a community one

## one page, once a month
3 greens, 3 reds, and one action for each red. that's the whole report.
