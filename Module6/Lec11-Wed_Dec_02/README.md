CS415 - Wednesday, December 02 - Lecture 11 - Module 6

# Topics:
* [Opening Exercises](#opening-exercises)
* [Refresh and Re-run](#refresh-and-re-run)
* [APIs Keep Changing](#apis-keep-changing)
* [The Login Endpoint](#the-login-endpoint)
* [Test, Push, Watch](#test-push-watch)
* [Work Time](#work-time)


------------------------------------------------------------
# Announcements and Action Items

*   Start your AWS Academy lab now, then refresh your three repository secrets. Monday's credentials have expired.
*   Next week is the front end and the final. The front end will call the login and registration endpoints you build today.
*   If your pipeline is not green yet, that comes first during work time. It is the graded item this week.

## Due Saturday, December 5 at 11:59 pm

0.  [GitHub Actions - CI/CD Pipeline](https://ensign.instructure.com/courses/27288/assignments/1629919)
0.  [Ponder and Respond #6 - Small Steps, Big Impact](https://ensign.instructure.com/courses/27288/assignments/1629926)
0.  [Course Evaluation (Campus)](https://ensign.instructure.com/courses/27288/assignments/1640403)

## Exit ticket questions

At the end of class, answer one of these:

0.  Why does the POST serializer include the password field when the GET serializer does not?
0.  Name one weakness in our login endpoint and how a production system would fix it.
0.  Which of today's three API changes are live on your load balancer?


# Opening Exercises

*   Opening song: [Hymns](https://www.churchofjesuschrist.org/media/music/songs)
*   Opening prayer

## Spiritual thought: capable and trusted

Ensign College's mission statement, from our syllabus: "To develop capable and trusted disciples of Jesus Christ."

*   When someone types their password into a login form we built, they are trusting us with it.
*   What makes a developer worthy of that trust?


## Submitting Today's Exit Ticket

Part of your grade in this class depends upon your attendance. You will help me record your attendance by following these steps:

0.  Find the announcement in our Canvas course titled Module6/Lec11-Wed_Dec_02
1.  Read it and pick one of the questions to respond to
2.  Post a response to the announcement


# Refresh and Re-run

Your AWS Academy credentials from Monday have expired, so your pipeline will fail until you replace them.

0.  Start your AWS Academy lab and wait for the green dot.
0.  Open **AWS Details** and copy the three values.
0.  In your `cs415_api` repository, update `CS415_AWS_KEY_ID`, `CS415_AWS_SECRET_ACCESS_KEY`, and `CS415_AWS_SESSION_TOKEN`.
0.  On the **Actions** tab, choose your workflow and click **Run workflow**.
0.  In the ECS console, open your service's **Tasks** tab and watch a new task start.

Do this at the start of every lab session before you push.


# APIs Keep Changing

Software is never finished. Teams change it every day, and a pipeline is what makes that safe.

## Change 1: one call for a whole user

Today the single-user endpoint returns only the user. The website also needs that user's addresses, info, and phones. Instead of four calls, the endpoint will return all of it in one response.

Steps: [GitHub Actions Testing](https://ensign.instructure.com/courses/27288/pages/github-actions-testing)

## Change 2: a serializer for writing

Our `WebUserSerializer` leaves out the `password` column. That is exactly right for a GET, because a response should never contain a password. But when someone registers through a POST, the same serializer throws the password away before it reaches the database.

The fix is a second serializer used only for creating users.

Steps: [More API Endpoint Additions](https://ensign.instructure.com/courses/27288/pages/more-api-endpoint-additions)

## Think about it

*   Why do we want one serializer for reading users and a different one for creating them?


# The Login Endpoint

Steps: [Create a Login Endpoint in the API](https://ensign.instructure.com/courses/27288/pages/create-a-login-endpoint-in-the-api)

The new `Login` view accepts an email and a password with a POST, checks them against the users in the database, records the login time, and returns a token.

## Security review

You are training to protect systems, so read this code the way an attacker would. Discuss with the people near you:

0.  How is the password stored in the database? How is it compared at login? What would a real system store instead?
0.  Look at the status codes for an unknown email and for a wrong password. What could an attacker learn by trying a list of email addresses?
0.  Look at the token the endpoint returns. Does it prove anything about who is logged in?

This version is a teaching scaffold. Knowing what a production version must change is part of the skill.


# Test, Push, Watch

The loop you will use for every change from now on:

0.  Run the API locally with `python manage.py runserver`.
0.  Call the endpoint locally in a browser or Postman and confirm the new behavior.
0.  Commit and push to `main`.
0.  Watch the run on the **Actions** tab.
0.  On your ECS service's **Tasks** tab, watch the new task start and the old one stop.
0.  Call the same endpoint through your load balancer's DNS name and confirm the change is live.

## Think about it

*   If the pipeline deploys automatically, why test locally first?



------------------------------------------------------------
# Announcements and Action Items

*   Start your AWS Academy lab now, then refresh your three repository secrets. Monday's credentials have expired.
*   Next week is the front end and the final. The front end will call the login and registration endpoints you build today.
*   If your pipeline is not green yet, that comes first during work time. It is the graded item this week.

## Due Saturday, December 5 at 11:59 pm

0.  [GitHub Actions - CI/CD Pipeline](https://ensign.instructure.com/courses/27288/assignments/1629919)
0.  [Ponder and Respond #6 - Small Steps, Big Impact](https://ensign.instructure.com/courses/27288/assignments/1629926)
0.  [Course Evaluation (Campus)](https://ensign.instructure.com/courses/27288/assignments/1640403)

## Exit ticket questions

At the end of class, answer one of these:

0.  Why does the POST serializer include the password field when the GET serializer does not?
0.  Name one weakness in our login endpoint and how a production system would fix it.
0.  Which of today's three API changes are live on your load balancer?


# Opening Exercises

*   Opening song: [#203 Angels We Have Heard on High](https://www.churchofjesuschrist.org/media/music/songs/angels-we-have-heard-on-high)
*   Opening prayer

## Spiritual Thought: Capable and Trusted

Ensign College's mission statement is "To develop capable and trusted disciples of Jesus Christ."

*   When someone types their password into a login form we built, they are trusting us with it.
*   What makes a developer worthy of that trust?


# Refresh and Re-run

Your AWS Academy credentials from Monday have expired, so your pipeline will fail until you replace them.

0.  Start your AWS Academy lab and wait for the green dot.
0.  Open **AWS Details** and copy the three values.
0.  In your `cs415_api` repository, update `CS415_AWS_KEY_ID`, `CS415_AWS_SECRET_ACCESS_KEY`, and `CS415_AWS_SESSION_TOKEN`.
0.  On the **Actions** tab, choose your workflow and click **Run workflow**.
0.  In the ECS console, open your service's **Tasks** tab and watch a new task start.

Do this at the start of every lab session before you push.


# APIs Keep Changing

Software is never finished. Teams change it every day, and a pipeline is what makes that safe.

## Change 1: one call for a whole user

Today the single-user endpoint returns only the user. The website also needs that user's addresses, info, and phones. Instead of four calls, the endpoint will return all of it in one response.

Steps: [GitHub Actions Testing](https://ensign.instructure.com/courses/27288/pages/github-actions-testing)

## Change 2: a serializer for writing

Our `WebUserSerializer` leaves out the `password` column. That is exactly right for a GET, because a response should never contain a password. But when someone registers through a POST, the same serializer throws the password away before it reaches the database.

The fix is a second serializer used only for creating users.

Steps: [More API Endpoint Additions](https://ensign.instructure.com/courses/27288/pages/more-api-endpoint-additions)

## Think about it

*   Why do we want one serializer for reading users and a different one for creating them?


# The Login Endpoint

Steps: [Create a Login Endpoint in the API](https://ensign.instructure.com/courses/27288/pages/create-a-login-endpoint-in-the-api)

The new `Login` view accepts an email and a password with a POST, checks them against the users in the database, records the login time, and returns a token.

## Security review

You are training to protect systems, so read this code the way an attacker would. Discuss with the people near you:

0.  How is the password stored in the database? How is it compared at login? What would a real system store instead?
0.  Look at the status codes for an unknown email and for a wrong password. What could an attacker learn by trying a list of email addresses?
0.  Look at the token the endpoint returns. Does it prove anything about who is logged in?

This version is a teaching scaffold. Knowing what a production version must change is part of the skill.


# Test, Push, Watch

Young engineers often focus on getting the best result. Wise developers focus first on building a good process, because a good process gives good results again and again. A fix that works once by luck is not sustainable. A process that anybody on your team can follow every time is.

This is the loop you will use for every change from now on:

0.  Run the API locally with `python manage.py runserver`.
0.  Call the endpoint locally in a browser or Postman and confirm the new behavior.
0.  Commit and push to `main`.
0.  Watch the run on the **Actions** tab.
0.  On your ECS service's **Tasks** tab, watch the new task start and the old one stop.
0.  Call the same endpoint through your load balancer's DNS name and confirm the change is live.

## Why the process matters

*   **Each step catches a different kind of mistake.** Local testing catches bugs in your code in seconds. The Actions run catches a failed build or deploy. The Tasks tab shows you a container that will not start. The load balancer check proves your users actually see the change.
*   **When something breaks, the loop tells you where.** If the endpoint worked locally but the new task keeps stopping, you know the problem is in the container or its configuration, not your view code.
*   **Skipping a step to save two minutes can cost you an hour.** Problems are cheap to fix early in the loop and expensive to find at the end.
*   **The same loop works whether the change is small or big.** You do not have to invent a new way to work each time.

## Think about it

*   If the pipeline deploys automatically, why test locally first?
*   Which step in this loop would you be most tempted to skip? What could it cost you?
*   Think of a result you got once but could not repeat. What was missing from your process?




# Work Time

Use the test, push, watch loop for each change. Ask for help as soon as you are stuck.

## If your pipeline is not green yet

0.  Refresh your secrets and re-run the workflow.
0.  Read the log of the failed step and fix it.
0.  Finish [GitHub Actions - CI/CD Pipeline](https://ensign.instructure.com/courses/27288/assignments/1629919).

## Then make the three API changes, in order

0.  Return addresses, info, and phones with a single user: [GitHub Actions Testing](https://ensign.instructure.com/courses/27288/pages/github-actions-testing)
0.  Add the POST serializer for creating users: [More API Endpoint Additions](https://ensign.instructure.com/courses/27288/pages/more-api-endpoint-additions)
0.  Add the login endpoint: [Create a Login Endpoint in the API](https://ensign.instructure.com/courses/27288/pages/create-a-login-endpoint-in-the-api)

Confirm each change works through your load balancer before starting the next one. Next week's front end depends on all three.


