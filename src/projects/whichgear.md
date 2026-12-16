---
title: WhichGear
intro: WhichGear - A gear display you can see, or hear
description: How I designed WhichGear, an iPhone app that shows and speaks a bike's electronic gears, with accessibility built in from the start.
order: 0
cardTitle: "WhichGear: A gear display you can see, or hear"
cardImage: /assets/img/WhichGear.svg
cardAlt: WhichGear logo
---

{% figure "/assets/img/WhichGear/WG1.jpg", "Two iPhones showing WhichGear in dark mode. The first shows front 50 and rear 17 in large numbers, above bars for each chainring and sprocket with the selected ones filled in. The second shows front 50 and rear 34, with the selected sprocket in amber and a band across the bottom with a warning triangle and the word 'Cross-chaining'." %}

<p class="lede">WhichGear is an iPhone app that tells you which gear your bike is in. You can stick your phone on the handlebars and read it in really big numbers, or you can have it read out to you if looking at a screen isn't an option.</p>

## At a glance

- **Client:** me, it's my own project
- **My role:** design, accessibility and product decisions, with Claude as my coding assistant
- **When:** December 2026
- **Deliverables:** an iPhone app in SwiftUI, the logo and icon, and the [WhichGear website](https://karlgoldstraw.github.io/whichgear/)
- **Status:** coming soon to the App Store, and it'll be free

## First, some bike stuff

Shimano make electronic gears called Di2. You press a button and a little motor does the shifting. WhichGear listens to them over Bluetooth and shows you what gear you're in, how much battery you've got left and whether you're cross-chaining.

Cross-chaining is when your chain is stretched at a steep angle, like being in the big chainring at the front and one of the biggest sprockets at the back. It wears everything out quicker and wastes a bit of your effort.

I'd already made a version of this for Garmin bike computers. On an iPhone there's a lot more to work with for accessibility, because VoiceOver, larger text, speech and Reduce Motion are all there waiting to be used.

## Who it's for

Somebody out on the road with their phone on the handlebars only gets a quick glance at it, so everything needs to be big and obvious.

But I also wanted it to work for blind and partially sighted people riding on a turbo trainer (that's a stand that turns your bike into an indoor one). They might never look at the screen at all, and they should still get everything the person glancing down gets.

## What if you can't see the amber?

The cross-chaining warning is amber, and it's very easy to stop there and call it done. So I made sure you could take the colour away completely and still know what's going on.

The gear you're in is a solid bar and all the others are outlines. The gears to avoid have a bracket underneath with the words "Cross-chain zone", and when you're in one of them you get a warning triangle and the word "Cross-chaining" along the bottom. Same with the battery, there's a percentage sat next to the icon.

{% figure "/assets/img/WhichGear/WG2.jpg", "The same cross-chaining screen on two iPhones in light mode, once in colour and once in greyscale. Without colour, the solid bar, the bracket labelled 'Cross-chain zone', and the band with a warning triangle and the word 'Cross-chaining' can all still be told apart.", "The cross-chaining warning in colour, and then in greyscale" %}

There's always a gap at the bottom of the screen for that warning, so the gears don't jump about when it turns up.

Amber text on a white background is pretty much unreadable, so in light mode the bracket and its label are a dark orange, which is 4.8:1 against the white. In dark mode it's amber on black at 12.7:1, and the black text on the amber warning is the same.

## Making it talk

This is the bit with the most going on. What do you say when someone shifts four times in two seconds?

You say the last one. WhichGear waits a quarter of a second for things to settle and then tells you the gear you've ended up in, otherwise it'd still be reading out gears you left behind ages ago.

The first version just said "50, 17", which is fine if you can remember which number comes first. Now it says "Front 50, rear 17".

Warnings needed some work too. If you changed gear whilst it was warning you about cross-chaining, it would cut itself off halfway through. Now it always finishes the warning, then tells you the latest gear. It also tells you what to do about it, so you'll hear "Cross-chaining. Front 50, rear 34. Change down."

If you've got music or a training app on, WhichGear turns it down whilst it's talking and back up again afterwards.

You don't need to be a screen reader user to have any of this, it's just a switch in the settings. If you do use VoiceOver then WhichGear leaves the talking to VoiceOver, so you get the voice and speed you've already set up and you don't hear everything twice.

## And with VoiceOver

There are 14 bars on that main screen, and nobody wants to swipe through 14 bars. They only repeat what the numbers say, so I've hidden them from VoiceOver and put both gears together as one thing: "Gears, 50 tooth chainring, 17 tooth sprocket".

It'll also tell you when the Bluetooth connection changes. If it's looking for your bike, the screen says so and tells you what to try, which is usually pressing a shift button to wake the Di2 up.

## Bigger text (up to a point)

The text gets bigger with whatever size you've set on your iPhone, and longer messages scroll. The gear numbers are already about as big as they'll go.

I'll be honest though, not everything grows all the way. The labels and the bar along the top of the main screen stop before the very biggest sizes, because any bigger and they start squashing the gear numbers, which are the whole reason you're looking at it.

{% figure "/assets/img/WhichGear/WG3.jpg", "Three iPhones in dark mode. The first shows 'Looking for Di2' at the standard text size. The second shows the same message at the largest text size, where it fills the screen and scrolls. The third shows the cross-chaining screen at the largest text size, with bigger labels, battery level and warning.", "Standard text size on the left, then the largest size on two different screens" %}

## Testing it

I'm aiming for WCAG 2.2 AA. Every time I propose a change to the code, it automatically takes screenshots in light mode, dark mode and with the text at its largest, so I can see if I've broken something. There are also tests for what the app says out loud, right down to the wording of the warnings.

On the bike side, it's only been tested with Shimano 105 Di2 12-speed so far. Other Di2 gears with Bluetooth should work, but I haven't tried them yet.

## What I learned

Getting the app to speak was one thing, getting it to say something useful at the right time was another. Nearly all of the changes I made to the speech were about when to talk, when to shut up and which words to use.

If you fancy a go, you can [try the display on the WhichGear website](https://karlgoldstraw.github.io/whichgear/#demo), no bike needed. It works with a keyboard and a screen reader too.
