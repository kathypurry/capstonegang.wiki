What data does our database hold?

User Table
-> Username, Email, Password, ID
-->username is an alias for the user chosen by the user
-->email to provide a unique method of contacting users and so username need not be unique
--> password created by user and can be anything the user desires
--> serialized Id unique to every user created by the database itself on entry

Stat Table
-> Most Common Mistake (MCM), Avg_Speed, Avg_Accuracy, Save_Point
--> MCM is calculated by most commonly missed key 
--> Avg speed is calculated by a mean of speed of all sessions.
--> Avg accuracy is calculated by a mean of percentile scores of all sessions.
--> Save point TBD (revise after FireBase lesson)

Snippet Table
-> Difficulty, Snippet
--> Difficulty (1-3) is a sorting point 
  --> 1 (Easy)
         ;;; @@@ @!@ #$#
  --> 2 (Medium)
         const randNum = (hero-health-stat, stab()) => {};
  --> 3 (Hard)
        const randNum = (hero-health-stat, stab()) => {}; but less 
        forgiving of mistakes and less time to complete the task
--> Snippets are stored strings of code snippets 







