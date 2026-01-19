# In Defense of the Ternary Statement

*Source: CSS-Tricks, April 2019*

---

Some months ago I was on Hacker News (as one does) and I ran across a (now deleted) article about not using `if` statements. If you're new to this idea (like I was), you're in a for a real treat. Just search for "if statements" on Hacker News. You'll get articles proposing that you might not need them, articles that refer to them as a code smell and even the quintessential "considered harmful." Listen, you know a programming concept is legit when people start suggesting that using it is actually gonna hurt somebody.

And if that's not enough for you, there is always the "Anti-If Campaign." If you join, you get a nifty banner and your name on the website. IF you join. Oh the sweet, sweet irony.

The first time that I ran across this bizarre "if anathema" phenomenon, I thought it was interesting, but probably just more people mad on the internet. You are always one Google search away from finding someone who is mad about anything. Like this person who hates kittens. KITTENS.

Some time later, I was watching Linus Torvald's TED interview. In that interview, he shows two slides. The first slide contains code that he deems is "bad taste." And the second is that same code, but in what Linus would consider, "good taste."

I realize that Linus is a bit of a polarizing figure, and you might not agree with the "good taste" vs. "bad taste" phrasing. But I think we can universally agree that the second slide is just easier on the old eye balls. It's concise, has fewer logical paths to follow, and contains no `if` statement. I want my code to look like that. It doesn't have to be some genius algorithm (it never will be), but I think it can be clean, and remember what Billy Corgan of Smashing Pumpkins said about cleanliness…

> "Cleanliness is godliness. And god is empty. Just like me."
> – Billy Corgan, "Zero"

So dark! But what an amazing album.

Aside from making your code look cluttered, `if` statements, or "branching logic," requires your brain to hold and evaluate two separate paths at one time along with all of the things that might occur on those paths. If you nest `if` statements, the problem intensifies because you are creating and tracking a decision tree and your brain has to bounce around all over that tree like a drunk monkey. This kind of thing is what makes code hard to read. And remember, you should write your code thinking of the moron who comes after you that is going to have to maintain it. And that moron is probably you.

As my own favorite moron, I've been making a conscious effort lately to avoid writing `if` statements in my JavaScript. I don't always succeed, but what I've noticed is that at the very least, it forces me to think about solving the problem from an entirely different angle. It makes me a better developer because it compels me to engage a part of my brain that is otherwise sitting on a beanbag eating peanut M&M's while the `if` statement does all the work.

## The much maligned ternary

When I first started as a programmer, people used to say, "Never use a ternary. They are too complex." So I didn't use them. Ever. I never used a ternary. I never even bothered to question whether or not those people were right.

I don't think they were.

Ternaries are just one-line `if` statements. Suggesting that they are implicitly too complicated in any form is just… not true. I mean, I'm not the frostiest donut in the box, but I have no problems at all understanding a simple ternary. Is it possible that we are infantilizing ourselves here just a tad when we say to always avoid them. I think that a well-structured ternary beats an `if` statement every time.

Let's take a simple example. Say we have an application where we want to test and see if the user is logged in. If they are, we send them to their profile page. Otherwise, we send them to the home page. Here is the standard `if` statement to do that…

```javascript
if (isLogggedIn) {
  navigateTo('profile');
}
else {
  navigateTo('unauthorized');
}
```

That's a damn simple operation to split out over six lines. SIX LINES. Remember that every time you move through a line of code, you have to remember the code that came above it and how it affects the code below it.

Now the ternary version…

```javascript
isLoggedIn ? navigateTo('profile') : navigateTo('unauthorized');
```

Your brain only has to evaluate one line here, not six. You don't have to move between lines, remembering what was on the line before.

## Other things you can do

### Assignment

One of my favorite tricks (which I used above), is a one-liner to check if an item is null and then reassign it if it is. You do this with an `||` operator.

```javascript
user = user || getFromLocalStorage('user');
```

And you can go on forever like this…

```javascript
user = user || getFromLocalStorage('user') || await getFromDatabase('user') || new User();
```

### Multiple conditions

You can provide multiple conditions to a ternary. For instance, if we want to log that the user has logged in and then navigate, we can do that without needing to abstract all of that into another function. Wrap it in some parentheses and provide a comma.

```javascript
isLoggedIn ? (log('Logged In'), navigateTo('dashboard')) : navigateTo('unauthorized');
```

That's my pitch on the misunderstood ternary and logical operators. I think that they help you write clean, readable code and avoid `if` statements entirely. Now if only we could get Linus Torvalds to sign off on all this as being "good taste." I could retire early and and live the rest of my life in peace.
