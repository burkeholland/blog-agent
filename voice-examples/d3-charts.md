# Hand roll charts with D3 like you actually know what you're doing

*Source: CSS-Tricks, October 2018*

---

Charts! My least favorite subject besides Social Studies. But you just won't get very far in this industry before someone wants you to make a chart. I don't know what it is with people and charts, but apparently we can't have a civilization without a bar chart showing Maggie's sales for last month so by ALL MEANS — let's make a chart.

To prepare you for that impending "OMG I'm going to have to make a chart" existential crisis that, much like death, we like to pretend is never going to happen, I'm going to show you how to hand-roll your own scatter plot graph with D3.js. This article is heavy on the code side and your first glance at the finished code is going to trigger your "fight or flight" response. But if you can get through this article, I think you will be surprised at how well you understand D3 and how confident you are that you can go make some other chart that you would rather not make.

Before we do that, though, it's important to talk about WHY you would ever want to roll your own chart.

## Building vs. Buying

When you do have to chart, you will likely reach for something that comes "out of the box." You would never ever hand-roll a chart. The same way you would never sit around and smash your thumb with a hammer; it's rather painful and there are more productive ways to use your hammer. Charts are rather complex user interface items. It's not like you're center-aligning some text in a div here.

Libraries like Chart.js or Kendo UI have pre-made charts that you can just point at your data. Developers have spent thousands of hours perfecting these charts. You would never ever build one of these yourself.

Or would you?

Charting libraries are fantastic, but they do impose a certain amount of restrictions on you…and sometimes they actually make it harder to do even the simple things. As Peter Parker's grandfather said before he over-acted his dying scene in Spiderman, "With great charting libraries, comes great trade-off in flexibility."

Toby never should have been Spiderman. FITE ME.

This is exactly the scenario I found myself in when my colleague, Jasmine Greenaway, and I decided that we could use charts to figure out who @horse_js is. In case you aren't already a big @horse_js fan, it's a Twitter parody account that quotes people out of context. It's extremely awesome.

And then, with a sinking feeling in our stomachs, we realized that we needed a chart. We wanted to be able to see what the data looked like as it occurred over time. We thought being able to see the data visually in a Time Series Analysis might help us identify some pattern or gain some insight about the twitter account. And indeed, it did.

I thought this would be easy to do with a charting library, but all the ones I tried weren't really equipped to handle the scenario of a date across the `x` and a time on the `y`. I also couldn't find any examples of people doing it online. Am I breaking new ground here? Am I a data visualization pioneer?

Probably. Definitely.

## Getting started with D3

Here's the thing about D3: it looks pretty awful. I just want to get that out there so we can stop pretending like D3 code is fun to look at. It's not. There's no shame in saying that. Now that we've invited that elephant in the room to the tea party, allow me to insinuate that even though D3 code looks pretty bad, it's actually not. There's just a lot of it.

D3 works with SVG. That's what it does. It basically marries SVG with data and provides some handy pre-built mechanisms for visualization — things such as axis. Or Axees? Axises? Whatever the plural of "axis" is. But for now, just know that it's like jQuery for SVG.

NOW. At this point you will say, "But I don't know SVG." Well, I don't either. But I do know how to Google and there is no shortage of articles on how to do pretty much anything in SVG.

We've got a chart! Call your friends! Call your parents! IMPOSSIBLE IS NOTHING!

AMAZING! Nothing there. If you open the dev tools, you'll see that there is something there. It's just an empty something. Kind of like my soul.

## D3 scales

D3 has something called scales. Scales are just a way of telling D3 where to put your data and D3 has a lot of different types of scales.

D3 scales use some terminology that is slightly intimidating. There are two main concepts to understand here: domains and ranges.

- **Domain:** The range of possible values in your data set. In my case, I'm getting the minimum date from the array, and the maximum date from the array. Every other value in the data set falls between these two endpoints — so those "endpoints" define my domain.

- **Range:** The range over which to display your data set. In other words, how spread out do you want your data to be? In our case, we want it constrained to the width of the chart, so we just pass `width` as the second parameter.

OK, so one more time, all together now… it's a LOT of code. That's undeniable. But it's not super complex code. It's like LEGO: LEGO blocks are simple, but you can build pretty complex things with them. What I'm trying to say is it's a highly sophisticated interlocking brick system.

If you made it this far, I…well, I'm impressed. D3 is not an easy thing to get into. It simply doesn't look like it's going to be any fun. BUT, no thumbs were smashed here, and we now have complete control of this chart. We can do anything we like with it.

Check out some of these additional resources for D3, and good luck with your chart. You can do it! Or you can't. Either way, someone has to make a chart, and it might as well be you.
