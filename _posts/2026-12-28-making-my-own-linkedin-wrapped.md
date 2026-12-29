---
title: "Making My Own LinkedIn Wrapped"
author: sadukie
date: "2026-12-28T20:00:00.000Z"
description: "Sadukie made a 2026 LinkedIn Wrapped from LinkedIn's own analytics export, with help from Claude. Here are the numbers, the steps and prompts to make your own, and what to double-check before you share it."
tags: ai content-creation
image: /assets/images/2026-linkedin-wrapped/making-my-own-wrapped.png
image_alt: "Making My Own LinkedIn Wrapped: one LinkedIn export, one AI agent, and a few numbers to double-check. Beside the title is a tilted card of Sadukie's 2026 LinkedIn stats"
---

I've been seeing LinkedIn Wrapped graphics go by, and I wondered how people were coming up with their stats. So I asked Claude.

It turns out that there are third-party tools that make them. The graphic I had been looking at had a link to one of those tools right in its footer. 😂

But LinkedIn also lets you download your own analytics. If I can get my own numbers, I can make my own Wrapped!

## My 2026 LinkedIn Wrapped

![Sarah "Sadukie" Dutkiewicz's 2026 LinkedIn Wrapped: 49.3k impressions, 324 new followers, 1,036 reactions, 149 comments, and an estimated $1.5k media value. Main topics: tech conferences and community 53%, jobs and hiring 19%, women in tech 10%, and AI 3%.](/assets/images/2026-linkedin-wrapped/linkedin-wrapped-2026.jpg){: width="1000" height="1250" loading="lazy" decoding="async"}

Over half of the impressions on my top 50 posts came from tech conferences and community. If you know me, that's no surprise. Of the posts that I wrote myself, the most viewed was about being a woman in tech, and that one post accounted for 10% of those impressions all by itself.

## Where the Numbers Came From

Claude couldn't log in to LinkedIn and look up my stats. I had to bring the data, and it came from two places:

- **The analytics export**: a spreadsheet with daily impressions and engagements, new followers by day, top posts, and audience demographics.
- **The analytics page itself**: the export lumps engagements together by day, so I copied the yearly totals for reactions and comments from the page.

Claude did the math, grouped my posts into topics, and built the graphic.

## Make Your Own

You can do this with Claude or another AI agent that can read spreadsheets and create files. I used Claude Code, which could work with the files on my computer. In a chat app, attach the files instead.

### 1. Download Your Analytics

On LinkedIn:

1. Go to **Me** > **Dashboard**.
2. Under **Content Analytics**, select **Content performance**.
3. Change the range to **365 days**.
4. Write down your totals for members reached, reactions, comments, reposts, and saves.
5. Select **Export** to download the `.xlsx` file.

That one spreadsheet has your follower stats in it, too, so you don't need a separate export for those.

LinkedIn moves things around, so the labels may not match exactly.

### 2. Look at What You're Sharing

**Open the spreadsheet before you hand it to an AI agent.** Mine had links to my posts and details about my audience, such as their top companies and locations. Make sure that you're comfortable sharing that with the tool you're using. Alter it as needed to remove anything you don't want to share. If you're working in a Git repo like I was, don't commit the spreadsheet by accident!

### 3. Ask for the Stats

Give your agent the spreadsheet and your totals, along with a prompt like this:

> This is my LinkedIn analytics export for 2026. From the analytics page, I also have these totals: [members reached, reactions, comments, reposts, saves].
>
> Calculate my new followers, impressions, engagements, and engagement rate for January 1 through December 31, 2026. Show me a monthly breakdown and my top posts. Then group my top posts into main topics by share of impressions, and list which posts you put in each topic.
>
> Only use numbers from my data. If something is missing or you had to guess, tell me.

### 4. Check the Work

Do this before you make anything pretty. Compare the totals to what LinkedIn shows you, and read through the topic groups. **You know your posts better than the AI does.**

### 5. Ask for the Graphic

Once the numbers look right, try something like this:

> Create a portrait "LinkedIn Wrapped" graphic, 1600 by 2000 pixels, using these numbers. Include my impressions by month, new followers, reactions, comments, main topics, and the top two posts that I wrote myself: [your two posts]. Build it as an HTML page and render it to a PNG so that the text and numbers are exact. Use the headshot I've attached. Write alt text for it, too.

I'd suggest the HTML route over an image generator, since image generators can garble text and numbers. If your agent can't render a PNG, open the HTML page in your browser and take a screenshot.

If you have a style in mind, describe it or share an example for the layout. Use your own photos, colors, and words, and leave other people's names, faces, and logos out of yours.

### 6. Check It Again

**Look at every number and every word on the graphic.** The first version of mine had a cut-off label and a headline for one of my posts that I never wrote. Claude caught both and fixed them, but that's exactly the kind of thing to look for.

## Take the Numbers with a Grain of Salt

A few things to know about mine:

- **Media value is an estimate.** LinkedIn doesn't give you this number. Mine assumes $30 per 1,000 impressions. At $10, it would be about $500. At $50, it would be about $2,500. Nobody is handing me a check either way. 😂
- **Topics are approximate.** The export has links to posts, not the text. Claude sorted mine by the hashtags and opening words in those links. For better groupings, give your agent the text of your posts.
- **Top posts stop at 50.** My topic percentages are for those posts, not for everything I shared.
- **Shares count, too.** The top posts list doesn't say which posts are your own and which are shares of someone else's. My most-viewed post turned out to be a share, so I had Claude feature my own posts instead. My totals and topics still include shares.
- **Watch the dates.** My export ran from December 30, 2025 through December 29, 2026. Claude filtered the daily numbers down to 2026, but totals like reactions, comments, and members reached cover the whole range.
- **Some comparisons need other people's data.** The example I started from had stats like how a person's posts compare to other creators. My export only knows about me, so I left those out.

## More Than the Numbers

Impressions are fun to look at, but they don't tell me whether a post helped someone find a job, submit their first talk, or feel less alone in this industry. For the bigger picture of my year, see [my 2026 review]({% post_url 2026-12-11-2026-in-review %}).

Thank you to everyone who read, reacted, and joined the conversation this year! 💛

If you make your own Wrapped, what was your top topic?
