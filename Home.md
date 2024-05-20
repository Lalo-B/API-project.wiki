Welcome to the API-project wiki!

questions for me to answer tonight

Was there something that you really struggled with and had to come up with a creative solution for?
I was having trouble checking if the request body was empty due to an empty object being truthy so I came up with calling the object.keys method to create an array of the keys of the object and checked the length of the array to see if it was empty.

Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.
I could improve the error handling logic to be used 100% of the time and not need to return the errors in the route handlers to clean up the code.

Is there any section of code that you think is particularly clean/maintainable?
At the moment nothing comes to mind. I would definitely like to review my code in the future to refactor what i can.

Was there anything you did to make the code DRYer?
i used a function which created one spot using the faker dependency and looped it 20 times to get 20 spots of seed data. 

What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?
one of the things i struggled with was organizing myself sooner so that i have a clear path to follow for every day. It wasn't until the end of this project that i gave myself that clear path and it helped me run down a list of what i needed to complete. this is where my most productive days were.
 
What did you learn about yourself as a solo programmer?
if i begin to feel lost I find it harder to focus and become less motivated. I tried shifting focus whenever this occurred.

Were there any tools that you used improve your workflow?
One of the biggest tools I used to focus were actually noise canceling headphones and some quite music. It kept me from getting distracted and helped my mind to stay on topic.

Is there something you would have done differently if you were to do it over again?
many things. My first change would be to have started with my database. Next I would have set up the testing suite and started following along those tests using the API documentation in the readme. from there it would be smaller changes to my work flow, I never tried the short break method and often just went to work for hours on end.

Is there something you would like to have done but didn't have the time to do? How would you have approached that feature or task?
I would have liked to create a better implementation for an empty body coming from the request. I also wanted to set up middleware to handle errors so that I could get a better understanding of where the errors are going and stopping instead of being more explicit and adding error handling code inside each route.

Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going?
Many times. Each road block kept adding to the feeling, whether it was getting accustomed to render and how they show errors or having my code break  due to dependencies. I wanted to fully understand each error i was getting but eventually i needed to ignore that and make more progress.

Is there something that you're excited about working on more in the future?
I want to get the front end working so that i can better see the logic come into play.

What did you learn about backend development?
This project helped me better understand the git workflow and how we treat the main/ production stuff vs the testing dev code. I also learned more about the understanding needed to implement ideas into code. the biggest example of this was when i was working the bookings routes which had a lot of conditionals.

What parts of backend development are a good fit with your interests and goals? What parts are not?
I think overall I enjoyed the development process and actually being able to write code to work on a problem. My biggest gripes come from felling unable to implement a solution, which usually means I need a break to shake things up.
 
If you were given a similar project to do now, do you think you could do it independently without an instructor? If not, how can you approach the next project with that in mind as one of your project completion goals?
I think so. After seeing and interacting with all the different errors I'm better equipped to handle these in the future. I would still need some help starting the set up and I would like to better understand the dependencies they had us use but aside from that I think so.

What other features can you add to your project?
I can add a favorites table to have an easy place for users to find previously visited places or places they found that had good reviews. Its also missing the transaction portion of code which would be necessary for a real production site. I would also want to add groupings for different things like same cities or similar areas.

Is there any advice you could give to another developer looking to do the same thing as you?
if they're about to start this project Id recommend getting the testing suite working and tell them to get that database working 100% in development first before worrying about deployment.