# What questions should we ask when starting a new project or feature.

Started as questions but some have some philosophical undertones to know why you have to think about the question.


1. What is the ultimate goal of this project?
    - Not the perceived goal but what would the ultimate goal be?
    - Example: (Bad) We want to improve the amount of time spent on UW.
    - Example: (Good) We want to take an applicate from signup to funded in less than a day. 
    - Knowing the actual goal changes how you should attack any problem. Its the first choice you have to make and you should spend a lot of time here.
1. What are the limitations with your current handling of this problem?
    - This could anything but make sure you know the bottlenecks in your system.
    - It could be man power, or we have no solution yet this is our first attempt, etc.
1. Why is this the most important thing that we can be doing with our time?
    - You must make the argument that this is the largest bottleneck or that it solves the problem that moves the largest bottleneck to something else. 
    - All projects should be solving the largest problem. 
    - They have the possibility to remove the need to solve the other problems that you currently have.
    - If you have a product and no customers you better figure out the the customer thing. Note that there are 5+ different avenues to go there from outreach to conversion but the issue is front of funnel in some capacity or your product sucks worse than the alternative. 
1. What metrics will determine if this project is a success or a flop?
    - Decide these now or else they will always be a moving goal post. 
    - That is fine for personal development but for production products and problems you better be able to measure success and failure. 
    - Failure is learning and should not be punished. Lack of effort is punishable but not coming to the wrong solution.
1. Where does the input data live, how can it be accessed and what is the structure?
    - Now we are getting a bit technical but if you do not know this then you do not know the limitations of you plan.
    - If you do not know the limitations of the plan then you do not know why this is the most important thing. You probably also have no idea what the ultimate outcome looks like cause you have no idea what the input looks like. (Bad!) Go exploring the data, then start over. Your answers are likely to change.
1. What does the output of the work look like?
    - This could be physical like a website it could be a bit more abstract like the data flows through the system with no bottlenecks.
1. What is the structure of the output data? 
    - Not JSON but what is the JSON schema or not Postgres but what does the database schema look like?
    - Vital to know the input data schema and output data schema with those two pieces of information you can build pretty much anything within reason.
1. Who is in charge?
    - Not like the boss but who owns the project and gets to make the final calls on the complex decisions?
    - Why are they in charge? Do they have the most expertise or best throrough solution of the problem already built or implemented? Have they handled this specific problem before and know the right solution from the pain of doing it already?
    - It is important that this is not a heirarchy decision but one that actual makes sense given the circumstances of the project. (Don't put a data engineer in charge of building a JS frontend UI and vice versa.)
    - Does this person know enough about the core business that they are going to be affecting to make the right decisions? Probably easier to teach this than a JS dev data engineering, but it is an important part.
    - Who is the support staff? These can be other devs or the team the product is being built for, could be focus groups. Define these people up front and know what their roles are and what it looks like to be a good contributor in that role.
    - Who on the tech team is going to sit there and watch the non-tech person do their job for multiple days to understand the nuances of the flow and decisions that they make that they forget to write down in their writeup of how to do the thing.
    - There is a big difference between a good and bad feature/bug report. Make sure to define these upfront.
1. Who is going to document the current flow?
    - This is probably a pair of people one tech and one highend user. 
    - The goal is to capture the flow but importantly the nuances of the things that are not in the original write up of the problem. 
    - We want possible suggestions for pain points that the worker has just accepted as "part of the job"?
    - If there's video of them doing it that we can analyze even better. So we can watch it back and study the process.
1. Is the a physical drop dead deadline?
    - If not then we should have regular updates but sometimes complex problems take time to build solutions. 
    - Deadlines do no help motivate engineers that want to solve the problem right. If you just want a solution you can vibe code it yourself nowadays.
    - Some projects do have deadlines. The solar eclipse happens on a specific day and time in a specific location. If you are solving a problem around something like this or a policy is changing and you need to be out in front of that. That is where you have strict deadlines. 
    - Note that you should tell the devs/workers ahead of time why and ask them to work beyond normal hours to get it done. Then reward them with a sabbatical or holiday if they want it.
    - Most projects do not have these deadlines. Treat them accordingly. Get the right solution not just a solution.
1. Are there any limitations on what tech we can use to solve the problem?
    - Some companies need deals in place to use certain software on enterprise level solutions.
    - We should build the tech stack out at the start and put it through the paces before committing.
    - This is an important portion of the tech team planning stage. If you do not know the limitations of the software you are about to put in production you are screwed when something goes wrong or you run into one of those limitations and have to start over.
1. What are all of the connections and tools required to make this project happen?
    - This is an extention of the tech stack. 
    - It should almost certainly be in the design document.
    - How does interacting with these services change our project. Justify each one.
1. 

