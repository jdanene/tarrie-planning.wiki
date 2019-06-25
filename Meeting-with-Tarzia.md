## Find purpose built event sharing platforms and find out what they do and what they don't do. 

So basically revisit our competitors. See  [Home](https://docs.google.com/presentation/d/1aln2Kjas3WEoiwd5s-2PKTkIxTD2xTAzs4Nr4Rm503U/edit?usp=sharing) for current list. 


## A problem with social-media type applications is adoption. So the below recommendations address this in some way or another. 
1. Critical Component: Integrate existing calendar into application by primarily using the Open-Source Calendar API protocol called `CalDav', which is a protocol for specifying calenders. 
    - Goal: People can participate without signing up. Make it very easy for people to create a `CalDav' account by implementing a tutorial/walkthrough. 
    - Goal: Essential feature is to integrate application with native calendars as much as possible so people won't actually have to download the application. Events just `magically' appear and sh*t. Get alerts for events -- Push notifications-- integrate alerts w/ native calendar. 
    - I'm actually not sure how to do this or if such integration is possible so we need to look into what we can actually do w/ this `CalDav' protocol. 
2. Critical Component: When a user is creating an event allow for the `invites' to be sent within the application and via `email blast'. **In the email have a link to create account in Tarrié**
3. Critical Component: Old people may not want to adapt the app so integrate as smoothly with the tools they already use, specifically email. Basically, sending emails so intrenched useful to have a bot parse the email, categorize it, make it. Essentially we want to integrate app w/ email as much as possible. 
    - Make email blasting via the app as smooth as possible
        - The interface for Outlook is robust and rich take key elements dumb it down allow users to do the same stuff w/ less clutter
    - Allow users to email blast the usual way but somehow make it easy for them to input this information into the app. 
        - Idea: When a user email blast they can CC their email on Tarrié and then we can parse the email for relevant information once it gets to our server. (name, date, location, picture) Now it is on our site and people can find event. There are some slight problems w/ this idea since permissions of who can see the event will not be set. Also, getting the date of an event and location from unstructured text source can be hard... Apple already does this sort of by automatically highlighting dates and sometimes location in an email and asking if we want to add to calendar, but what about the location?
            - This may be a machine learning problem. Could be a tractable problem since the name of event is usually in the email title. 
            - Or have the first user who receives the email blast and adds it to their Tarrie to input the relevant information into the Tarrie database by hand -- link back to real group -- in case of things not being correctly labeled. This is called crowdsourcing. 
        - I'm not sure how important this is actually, or why Tarzia seemed to think it was so important. hmmmm

## Summary

#### Common Theme. 
1. Integrate with existing critical entrenched tech as much as possible (Calendar, Email)
2. Make it so stubborn people who are in love with entrenched tech can still contribute to our platform w/o downloading anything. (Calendar, Email)
3. Simplify the services, affordances, etc., in critical entrenched that matter for event advertising (email) and organization (calendar) and put it in our tech. So the transition is smooth and we have the rich interface that users need and expect. 
4. Make it for people who don't really want to learn the new tech and aren't part of the platform to still advertise their product on our platform w/ little effort. This is basically the email bot idea. 

#### These themes tackled the problem of `adoption.` Getting general user adoption is a key problem that needs to be solved w/ social media type applications. 

#### Rapid Prototyping:
So some of these features do not need to be implemented immediately. For instance, the parsing of events sent via email -- as long as the sender CC's the group email WE CAN PARSE THE INFORMATION BY HAND? Why? We need to build a product quickly to ***convince*** people that it is a good idea. So, pivot quickly, people have this, don't like this, remove it. Be hacky at first to get the minimal viable product out

### Identify the key users of this group
I'm not sure about this I split this up into senders and receivers. Senders would be people who run mailing-lists for different groups like University Admins, and also anyone who runs a student group. Receivers would be anyone who wants to know whats going on. .... but Tarzia said this was too general 

However, Tarzia was satisfied with me re-shifting the focus from commercial buildings + universities to just universities. 

After we identify key users keep testing product on a sample of these key users
- Bruce Lindvall -- Guy we already interviewed. 
- Brianna Mello -- According to Tarzia email blast CS faculty with shit all the time-
- Susan Jackman - Administrative Director of Kellogg Phd Program. 