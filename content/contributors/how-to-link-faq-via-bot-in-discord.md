---
title: "How to link FAQ via bot in Discord"
description: "Step-by-step guide on how you can use bot to link to existing FAQ entries"
weight: 124
rotClass: slow-drift
lastReviewed: 2022-12-01
---
# How to link FAQ via bot in Discord

## Intro 🍁

As a community of investors, we get queries from time to time, that are frequently asked. Often repeatedly.

We have FAQs on our wiki, for queries such as these, that addresses such queries. But having it in an archive is of no value, if it cannot be searched and linked, as and when needed.

We've a setup that solves this problem - any active member can invoke the bot with a specific tag, and the bot would take care of presenting right information to the user.


![Sample invocation of bot against a common query - Light mode](/images/sample-bot-invoke.light%20%281%29.png)

We'll explore next how to invoke this bot

## List of Tags 📚

We use Carl-bot's tag feature at present to achieve this.

Every time a new FAQ entry is created, it gets a corresponding `tag` entry for Carl bot.

List of all available tag-based triggers can be found by typing `/tag list` in `#testing` channel in our Discord.

Once this command is sent, Carl-bot would DM you the list of available tags.


![Sample message sent by bot - Light mode](/images/bot-dm-taglist.light%20%281%29.png)

Above image(s) are illustrative. Actual list can be different, and change from time to time. For latest updated list, you can use `/tag list` in `#testing` channel. (The older `.taglist` stopped working in October 2026, when Carl-bot dropped prefix commands. The tags themselves still work with the `.` prefix.)

## Table of tags 🏓

Below are the exhaustive list of all tags, what kind of typical query / comment should someone ask to get that as response, and the expected response from bot .

