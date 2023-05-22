# Reflections on Meetup project

### Code I'm proud of
* setting up my custom validator functions in a separate file helped with reusability.
* utilizing my validateQueryParams function as middleware which added options to the request object felt like it made sense
### Code that could use improvement
* I think my queries could have been more efficient. I could also go back and refactor by creating helper functions that handle common queries, like querying the Memberships table for the current user's membership status.
### Code I find maintainable/clean
* The helper functions I created for 403 authorization and 404 not found response are clean and reusable
* Those functions made the code DRYer as I only had to invoke those helpers when I needed a authorization/not found error.
### What I struggled most with
* Designing the queries to be as efficient as possible. I need to go back and clean up some of the queries. I mostly was just getting them to work.
* Otherwise, dealing with the ambiguity of API doc requirements was a bit challenging at first. I was always clear what exactly need to be done, so I had to infer based off of vague requirements at times. I improved A LOT throughout the week on this though.
### What I learned as a solo programmer
* I learned I can be self-sufficient and can figure things out on my own even in the face of ambiguity.
* I learned I am good a managing my time and taking things step by step
### Tools used to improve workflow
* The kanban board was a useful tool to keep things organized.
* A JSON formatter chrome extension was very helpful
* GIT was the ultimate tool really
### What I would have done differently
* I would have considered adding more varied seed data so testing the endpoints in the beginning would have been more robust
### pushing through
* the beginning of the week was tough as it was a lot of work ahead and some vague requirements/unclear documentation but I was able to keep it together and perform
### Excited about working on in future
* I'm excited to get into designing more complex schemas with larger databases that contain many tables
### What I learned about backend development
* I learned a lot about how data flows through an application through requests/responses
* Learned more about how schema design determines the structure of queries
* Learned more about security and authentication and what goes into maintaining a secure application
### If I was given a similar project
* I would absolutely be able to complete a project like this without instruction. I have the skills to do it and the research skills to learn about what I can't do
### advice to other developer
* break the project down into it's smallest components and take them step by step. When dealing with large projects, it's important to break things down into the most actionable steps and go from there
 


