# Developer Diary

An infrequently-updated set of posts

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