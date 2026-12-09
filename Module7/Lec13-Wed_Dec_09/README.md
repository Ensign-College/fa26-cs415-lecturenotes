CS415 - Wednesday, December 09 - Lecture 13 - Module 7

# Topics:
* [Opening Exercises](#opening-exercises)
* [Looking Back](#looking-back)
* [The Final Video](#the-final-video)
* [Where Are You](#where-are-you)
* [Host the Website in S3](#host-the-website-in-s3)
* [Work Time](#work-time)


------------------------------------------------------------
# Announcements

*   This is our last class meeting. **All submissions must be made by 11:59 pm on Friday, December 11.** Nothing can be accepted after that.
*   Today is your last chance to get help in class. Ask early.
*   Start your AWS Academy lab and your database EC2 instance now. They take a few minutes.

## Build with AI: From Prompt to Published

Join us today, **Wednesday, December 9 at 4:30 PM in Room 707** for a fun, hands-on workshop with GDG on Campus Ensign College!

- In just 60 minutes, you will build and publish your own website using Google Gemini, step by step. 💻
- No coding experience is needed. Students from all programs are welcome!
- Bring your laptop, bring a friend, and we'll see you there! 🎉

Free RSVP here: https://gdg.community.dev/events/details/google-gdg-on-campus-ensign-college-salt-lake-city-united-states-presents-build-with-ai-from-prompt-to-published/


# Action Items

## Due Friday, December 11 at 11:59 pm

0.  [CS415 Final Assignment](https://ensign.instructure.com/courses/27288/assignments/1629916)
0.  [Ponder and Respond Final - Learning, Growth and Service](https://ensign.instructure.com/courses/27288/assignments/1629927)
0.  [7-Week Block Evaluation](https://ensign.instructure.com/courses/27288/assignments/1629914) (does not count toward your grade)

Record your final video *only* after your website loads from S3 and logs in.


## Exit Ticket Questions

Pick **one** to answer in your Canvas reply:

0.  Why do you upload the contents of `build` to S3 and not your source code?
0.  How far did you get today: bucket created, site uploaded, site working from S3, or final recorded?
0.  Which skill from this course do you expect to use first after this block, and how?


# Opening Exercises

### Song *Hymn: #206 [Away in a Manger](https://www.churchofjesuschrist.org/media/music/songs/away-in-a-manger)*

### Prayer

### Scripture

> For the power is in them, wherein they are agents unto themselves. And inasmuch as men do good they shall in nowise lose their reward.
>
> -- [Doctrine and Covenants 58:28](https://www.churchofjesuschrist.org/study/scriptures/dc-testament/dc/58?lang=eng&id=p28#p28)


### Discussion Questions

0.  Ensign asks you to "act as an agent of your learning." What did that look like for you in this course?
0.  After Friday there are no more assignment pages. What will you keep learning on your own, and how will you start?
0.  Where have you seen someone use technical skill to do good?


# Looking Back

In seven weeks, you built:

*   A database schema, running on a Linux virtual machine in EC2
*   A Django API, packaged as a Docker image
*   A container registry, a load balancer, and a Fargate service
*   A CI/CD pipeline that deploys on every push
*   Login and registration endpoints
*   A React front end, hosted in S3

Each of these shows up in real job postings. You did not just read about them. You built them, broke them, and fixed them.

## Think about it

*   Which of these would you explain first in a job interview? Why?
*   Explain your whole app in two sentences, as you would to an employer.
*   What do you want to learn next?


# The Final Video

Read the full instructions: [CS415 Final Assignment](https://ensign.instructure.com/courses/27288/assignments/1629916)

You will record your screen while you show that every layer of your app works, and explain each step aloud.

-   Your **face and voice** must be in the recording
-   The video must provide proof that your app is running in the cloud, not locally
-   Aim for about **5 minutes**: your score will suffer if your video is more than ±1 minute from the 5 minute mark

## Get ready before you press record

0.  Have the assignment instructions on screen so you can follow them
0.  Start your AWS Academy lab and select **us-west-2**
0.  Start your database EC2 instance
0.  Open the AWS Management Console with three tabs: your ECS Fargate service, your Network Load Balancer, and your S3 bucket
0.  Open pgAdmin, ready to show the `WebUser` table

## What the video must show

The assignment lists eleven items. They follow the path of a request:

*   **The API:** the container task running in ECS Fargate, then data from an endpoint such as `/users/` through your load balancer's DNS name
*   **The website:** the static files in your S3 bucket, then the site loading from the bucket's website URL
*   **The whole app:** log in, show a page with data from the database, log out, register the new user the assignment specifies, and log in as that user
*   **The database:** the new user in the `WebUser` table in pgAdmin

**Do not** use the required email address while you practice. It may already exist when you record, and the registration will fail.

## Tips

*   Do *at least* one practice run without recording
*   Watch your video before you submit it
    -   Check that every item is there and your voice can be heard
    -   Check the run time of the video

## Think about it

*   Which items in the video prove that your database is in AWS, not on your laptop?


# Where Are You?

Before we deploy, get these working on your computer:

0.  Your AWS Academy lab is started, in **us-west-2**.
0.  Your database EC2 instance is running.
0.  Your ECS service has a running task.
0.  `npm start` shows the website, and you can log in against your API in AWS.

If any step fails, raise your hand. You will get help first during work time.

## Think about it

*   Does your local site log in against your AWS API, or against something on your laptop? How can you tell?


# Host the Website in S3

So far your website runs only on your own computer. Today it goes on the internet, in an **S3 bucket**.

`npm run build` turns the React source code into plain HTML, CSS and JavaScript in a folder named `build`. Those files need no server code to run, so S3 can hand them straight to any browser.

Steps: [Create an S3 Bucket for a Static Website](https://ensign.instructure.com/courses/27288/pages/create-an-s3-bucket-for-a-static-website) and [Deploy the Website to the AWS S3 Bucket](https://ensign.instructure.com/courses/27288/modules/items/3250517)

## Create the bucket

0.  In the S3 console, create a bucket. Its name must be unique across all of AWS, so add your name or initials.
0.  Uncheck **Block all public access**, and check the box that acknowledges it.
0.  On the **Properties** tab, turn on **Static website hosting**.
    *   Set the **Index document** to `index.html`.
    *   Set the **Error document** to `index.html` too. The Canvas page leaves this step out, so don't skip it.
0.  On the **Permissions** tab, edit the **Bucket policy**. Paste in [permission.txt](https://ensign.instructure.com/courses/27288/files/10243939?wrap=1) and replace `Bucket-Name` with your bucket's name.

### Why the error document matters

Your website has pages like `/users` and `/userprofile`, but no files by those names exist in the bucket. React Router makes those pages up in the browser after `index.html` loads.

Click your way to `/users` and it works. Refresh the page, and the browser asks S3 for a file named `users`. S3 can't find one, so it returns a **404**.

When the error document is `index.html`, S3 answers a missing file with your app instead. React then reads the address and shows the right page.

## Build and upload

0.  Check that `.env.production` points at your load balancer: `http://` at the front, no `/` at the end.
0.  Run `npm run build`.
0.  Upload the **contents** of the `build` folder to the bucket, not the folder itself. `index.html` must sit at the top of the bucket.

The repository already contains an old `build` folder that calls someone else's API. Always run `npm run build` yourself before you upload.

## Test it

0.  On the **Properties** tab, copy the **Bucket website endpoint** and open it in your browser.
0.  Log in, open the **Users** page, then press refresh. The page should reload, not show a 404.
0.  Open the same address on your phone.

## Your whole stack

You now have a full-stack web application that anyone in the world can reach:

0.  A website, served by **S3** (SaaS)
0.  An API, running in a **container** on ECS Fargate
0.  A database, running on Ubuntu in an **EC2** virtual machine

## Think about it

*   Why do you upload the contents of `build` and not your `src` folder?
*   Your site works when you click to `/users` but shows a 404 when you refresh there. What setting did you miss?
*   Your S3 site and your load balancer use `http://`, not `https://`. Your login form sends a password. What would a production site need to add?


# Work Time

Use the rest of class on your project while I help. Work in this order:

0.  If your website does not run locally yet, finish [React Website - Running Locally](https://ensign.instructure.com/courses/27288/modules/items/3250514) and [Website - Testing the API](https://ensign.instructure.com/courses/27288/pages/website-testing-the-api)
0.  [Create an S3 Bucket for a Static Website](https://ensign.instructure.com/courses/27288/pages/create-an-s3-bucket-for-a-static-website)
0.  [Deploy the Website to the AWS S3 Bucket](https://ensign.instructure.com/courses/27288/modules/items/3250517)
0.  Practice, then record and submit your [CS415 Final Assignment](https://ensign.instructure.com/courses/27288/assignments/1629916)
0.  Finish your [Ponder and Respond Final - Learning, Growth and Service](https://ensign.instructure.com/courses/27288/assignments/1629927)
0.  Complete the [7-Week Block Evaluation](https://ensign.instructure.com/courses/27288/assignments/1629914)

Push your work to GitHub as you go. If you finish early, help a classmate who is stuck.


