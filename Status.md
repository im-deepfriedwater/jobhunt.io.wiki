Enum to denote current status of application:

(WIP)

0. Going to apply (optional, user has to specify this on entry)
1. Applied (default if the user doesn't specify)
1. Scheduling 1st interview
1. Mid-interview process
1. Final stage
1. Offer received
1. Didn't get it
1. Turned down
1. Haven't heard back
1. Opted out of interview process (I'm imagining this to describe someone who asks to leave the interview process mid-way for some reason.

System design impact:
- I think it would be good to be able to see the history timestamped of changes. I need to see if databases let you fetch a changelog easily else we'll need a specific table to track updates. 