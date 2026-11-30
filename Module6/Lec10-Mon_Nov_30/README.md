CS415 - Monday, November 30 - Lecture 10 - Module 6

# Topics:
* [Opening Exercises](#opening-exercises)
* [Where Is Your ECS Service](#where-is-your-ecs-service)
* [What Is CI/CD](#what-is-cicd)
* [Repository Secrets](#repository-secrets)
* [Reading build-image.yml](#reading-build-imageyml)
* [Break](#break)
* [Work Time](#work-time)


------------------------------------------------------------
# Announcements and Action Items

*   Week 5 work was due Saturday. If your API is not running in ECS yet, that is your first job today, because today's pipeline deploys to that service.
*   The final is next week. It builds on every step so far, so catch up now on anything you skipped.
*   Start your AWS Academy lab at the beginning of class. It takes a few minutes to turn green.


## Due Saturday, December 5 at 11:59 pm

0.  [GitHub Actions - CI/CD Pipeline](https://ensign.instructure.com/courses/27288/assignments/1629919)
0.  [Ponder and Respond #6 - Small Steps, Big Impact](https://ensign.instructure.com/courses/27288/assignments/1629926)
0.  [Course Evaluation (Campus)](https://ensign.instructure.com/courses/27288/assignments/1640403)


## Submitting Today's Exit Ticket

Part of your grade in this class depends upon your attendance. You will help me record your attendance by following these steps:

0.  Find the announcement in our Canvas course titled Module6/Lec10-Mon_Nov_30
1.  Read it and pick one of the questions to respond to
2.  Post a response to the announcement

At the end of class, answer one of these:

0.  In one sentence, what does a CI/CD pipeline do for your API?
0.  How far did you get today: secrets added, workflow file pushed, run started, or green run?
0.  Which part of `build-image.yml` are you still unsure about?


# Opening Exercises

*   Opening song: [Put Your Shoulder to the Wheel](https://www.churchofjesuschrist.org/media/music/songs/put-your-shoulder-to-the-wheel)
*   Opening prayer


## Spiritual thought: small, steady steps

This week's Ponder pairs Elder Michael A. Dunn's talk "One Percent Better" with Proverbs 21:5. Both are linked from [Ponder and Respond #6](https://ensign.instructure.com/courses/27288/assignments/1629926).

*   Read [Proverbs 21:5](https://www.churchofjesuschrist.org/study/scriptures/ot/prov/21?lang=eng&id=p5#p5) together.
*   A pipeline runs the same careful steps every time, whether or not we feel like it. What does that teach us about diligence versus haste?


# Where Is Your ECS Service?

Before we automate deployment, make sure there is something to deploy to.

0.  Start your AWS Academy lab and wait for the green dot.
0.  Open ECS in the AWS Management Console and find your Fargate service.
0.  Decide which of these describes you:
    *   My service is running and the load balancer returns data from `/users/`.
    *   My service exists, but its tasks keep stopping.
    *   I do not have a service yet.

If you picked the second or third option, work through the Week 5 pages first. Today's workflow ends by updating your ECS service, so it cannot succeed without one.


# What Is CI/CD?

Read: [CI/CD GitHub Actions](https://ensign.instructure.com/courses/27288/pages/ci-slash-cd-github-actions)

## Last week's manual deployment

0.  Build the Docker image.
0.  Tag it.
0.  Log in to ECR.
0.  Push the image.
0.  Tell ECS to start a new task.

Every step is a chance for a person to skip something, use an old tag, or forget a flag.

## The pipeline version

*   **Continuous integration:** every push to `main` is built the same way, automatically.
*   **Continuous delivery or deployment:** a successful build is shipped without anyone typing commands.
*   **No downtime:** Fargate starts the new task, sends new traffic to it, lets the old task finish its connections, then stops the old one.

## Discuss

*   Name two mistakes a person could make in last week's manual deployment that a pipeline cannot make.


# Repository Secrets

Login information never goes in your repository, not even a private one. GitHub stores it as repository secrets, which the workflow can read but people cannot.

Follow the "Setting Secrets" steps on [CI/CD GitHub Actions](https://ensign.instructure.com/courses/27288/pages/ci-slash-cd-github-actions) to create these three secrets in your `cs415_api` repository:

*   `CS415_AWS_KEY_ID`
*   `CS415_AWS_SECRET_ACCESS_KEY`
*   `CS415_AWS_SESSION_TOKEN`

## Your credentials expire

The values come from **AWS Details** in your AWS Academy lab, and they only last for the current lab session. When the session ends, your secrets go stale.

When that happens:

0.  Start the lab again.
0.  Copy fresh values from **AWS Details**.
0.  Paste them into all three secrets.
0.  Re-run the workflow.

## Think about it

*   Your workflow passed yesterday. Today it fails and you have not changed any code. What is the most likely cause?


# Reading build-image.yml

GitHub runs any workflow file it finds in `.github/workflows/`. Create the file by following [CI/CD GitHub Actions](https://ensign.instructure.com/courses/27288/pages/ci-slash-cd-github-actions).

## What each part does

*   **`on:`** runs the workflow on every push to `main`, and `workflow_dispatch` adds a **Run workflow** button so you can re-run it by hand.
*   **Check out code** copies your repository onto GitHub's build machine.
*   **Configure AWS credentials** reads your three repository secrets.
*   **Login to Amazon ECR** signs in to your container registry.
*   **`env:`** names your ECR repository, ECS cluster, Fargate service, and region.
*   **`run:`** builds the image, pushes it, and tells ECS to start a fresh deployment.

## Find your values

*   Compare every name in the `env:` block with what you created in Week 5. Change any that differ.
*   The region should be `us-west-2`, the same region you used in Week 5.

## Think about it

*   Which line makes Fargate replace your running container?


# Break

Step away from your screen for 10 minutes to refocus.


# Work Time

Ask for help as soon as you are stuck. Use the Actions tab to see exactly which step failed and why.

## If your ECS service is running

0.  Add the three repository secrets. ([CI/CD GitHub Actions](https://ensign.instructure.com/courses/27288/pages/ci-slash-cd-github-actions))
0.  Create `.github/workflows/build-image.yml` and check the names in its `env:` block.
0.  Make the one-line change described in [GitHub Actions - CI/CD Pipeline](https://ensign.instructure.com/courses/27288/assignments/1629919), commit it with the required message, and push.
0.  Open the **Actions** tab and watch the run.
0.  When it shows a green check, take the screenshot for the assignment.

## If your ECS service is not running yet

0.  Finish the Week 5 pages: ECR repository, image push, Network Load Balancer, and Fargate service.
0.  Confirm your load balancer returns data from `/users/`.
0.  Then start the list above.

## When a run fails

*   Click the failed run, then the **Build Image** job, then the red step.
*   Read the last lines of its log before changing anything.
*   Fix the problem and push again, or use **Run workflow** after refreshing your secrets.

## Submitting Today's Exit Ticket

Before you leave today, don't forget to answer one of these questions in today's Canvas announcement.

0.  In one sentence, what does a CI/CD pipeline do for your API?
0.  How far did you get today: secrets added, workflow file pushed, run started, or green run?
0.  Which part of `build-image.yml` are you still unsure about?


