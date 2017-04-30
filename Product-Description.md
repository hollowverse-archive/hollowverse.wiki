# Hollowverse Product

This document gives an overview about the Hollowverse product. It is not intended as the source of truth or a technical spec.

## What is Hollowverse?

It's interesting to know what ideas and values are important to famous and influential people. What values are important to someone like Bill Gates? Does he believe a secular, Christian, or Buddhist values? Is he a Republican or a Democrat? Is he an environmentalist, or maybe an animal rights advocate? Is he more of a capitalist or a socialist?

Hollowverse was started to answer these questions.

The goal is to create a platform where users and readers can easily contribute this information about notable people.

In a way, Hollowverse is like Wikipedia, but it is dedicated to this niche and we want to go deeper into it. We also want to make it easy for anyone to contribute content to Hollowverse.

## Why is it called Hollowverse?

We asked for name suggestions on a forum and somebody came up with this name. They had an explanation for why this is a suitable name, I think they said something about hollow universe. But we picked the name because we thought it sounded cool.

## How will content be generated and moderated?

The goal and the challenge is to ultimately not have any manual human editorial oversight. Content should be fully generated and moderated by the community with the support of the platform. Each and every piece of content should be contributed and voted upon by members of the Hollowverse community. A ranking algorithm will determine how content is sorted and displayed.

## Concepts

Below are some of the main concepts of the Hollowverse platform

### User types

Currently, there are two user types on Hollowverse: contributor and reader.

#### Contributor

Is a person who has an account on Hollowverse. A contributor can add content and edit and delete their own content only.

#### Reader

A reader is a visitor who doesn't have an account. They can read and *vote on* content.

### Notable person's page

The main attraction of Hollowverse will be the pages of notable persons. A notable person is someone in whose beliefs other people may be interested. It could be an entertainer, a scientist, a business person, a politician, or anybody.

Each page of a notable person would have some or all of the following items:

* Name
* Picture
* Labels
* Summary
* Events

```
┌─────────────────────────────────────────────────────────┐                                     
│┌──────────────────┐  Religion, politics, and ideas of...│                                     
││                  │  +-+-+-+-+-+-+-+ +-+-+-+-+-+-+-+    │       │                             
││                  │  |M|i|c|h|a|e|l| |J|a|c|k|s|o|n|    │       │                             
││                  │  +-+-+-+-+-+-+-+ +-+-+-+-+-+-+-+    │       │                             
││    Picture of    │                                     │       │                             
││ Michael Jackson  │ ┌────────────────┐┌────────┐┌─────┐ │       │  Name, picture, and labels  
││                  │ │Jehova's Witness││Musician││Black│ │       │                             
││                  │ └────────────────┘└────────┘└─────┘ │       │                             
││                  │ ┌─────────────┐                     │       │                             
│└──────────────────┘ │Non-political│                     │       │                             
│                     └─────────────┘                     │                                     
│  ┌───────┐                                              │                                     
│┌─┤Summary├─────────────────────────────────────────────┐│                                     
││ └───────┘                                             ││                                     
││ Michael was born a Jehovah's Witness but upon         ││       │                             
││ reaching success, the church rejected him for being   ││       │  The highest ranked summary.
││ too "worldly." His subsequent religious beliefs are   ││       │                             
││ highly speculated ranging from Kabbalah to Islam to a ││       │  The "See more summaries..."
││ New Age spirituality.                                 ││       │  link takes the user to a   
││                                                       ││       │  page where they can view   
││ Michael was not political, never making any political ││       │  more contributed summaries 
││ contributions or...etc                                ││       │  and vote on them.          
││                                     ┌────────────────┐││       │                             
│└─────────────────────────────────────┤By: Awesome Gal ├┘│                                     
│                  See more summaries..└────────────────┘ │                                     
│─────────────────────────────────────────────────────────│                                     
│┌───────────────────────────────────────────────────────┐│                                     
││ ║ Let us dream of tomorrow where we can truly love    ││                                     
││ ║ from the soul, and know love as the ultimate truth  ││                                     
││ ║ at the heart of all creation                        ││                                     
││   Source: link.com/to/some/webpage                    ││                                     
││                                                       ││                                     
││ This shows Michael was blah blah blah...              ││       │                             
││                           ┌──────────────────────────┐││       │  Events.                    
│└───────────────────────────┤Added by: John Fantastico ├┘│       │                             
│                            └──────────────────────────┘ │       │  These are Events relevant  
│┌───────────────────────────────────────────────────────┐│       │  to the notable person. They
││ ║ Michael was very concerned about the wellbeing of   ││       │  consist of a quote, a      
││ ║ every creature                                      ││       │  source, and a brief comment
││   Source: link.com/to/some/michael-authority          ││       │  by the contributor.        
││                                                       ││       │                             
││ Michael's long time friend said that he               ││                                     
││ cared about animals. He was an animals                ││                                     
││ rights advocate.            ┌────────────────────────┐││                                     
│└─────────────────────────────┤Added by: Mr. Incredible├┘│                                     
│                              └────────────────────────┘ │                                     
│┌───────────────────────────────────────────────────────┐│                                     
└┴───────────────────────────────────────────────────────┴┘                                     
```

### Labels

Labels are an attempt to categorize notable people on Hollowverse. Labels can be about a notable person's ethnicity, profession, nationality, sexual orientation, political beliefs, or any interesting labels that can be applied to them.

We do not yet have a concrete criteria for what a label may or may not be.

### Events

An Event is anything that happened that is relevant to the notable person's politics, religion, or values. It can be something they said or something an authority said about them. It can be an action they took, like making a donation to a cause or appearing at an event.

For the event to be posted on Hollowverse, it must be first documented on an external website and then cited as a source on the event.

For the time being, we are thinking that any external web page can be a valid source. It's up to the community to up-vote and down-vote Events.

### Summary

When a Notable Person's page has enough Events, users can add a Summary. A Summary is a couple of very short paragraphs summarizing the person's religion, politics, and values.

Anybody can add a summary, and the ranking algorithm determines what summary is displayed on the main page. But there should be a page listing all summaries.

### Items discussion page

Picture, name, Label, Summary, Event, and each item should have its own unique URL with a Facebook comments box dedicated to it. 

For example, the an Event on Michael Jackson's page would have its unique URL, e.g. `http://hollowverse.com/michael-jackson/event/23894239`, which lists the Event as will as a Facebook comments box below it where readers can discuss the particular Event.

**...work in progress...**