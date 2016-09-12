Issue [#74](https://github.com/StoDevX/AAO-React-Native/issues/74) 

***

**@elijahverdoorn:**

Given that we are already storing user's usernames and passwords, can we make it easy for students to input their hours into TES?

:+1: 1 :heart: 2 

***

**@hawkrives:**

Whoo boy.

See https://www.stolaf.edu/people/rives/cgi-bin/get-tes.py/, when it's working, and https://github.com/StoDevX/sto-tes-calculator

I've actually built this once, in Pythonista for iOS.

It's doable.

***

**@hawkrives:**

I'd like to split this into two phases: one, taken from my TES calculator, that shows you

- your jobs
- you pick your work award
- the amount you've earned overall
- the number of hours you've worked overall
- the number of hours you can still work
- the number of weeks until work ends
- the number of hours you need to work per week to make your award

and then, phase 2, which lets you edit and submit your TES timecards.

Dan Beach is/was working on integrating the above information into the TES somewhere.

***

**@hawkrives:**

Actually, as soon as I finish the SIS view (mainly the networking) I'll be able to do part 1 of this view.

I've built it twice before, once in react and once as a server-side python cgi script.

***

**@elijahverdoorn:**

Cool, but that's not going in v1. We don't have time to test that the way that I'd want to, not to mention the fact that I don't have a timecard to fill out, since it's summer. We can look to 1.1 for that feature, when I'll have a timecard to do.

***

**@hawkrives:**

I have a timecard actually!

***

***@drewvolz:***

I had an interesting idea for this. To prevent timecards from being filled out at the end of each month (we are probably all guilty of this), what if we approached this with the mindset of: filling out the time card is a hassle. How can we make this more convenient?

We could eventually develop a timer that would keep track of time worked. You open the TES portion of the app, and the view that greets you is a timer, ready to track hours. The worker starts the timer and continues to go about their work. At the end of their shift, they open the app again and hit stop. This process has now collected the shift length as well as starting and stopping times. At this point, we can do a few things.

Present a final timer interface to allow adjustment of the starting/stopping times in a flexible way.
Move this data into the appropriate table cells on the TES WebView.
Once the worker gives it their final approval and is satisfied with the times they are submitting, they save their time into the TES. I think we should avoid auto-submission at all costs... we do not want to mess with St. Olaf payroll and have fingers pointed at us. It is purely up to the worker to hit save on their data.

This is trying to eliminate dealing with the table cells as much as possible, as well as prevent the need to enter in data in one swoop before a pay period, hopefully making for a more pleasant experience working with the TES.

:+1: 1  
