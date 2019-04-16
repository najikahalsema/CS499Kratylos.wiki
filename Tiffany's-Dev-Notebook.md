* **January 21-25**  
     This week we met with Dr. Finkel for the first time. We took this meeting to discuss requirements. He seemed to only want us to change the structure of the website from a 2-tier database to a multi-level dynamic database. We tried to determine our user base which is relatively small and asked about what type of user we could contact to see what problems they have with the current implementation of the Kratylos website. Dr. Finkel gave us one person we are allowed to survey about their experience with the website. 

* **January 28-February 1**  
     This week we had our first stand up meeting with Jeff. We talked over concerns we had regarding getting the project start, what requirement's we got from Dr. Finkel, and what we were planning to do the next week. We cancelled our weekly team meeting because classes were cancelled due to weather. In place of this, we collaborated on a Google Doc to complete the Requirements Elicitation/Use Case Modeling Assignment in which we created two use cases:
     1. User Uploads New Data
     2. User Searches for Specific Category.
* **February 4 - 8**  
    This week we started setting up our development environment, in which we started a new Google Cloud Compute machine as per the suggestion form Dr. Finkel. I originally set this up using my UK email (tlse223@g.uky.edu) is causing a lot of problems regarding the ssh permissions and actually finding the apache2 server via browser (i.e. the index.html). I am currently implementing the kratylos-bare file that is supposed to hold the set up/installation instructions for setting up a new version of Kratylos on a bare machine. I chose a Linux/Unbuntu environment because the ability to use apt-get and things like homebrew are invaluable when installing new programs/running installation scripts. This week we also had a stand up meeting with Jeff and a team meeting to discuss dividing up the work and the problems I was encountering with the ssh connection. 
* **February 11 - 15**
This week we had a team meeting to discuss the project design as well as tackling the ssh connection problems. We are also encountering memory issues, the ../kratylos2/src/ file seems to be coping an entire version of the Kratylos system recursively taking up a large amount of data on the machine. A large part of this week was spent on working on the Ethics Essay individual assignment for CS 499 (individual though, not a team effort). 
* **February 18 - 22**  
This week we had a stand up meeting with Jeff where we talked about how we were working on the ssh connection still, but figured out that using the university email address wasn't allowing the permissions we needed to establish a ssh (even though we started the account and the VM, we still didn't have admin privileges). I rebooted the machine with a different account under my personal email and the problem was solved (thanks UK). After installing the system again I encountered a database connection problem, then decided it was a problem for next week Tiffany. After this, our team worked on the Project Plan assignment, this took a good chunk of the week to complete.
* **February 25 - March 1**  
This week I worked on fixing the database connection issue, but also started working on actually adding the extra tables and linking the database tables together. This was to aide in making the SQL calls easier. We had a team meeting to discuss what we should present to Dr. Finkel at this time just to give him an update.
* **March 4 - 8**  
This week we worked on the Architecture Assignment all week, concluding with the actual presentation. Before the presentation our entire team met in PresentationU to get feedback on how we could make our presentation better. I have really bad public speaking anxiety so I was really worried about not throwing up during the presentation (because that has happened multiple times in my college career). They included tips on how to squeeze what I had to say in between Najika and Chris so that the opportunity for something bad to happen wouldn't arise. The presentation actually went well, I think.
* **March 11 - 15**  
This week was spring break. No real work was done, as could be expected.
* **March 18 - 22**  
Much of this week was spent trying to "debug" the connection issue by searching through the error logs to see where the connection was actually breaking. I spent so much time on this and just couldn't get anywhere with it because the code for the installation files and the Kratylos website files. We decided at this point that we needed help.
* **March 25 - 29**  
This week I went to Dr. Finkel's office hours and he worked some magic with his tribal knowledge and the system was set up. I just want it known, that there were things that he couldn't fix either because he didn't know what was going on. 
* **April 1 - 5**  
At this point we just started trying to understand how the files were connected on the actual Kratylos website files to implement our changes.
* **April 8 - 12**  
More to come




WORD COUNT: 873