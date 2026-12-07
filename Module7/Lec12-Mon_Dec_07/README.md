CS415 - Monday, December 07 - Lecture 12 - Module 7

# Topics:
* [Opening Exercises](#opening-exercises)
* [Submitting Today's Exit Ticket](#submitting-todays-exit-ticket)
* [Is Your API Ready](#is-your-api-ready)
* [One App, Three Kinds of Operating System](#one-app-three-kinds-of-operating-system)
* [The Front End](#the-front-end)
* [Break](#break)
* [Work Time](#work-time)


------------------------------------------------------------
# Announcements

*   This is the last week of the block. **All submissions must be made by 11:59 pm on Friday, December 11.** Nothing can be accepted after that.
*   This week you add the last layer of your project: the website. It calls the login and registration endpoints from Week 6, so finish those first if they are not working yet.
*   Start your AWS Academy lab and your database EC2 instance at the beginning of class. They take a few minutes.

## Build with AI: From Prompt to Published

Join us next **Wednesday, December 9** at 4:30 PM in Room 707 for a fun, hands-on workshop with GDG on Campus Ensign College!

- In just 60 minutes, you will build and publish your own website using Google Gemini, step by step. 💻
- No coding experience is needed. Students from all programs are welcome!
- Bring your laptop, bring a friend, and we'll see you there! 🎉
- RSVP here: https://gdg.community.dev/events/details/google-gdg-on-campus-ensign-college-salt-lake-city-united-states-presents-build-with-ai-from-prompt-to-published/


# Action Items

## Due Friday, December 11 at 11:59 pm

0.  [CS415 Final Assignment](https://ensign.instructure.com/courses/27288/assignments/1629916)
0.  [Ponder and Respond Final - Learning, Growth and Service](https://ensign.instructure.com/courses/27288/assignments/1629927)
0.  [7-Week Block Evaluation](https://ensign.instructure.com/courses/27288/assignments/1629914) (does not count toward your grade)


## Before Wednesday

*   Have the website running on your computer and logging in against your API in AWS.
*   Wednesday we put the website in an S3 bucket and walk through what the final video must show.


# Opening Exercises

### Song *Hymn: #223 [It Came Upon the Midnight Clear](https://www.churchofjesuschrist.org/media/music/songs/it-came-upon-the-midnight-clear)*

### Prayer

### Today's Spiritual Thought

For six weeks the course pages walked you through each step. This week you put the whole system together, and in the final you run it and explain it on your own. The Lord does not want to command us in all things. He wants us to choose good work and do it with our own initiative. What good cause could the skills you have built here serve?


### Scripture

> For behold, it is not meet that I should command in all things; for he that is compelled in all things, the same is a slothful and not a wise servant; wherefore he receiveth no reward.
>
> Verily I say, men should be anxiously engaged in a good cause, and do many things of their own free will, and bring to pass much righteousness;
>
> -- [Doctrine and Covenants 58:26-27](https://www.churchofjesuschrist.org/study/scriptures/dc-testament/dc/58?lang=eng&id=p26-p27#p26)


### Discussion Questions

0.  Which part of this project did you figure out without a step-by-step page? How did that feel?
0.  What is the difference between finishing an assignment and being "anxiously engaged" in your learning?
0.  How could you use what you learned in this course to bless someone else?

This week's [Ponder and Respond Final](https://ensign.instructure.com/courses/27288/assignments/1629927) asks these same kinds of questions. Read President Hinckley's talk before you begin writing.


# Submitting Today's Exit Ticket

Part of your grade in this class depends upon your attendance. You will help me record your attendance by following these steps:

0.  Find the announcement in our Canvas course titled Module7/Lec12-Mon_Dec_07
1.  Read it and pick one of the questions to respond to
2.  Post a response to the announcement


## Exit Ticket Questions

Pick **one** to answer in your Canvas reply:

0.  In one sentence each, where do your database, API, and website run, and what do you manage in each?
0.  How far did you get today: site running locally, logged in, registered a new user, or found that user in pgAdmin?
0.  What is one thing about the front end that you are still unsure about?


# Is Your API Ready?

The website you add this week is only a front end. Every page gets its data from your API in AWS, so check that first.

0.  Start your AWS Academy lab and wait for the green dot.
0.  In the console, make sure the region is **us-west-2**.
0.  Start your database EC2 instance.
0.  In ECS, open your service and confirm a task is running.
0.  In a browser, open `http://` + your load balancer's DNS name + `/users/`.

Did data come back? If not, fix this first. The website cannot work without it.

## Think about it

*   Your load balancer returns nothing. Name two layers that could be the cause.


# One App, Three Kinds of Operating System

This course is called Operating Systems. By Friday your project runs on three very different kinds of one.

| Layer    | Where it runs                        | What you manage |
| -------- | ------------------------------------ | --------------- |
| Database | Ubuntu on an **EC2** virtual machine | The whole OS: updates, disk, ports, starting and stopping it |
| API      | A **container** on ECS Fargate       | Only your image. AWS runs the host. The container holds just the parts of an OS the API needs |
| Website  | Files in an **S3** bucket            | Only your files. S3 is **Software as a Service (SaaS)**. An OS and web server still exist, but you never see them |

## How a request travels

0.  Your browser downloads the website's files from S3.
0.  The website calls your API through the Network Load Balancer.
0.  The API reads from and writes to the database on EC2.
0.  The answer travels back the same way.

## Why keep them separate?

*   **Each layer knows only the address of the next one.** The website knows the API's URL. The API knows the database's connection settings. Nothing else.
*   **You can change one layer without touching the others.** Move the database, scale the API, or redesign the website on its own.
*   **Problems are easier to find.** When something breaks, you can test each layer by itself.
*   **Each layer gets the kind of OS that fits it.** Full control where you need it, less work where you do not.

## Think about it

*   If you moved the database to a new EC2 instance, which layer would need a change? Which layers would not?
*   Why does a VM give you more control and also more work than S3?


# The Front End

The **front end** is the part of an app that runs in the user's browser. Ours is written with **React**, a JavaScript library that builds a page out of small pieces called components. When a page needs data, it uses `fetch` to call your API.

Steps: [React Website - Running Locally](https://ensign.instructure.com/courses/27288/modules/items/3250514)

## Get the code and point it at your API

0.  Copy the [cs415_website source code](https://github.com/Ensign-College/cs415_website) into your own GitHub repository named `cs415_website`.
0.  Open `.env.development`. Set `REACT_APP_API_URL_BASE` to `http://` followed by your load balancer's DNS name.
0.  Do the same in `.env.production`.

Two details matter:

*   Include `http://` at the front.
*   Do **not** end the URL with `/`. The code adds `/users/` and `/login/` itself.

## Run it

0.  Open a terminal in the `cs415_website` folder.
0.  Run `npm install`. It takes a few minutes and prints warnings. That is OK.
0.  Run `npm start`. When it says **webpack compiled**, your browser opens http://localhost:3000.
0.  The main page shows the API URL it is using. Check that it is yours.

React reads the `.env` files only when it starts. If you change one, stop `npm start` with `Ctrl-C` and run it again.

## Your turn: test it

Follow [Website - Testing the API](https://ensign.instructure.com/courses/27288/pages/website-testing-the-api):

0.  Click **Users** before logging in and see that you are not allowed in.
0.  Log in with a user from your database. Check the profile page and the Users page.
0.  Register a new user, then log in as that user.
0.  Find the new row in pgAdmin.

Practice with your own made-up email address. Save `cs415@email.com` for the final video.

## Think about it

*   You changed the URL in `.env.development`, but the site still calls the old address. What did you forget?
*   The website hides the Users page until you log in. Can someone still get the list of users? How?


# Break

Take 10 minutes. Leave `npm install` running if it has not finished.


# Work Time

Use the rest of class on your project while I help. Work in this order:

0.  If your API does not answer through the load balancer, fix that first. If login or registration is missing, finish [Create a Login Endpoint in the API](https://ensign.instructure.com/courses/27288/pages/create-a-login-endpoint-in-the-api)
0.  [React Website - Running Locally](https://ensign.instructure.com/courses/27288/modules/items/3250514)
0.  [Website - Testing the API](https://ensign.instructure.com/courses/27288/pages/website-testing-the-api)
0.  Start your [Ponder and Respond Final - Learning, Growth and Service](https://ensign.instructure.com/courses/27288/assignments/1629927)

When a page does not load data, open your browser's developer tools and look at the **Network** tab. It shows which request failed and why.

Push your work to GitHub as you go. If you finish early, help a classmate who is stuck.


