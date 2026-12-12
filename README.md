# Coffee Chat Outreach

A Claude skill that reads someone's LinkedIn profile next to yours and writes the message that gets you a coffee chat.

I'm Jeremy Hemsworth. I coach job seekers on Leland. The rule I give clients for outreach is to make the message about the person you're writing to. This skill finds what the 2 of you have in common and writes the message around it.

## What you get

- What you and the other person share, and which point to lead with
- A connection note that fits LinkedIn's 200-character limit
- A longer version for a LinkedIn message or an email
- Once they agree to refer you, a 2 to 3 sentence blurb they can forward to the hiring manager

It runs in your own Claude. Neither profile comes to me.

## Install

**Claude (web or desktop)**

1. Download [`coffee-chat-outreach.zip`](https://github.com/jeremyhemsworth/coffee-chat-outreach/raw/main/coffee-chat-outreach.zip).
2. In Claude, open Customize > Skills, click +, pick Create skill, then Upload a skill.
3. Upload the ZIP.

Skills need code execution turned on. If the menus have moved, Anthropic's [skills guide](https://support.claude.com/en/articles/12512180) has the current steps.

**Claude Code**

Copy the `coffee-chat-outreach` folder into `~/.claude/skills/`.

## Use it

**With a browser connected.** If you use Claude in Chrome or the browser in the Claude desktop app, sign in to LinkedIn there and say:

> Write a coffee chat message to https://www.linkedin.com/in/their-profile. I'm working toward product marketing roles in fintech.

Claude opens their profile and yours, reads both and writes the message. It doesn't click or send anything.

**Without a browser.** Open their profile, select the whole page, copy it and paste it into the chat with your resume attached.

**After the chat.** Once someone agrees to refer you, paste the job description and say:

> Dana agreed to refer me for the Senior PMM role at Ledgerline. Write the blurb.

## LinkedIn's rules

LinkedIn [doesn't allow tools that automate activity on its site](https://www.linkedin.com/help/linkedin/answer/a1341387), and it can restrict accounts that use them. The skill reads one profile at a time when you ask, and it never clicks or sends. If you'd rather keep Claude off LinkedIn, paste the profile text. You get the same message.

## The rules it follows

| Rule | What it means |
|---|---|
| Write to a peer | Pick someone doing the job you want. Recruiters and hiring managers with an open role hear from too many applicants to answer. |
| Lead with what you share | The same career move is the strongest, then the same employer, school or kind of work. |
| Make it about them | About 80% of the message is about the person you're writing to. |
| Say why them | They know something few people can tell you. |
| Ask for the conversation only | The first message has no job ask, no referral ask and no resume. |
| Hand them the blurb | When someone agrees to refer you, send your resume and a short blurb they can paste into Slack. |

The full rules are in [`coffee-chat-outreach/SKILL.md`](coffee-chat-outreach/SKILL.md). Read them and use them on your own messages.

## Example

The people and companies in this example are made up.

```
## Coffee chat outreach: Dana, Senior Product Marketing Manager at Ledgerline

**What you share**
- Dana moved from consulting at Northgate into fintech product marketing, which is the move you're working toward.
- You're both in Northgate's financial services practice, 4 years apart.
Leading with: the move from consulting to product marketing, because few people at Ledgerline can tell you how they did it.

**Connection note** (177/200 characters)
> Hi Dana, I saw you went from consulting at Northgate to product marketing at Ledgerline. I'm at Northgate now and working toward the same move. I'd love to hear how you made it.

**Message** (LinkedIn message, InMail or email)
Subject, for email: Northgate to product marketing
> Hi Dana,
>
> You spent 4 years in Northgate's financial services practice before you moved into product marketing at Ledgerline, and you've since launched its invoicing product. I'm in the same practice now and working toward the same move.
>
> You've made the change I'm trying to make, so you know which parts of consulting carried over and which didn't.
>
> I'd love to hear how you made that move.
>
> Sam

**If they don't answer**
Send one follow-up about a week later, and try a second channel (their work email, or a Loom video under 60 seconds). It's harder to say no to a face than to a block of text. After 3 tries, move on to the next person.
```

And the blurb, once Dana agrees to refer:

```
## Referral blurb: Senior Product Marketing Manager at Ledgerline

**Note to Dana**
> Hi Dana, thanks again for the time today, and for offering to refer me for the Senior PMM role. My resume is attached. Here's a short blurb you can paste into Slack for the hiring manager. Change it however you like.

**Blurb for Dana to forward** (50 words)
> Sam Rivera is a consultant in Northgate's financial services practice with 6 years of pricing and go-to-market work for payments companies. Sam built the launch plan for a B2B payments product that signed 40 customers in its first year and wants to own that work in-house as a product marketer.
```

## What it won't do

It won't send anything, and it won't run the coffee chat for you. The message gets you the conversation. Whether it turns into a referral depends on your pitch, the questions you ask and the ask you make at the end. I practice those with clients on a call.

If you want that, book a free intro call: https://www.joinleland.com/jeremy-hemsworth
