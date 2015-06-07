\* "useragent" - a machine/browser

### Cookies
  - Cookies are used to provide stickiness for users.
I.e , if a user receives b they should continue to do so on the next visit.

  - For anonymous users, the conduction is random, and the best we can do is save cookies.
If the user changes user agent we have no means of identifying the same person, and stickiness can be lost.

  - For registered users, we use the uid as a seed for conduction, thereby providing consistent results regardless of the useragent.
Since this is consistent, you might think we don't need to save the cookie, but in fact it is needed to enable the 'pause' feature.

  - The cookies are saved separately.
One for anonymous experiments (shared by all anonymous users / experiments) on a given useragent, and another one per uid.
    - The reason for this 'per uid' - so every user receives their very own unique experience, regardless of other users sharing this useragent (think shared household, two people with different accounts).
    - The reason the anonymous must be saved separately even when a user is logged in - because if and when the user logs out we still want the 'anonymous experiments' to retain stickiness
(And without the uid we wouldn't know which cookie to read)


### The problem
When an experiment is paused, stickiness may be lost (if a user changed useragents).
In order to solve this you can enable server side state.

### The tradeoff
  - Cookies: no overhead, but you may loose stickiness sometimes (when an experiment is paused and a registered user changes the useragent).
  - Server side state: overhead of another hop (for read, if conduction occurs then another for write) , but you gain correctness
See [here](https://github.com/wix/petri/wiki/Integrating-Petri-into-your-app) for how to config your app to use server side state. Default is 'off'.

  - Therefore, you probably want to configure the server side state only for appropriate services (probably in your 'registered users' segment, thus allowing any 'public' segment to retain its SLA and not pay the overhead).


  - Petri's implementation tries to save overhead wherever possible:
    - Cookies override db state - so if cookie exists - the extra hop is avoided.
    - If a conduction was made, write state back to db as an async call, so user request returns immediately.
    - State is read from server iff conduction is on registered scope and it is an a/b test (not feature toggle) and  if a user exists in context etc.
    - when using the 'conductAllByScope' api state is brought once for all experiments.