| Trigger words   | Typical comment                                                                                               | Expected response                                                                                                                                                                                                                                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.disc`         | _What should I know before I start reading the wiki?_                                                         | Hey `@user`, before you start reading our wiki, it's best you read through our disclaimers and disclosures. Just because we discuss a specific stock, or bond, or mutual fund, or even any investment apps in our wiki; doesn't mean we're recommending those. [Read more here](/disclaimers-and-disclosures)                     |
| `.direct`       | _Why should I invest in direct plans?_                                                                        | Hey `@user`, Direct plans of mutual funds have no commission, and fees are lower compared to its Regular plan counterpart. Returns are higher with no extra risk. [Read this for more details](/faqs/mfs/direct-vs-regular/)                                                                                                       |
| `.bestmf`       | _Which is the best mutual fund?_, _What MF should I invest in?_                                               | Hello `@user`, no one can predict how a mutual fund would perform in the long run. Data also shows consistently chasing best mutual funds result in behaviour gap. Pick one that you can stay with for long term. Learn more [here](/faqs/mfs/whats-the-best-mutual-fund-i-can-invest-in/)                                             |
| `.sipdate`      | _Which day of the month gives best returns for SIP?_                                                          | Unfortunately, there’s no such thing, `@user`. It’s rare for markets to move up / down so much in a single month, that a single SIP installment being on a different date would make a size-able difference in your long term. Read [more here](/faqs/mfs/which-date-s-is-are-best-for-sip-in-a-month/)                                |
| `.dematmf`      | _How good is Coin for MFs?_, _Is there any downside in using Coin?_                                           | `@user`, you should avoid Demat mode of holding when it comes to mutual funds. Learn more [here](/faqs/mfs/should-i-get-a-demat-account-to-buy-units-in-mutual-funds/)                                                                                                                                                                 |
| `.chit`         | _Should I invest in a chit fund?_, _What kind of returns can I expect from a chit?_                           | Hey `@user`, we have some discussions on chit funds [here](/faqs/misc/explain-like-i-am-5-eli5-chit-funds/). If you have more queries about chit funds, you can ask in #general after reading this :)                                                                                                                             |
| `.bestelss`     | _Which ELSS fund should I invest in?_                                                                         | Hello `@user`, ELSS investment is already capped at 1.5L per year. And if the investment principal is small, the return difference wouldn’t be large. Just pick one, you’re as likely to be wrong as you could be lucky. Read more [here](/faqs/mfs/ive-to-invest-in-elss-for-80c-tax-saving.-which-fund-s-should-i-pick/)             |
| `.lic`          | _Should I invest in this LIC policy?_                                                                         | `@user`, avoid. LIC and the agent would take most of it. You’d be left with peanuts. It’s one of the most opaque forms of investment, and there’s no guarantee. Govt. backs LIC, not your financial future. Learn more [here](/faqs/insurance/should-i-invest-in-this-lic-policy/)                                                           |
| `.wealthplan`   | _My bank is offering me this lucrative plan, should I invest?_                                                | `@user`, we would suggest you avoid such plans. Insurance companies and bank RMs would make gains, but you could do much better not mixing insurance with investments. Insurance cover is inadequate, returns from ULIPs are lower than bank deposits. Read more [here](/faqs/insurance/opinions-on-investing-in-smart-wealth-plan-by-bank/) |
| `.gold`         | _Good time to buy gold?_                                                                                      | Hey `@user`, if you’re wondering whether it’s time to buy Gold, you might want to [check this out](/faqs/misc/is-gold-a-good-investment-now-it-has-gone-up-50-this-year/)                                                                                                                                                              |
| `.smallcase`    | _Is smallcase a good investment?_                                                                             | Hey `@user`, while smallcase has tools which can aid in managing a stock portfolio better than most brokerage options, do your own due diligence before you invest in a smallcase because the CAGR looks great. Asset returns can be different from investors' returns. People investing in same smallcase, over same time periods, can have very different portfolio returns. Read more [here](/faqs/stocks/is-smallcase-a-good-investment-returns-look-good/)                                         |
| `.itr`          | _I don’t have any tax to pay this year, do I still have to file ITR?_                                         | Hey `@user`, we recommend filing an ITR anyway. Read [more here](/faqs/tax/i-dont-have-any-tax-to-pay.-do-i-still-have-to-file-itr/)                                                                                                                                                                                                   |
| `.sipvslump`    | _Which one is better - SIP or Lumpsum?_                                                                       | `@user`, if you’re investing for the long term, time in the market beats timing the market. Invest the entire amount all at once, irrespective of market levels. Invest regularly if don’t have lumpsum. Learn more [here](/faqs/mfs/lumpsum-investment-vs-sip-dca/)                                                                  |
| `.park`         | _Where can I park money for a few days?_                                                                      | Hey `@user`, read about different ways to park money for shorter duration [here](/faqs/misc/where-can-i-park-money-for-a-few-days-a-few-months-or-a-few-years/)                                                                                                                                                                         |
| `.maxtermcover` | _Up to what age should I take term cover?_                                                                    | `@user`, short answer is - till the age someone is financially dependent on your income. Ideally, it should be 60-65. Read more [here](/faqs/insurance/up-to-what-age-should-i-take-term-cover/)                                                                                                                                             |
| `.grouppolicy`  | _Should I have my own health insurance, even if employer provides one?_                                       | `@user` - yes, you should have your own. Employer-provided group policy might have lower cover, or co-pay, or a cap on room-rent. You should get one on your own, to decouple your insurance from your employer. Learn more [here](/faqs/insurance/do-i-need-my-own-health-insurance-employer-already-has-group-policy/)                     |
| `.mfapp`        | _Should I use app X or Y for MF investing? Is this hot app Z good?_                                           | Hey `@user`, as long as the platform allows buying direct plan in growth schemes (for free of cost), pick one you’re comfortable with. Your specific choice of app won’t affect your returns. We have covered pros & cons of popular apps [here](/faqs/mfs/best-mutual-fund-app-for-investments/)                                     |
| `.stockapp`     | _Should I use Zerodha or Upstox?_                                                                             | Hey `@user`, use a discount broker like Zerodha. If you need more detailed comparison on popular discount brokers, especially how they stack up against each other on fees and transfer charges, [check this out](/faqs/stocks/what-is-the-best-app-for-buying-or-trading-stocks/)                                                        |
| `.uswhy`        | _Should I invest in US markets? I'm already investing in mutual funds in India_                               | Hey `@user`, US equities give diversification and exposure to global growth in the most stable currency. You should invest in US equities, if you can find a cost-effective way to do it. [Read more here](/faqs/foreign-invest/why-should-i-invest-in-the-us-markets/)                                                                           |
| `.ushow`        | _How should I invest in the US markets? Should I open a Vested account? Or just invest in Motilal N100 fund?_ | Hey `@user`, invest in a cost-effective manner. For smaller corpus, it makes sense to invest via India-domiciled mutual funds that invest overseas, while when you've a larger amount to invest, it could be cheaper to invest directly via US-based brokers. [Details here](/faqs/foreign-invest/how-should-i-invest-in-us-equity/).             |
| `.zero` | _I'm new to investing, where do I start?_ | Hey `@user`, please go through the wiki starting with [this series](/start-here/zero-to-investing/getting-started/) to have a basic system of financial management. If you don't understand, ask here more. |
| `.iiwiki` | _Is there a wiki or a guide I can read?_ | Hey `@user`, we have a wiki maintained by the community. This should answer most common queries and help you in your investing journey. [You can access it here](/). You can use the Search! |
| `.cagr` | _What is CAGR?_ | Hey `@user`, CAGR is a measure of rate of growth in asset price. To understand how to compute CAGR, [read this for more details](/excel/quantifying-returns-cagr-and-xirr/cagr/) |
| `.xirr` | _What is XIRR? How is it different from CAGR?_ | Hey `@user`, XIRR is a measure of performance given some cashflow or transactions. It's a portfolio level metric, that measures performance of your portfolio, and different from CAGR, which measures growth rate of an asset. [Read this for more details](/excel/quantifying-returns-cagr-and-xirr/xirr/) |
| `.ipo` | _Will this IPO give listing gains?_ | Hi `@user`, the #ipo channel is not meant for speculation. Please refrain from discussing whether an IPO would give "listing gains" and other discussions of a speculative nature. |
| `.repo` | _(For moderators)_ A member has reported an unsolicited DM, and the sender has been banned | Hey `@user`, we have looked into your report and have banned the user in question. You should update your privacy settings for DMs, to allow DMs only from friends. You might also want to report the message to Discord Trust & Safety. [Read more on how to do that](https://support.discord.com/hc/en-us/articles/360000291932-How-to-Properly-Report-Issues-to-Trust-Safety) |

For example, if someone asks (let's say, user name is `@beginnerinvestor`) _hey guys, should I buy this LIC policy?_, you can respond with `.lic @beginnerinvestor`.

Bot would delete your message, and add its own message, tagging `@beginnerinvestor`

{{< youtube QJxJVEU6D48 >}}

{{< youtube Jh9WnK6FPL4 >}}

## Prerequisites ✋

We expect you to familiarize yourself with all the FAQs, before starting with this.

You can go through our FAQs using below link

[FAQs](/faqs/)

If you're using the bot to invoke the FAQ, it's expected that you've yourself at the very least gone through that FAQ first.
