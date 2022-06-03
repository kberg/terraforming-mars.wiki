# Developer Diary

An infrequently-updated set of posts

## 2022-06-02

I've really been almost exclusively focusing on database API, which means that you'll see very few features for a while. It does seem that I broke undo, and I really need to prioritize fixing it. I will. It's just something I know so little about, and I'd rather just kill it for now. :D

### Database

I've been changing and updating the API, and generating a couple of tests in the process. Here's what I've come to understand:

1. A game is _completely eliminated_ from the server after 10 days. You can't even clone it. There are good reasons to host your own server. This is one of them.

2. Logs seem to take up about 30% of the `games` table. I had expected it to be much more. For reasons I won't go into, about half the log entries are duplicates, so a logs optimization would still only remove about 15% storage. Not the 80% drop I was hoping for. So even if we focus on significantly droping logs, it won't make a meaningful difference.

### Card help

I added a new feature which turned out to be dead simple if I didn't care about internationalization or good UI. It's the new help icon. It could open a deluge of questions and options, so one thing at a time.

### Aridor

There was recent issue with Aridor; it was totally broken. I found the source of that break finally. Kind of embarrassing poor code on my part. But, it's fixed. What a relief.

## 2022-05-29

Happy Memorial Day weekend in America! I wanted to throw out a couple of updates.

### Internationalization

Thanks to everyone who is providing translations! I wish it were easier. More big translations are coming for German - the translations are done I just need to get to it.

### Undo

Looks like I broken undo. A couple of reports are saying so. We don't support undo very well, and I almost don't want to have to go fix it, but I'll take a look shortly.

### Roadmap Update

I posted a possible roadmap earlier this month at https://docs.google.com/document/d/1r1F4CFJDy6_yXei-4dsCdBL4B6SDlvSJHw3g1dPmjsI/edit#heading=h.yj2prikbf94n and it almost generated no communication at all. That's too bad.

### Undo, and the database

I was going to start trying to deal with an undo solution, but there's a saying in software when trying to fix one thing means fixing something else first, which means something else. It's called "Yak Shaving" because the story is that in trying to fix the prior thing that is necessary for you to get progress, you eventually find yourself in a field with shears and a yak.

Well, in order to implement undo I would need to raise database consumption. How much do we use?

```
terraforming-mars::DATABASE=> SELECT pg_size_pretty( pg_database_size('REDACTED') );
 pg_size_pretty 
----------------
 6124 MB
(1 row)

terraforming-mars::DATABASE=> SELECT pg_size_pretty( pg_total_relation_size('games') );
 pg_size_pretty 
----------------
 5703 MB
(1 row)

terraforming-mars::DATABASE=> SELECT pg_size_pretty( pg_total_relation_size('game_results') );
 pg_size_pretty 
----------------
 413 MB
(1 row)
```

Our database holds 10GB, which means that if we double the amount of rows in the database, we'll run out of space.

So, OK, I guess my priority is to reduce database size. But before I can analyze that, I need to rewrite all our our database code so it is easier to test. What would make the database code easier to test? Using modern `async` `await` standards. Which is what I am doing now. But what's getting in the way? I broke the most recent undo. Yak shaving.