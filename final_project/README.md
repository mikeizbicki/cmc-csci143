# Final Project

You will create your own database-backed webpage from scratch using the Instagram architecture.
The default project will be a Twitter clone webpage, but you are free to create any type of webpage.
(Just let me know in advance so that I can give you an adjusted grading criteria.)

<img src=crud.jpg width=400px />

**Learning Objectives:**
1. Create a CRUD website from scratch

   CRUD = Create Read Update Destroy (everything you might want to do to a database)
1. Integrate knowledge from all parts of the course together
1. Learn required new material "on your own"
1. Have a production-ready project you can show off to future employers
1. *If you took CS40 with me:* see how much you've grown as a programmer

**Due date:**
1. You will demo it to me live during your final exam.

## Background

[CS40](https://github.com/mikeizbicki/cmc-csci040) is CMC's intro programming course.
The [final project](https://github.com/mikeizbicki/cmc-csci040/tree/2022fall/project_05) is to create a Twitter clone.
The project uses the following technologies:
1. Python
1. Flask
1. HTML/CSS
1. Jinja2
1. SQLite3

In CS40, we covered everything the first four of those technologies in detail, but we did not cover much SQL.
Now that we have covered SQL extensively, you are in a position to write a much more capable Twitter clone webpage.

The purpose of this assignment is to integrate your SQL knowledge (and docker knowledge) from this course with this previous material.

## Required Tasks

The project is worth 64 points total.
There are 8 required tasks, each worth 8 points.

**Task 0:**
The project structure should follow the structure of the [flask-on-docker homework](https://github.com/mikeizbicki/cmc-csci143/tree/2024spring/topic_03_instagram_tech_stack#homework).

In particular:
1. There should be a development `docker-compose.yml` file with a web service and postgres service.
1. There should be a production `docker-compose.yml` file with a web service, postgres service, and nginx service.
1. You should be able to start your web page by running `docker-compose up` with either of these yml files.
1. You must have appropriate volumes defined so that bringing the containers down does not delete the database.
1. You must store all (non-sensitive) project files in a git repo.
    It should be trivial to bring your project up/down from only the files in the repo.
1. You must create your own github actions test case that:
    1. builds the containers,
    1. brings the containers up,
    1. and passes (i.e. turns green) only when there are no errors in this process.

    > **Hint:**
    > I recommend starting this project by copying your `flask-on-docker` homework directory rather than starting completely from scratch.
    > The only new requirement here is creating your own github actions test cases.
    > You can use my github actions files from any of the homeworks as an example.
    > They are located in the `.github/workflows` directory of the project.

    > **Hint:**
    > I recommend you get these test cases working first.
    > Then you can rely on the continuous integration to help ensure that the code you are writing is not breaking any of your tests.
    > Good/fast developers heavily rely on test cases to ensure their code is working.
    > 
    > <img src=tests.webp width=300px />

1. The schema file should
    1. be located in `services/postgres/schema.sql`.
    1. be loaded automatically into the database on startup
    1. contain at least 3 tables, each of which has:
        1. a primary key
        1. at least 2 columns with appropriate types and constraints
        1. appropriate indexes

        > **Hint:**
        > The easiest database to build would be based on the `pg_normalized` database, with the `tweets`, and `users` tables.
        > Then add another table `credentials` that associates users and passwords.

        > **Important:**
        > All indexes that you will need for making your routes fast must be included in the `schema.sql` file.

1. You should have a script that loads test data into the database.  After running the script:
    1. 2 tables should have at least 1,000,000 rows

    > **HINT:**
    > Do your debugging work on a smaller version of this database that doesn't have all of the data loaded.
    > You could use your `twitter_parallel` data for the debugging database,
    > and the `twitter_indexes` data for the full database.

> **GRADING NOTE:**
> There is a lot of material in this first section.
> I will not be explicitly grading any of these "finer points",
> and they are really all "recommendations" to help you structure the project and complete the "main tasks" (1+) efficiently.
> If you get all the tasks below, you will get credit on this task as well.

**Task 1-5:** The next 5 tasks each correspond to an individual route on your webpage taken from the CS40 project.

> **Note:**
> The requirements for these tasks are based off of the routes for the CS40 Twitter clone assignment.
> If you took CS40, I encourage you to try to reuse your code from that assignment.
> You will have to make some modifications to it in order for it to work with your new database schema and the much larger test datasets.
>
> The following sequence of lecture recordings from CS40 provides working code for several of these routes.
> You might find them useful to review:
> 1. Flask intro: <https://www.youtube.com/watch?v=YdE-Rmwld5I>
> 1. Using python+SQL: <https://www.youtube.com/watch?v=7SYIBTIaoU0>
> 1. (\*) Creating a login system: <https://www.youtube.com/watch?v=_LX6lEBSaLE>
> 1. SQL injection: <https://www.youtube.com/watch?v=wUtCclQnXDc>
> The full course playlist is also available at <https://www.youtube.com/playlist?list=PLSNWQVdrBwobVmLdv8zKEO1TVJHZBjPxU>

*Route `/`*
1. a link to this page should always be visible in your menu, whether the user is logged in or not logged in
1. this route displays all the messages in the system
1. the messages should be ordered chronologically with the most recent message at the top
1. each message should include the user account that created it, the time of creation, and the message contents
1. you should display only the most recent 20 messages, and there should be links at the bottom that will take you to previous messages

    > **Hint:**
    > A basic working version of this route is already given in the lecture videos above.
    > This version, however, does NOT include a fast SQL command and corresponding index.
    > The main challenge of this route will be creating the SQL command/index.

*Route `/login`*
1. a link to this page should only be visible in your menu if the user is not logged in
1. this route will present a form for the user to enter their username/password;
   the password box must not display the user's password as they are typing it in

    > **HINT:**
    > Don't use `type=text` on your `input` tag.
    > Figure out the right type for a password box.

1. you must display appropriate error messages if the user enters an incorrect username/password
1. after a user successfully logs in, you must automatically redirect them to the homepage

    > **HINT:**
    > A fully working login system is implemented in the lecture videos above.

*Route `/logout`*
1. a link to this page should only be visible if the user is logged in
1. this route will delete the cookies that the log in form creates, logging the user out

    > **HINT:**
    > We didn't cover how to delete cookies in class,
    > but you can find an explanation in [this stackoverflow post](https://stackoverflow.com/questions/14386304/flask-how-to-remove-cookies).

*Route `/create_account`*
1. a link to this page should only be visible in your menu if the user is not logged in
1. if the user attempts to create an account that already exists, they should get an appropriate error message
1. the user should be prompted to enter their password twice; if the passwords do not match, they should get an appropriate error message

*Route `/create_message`*
1. a link to this page should only be visible in your menu if the user is logged in
1. the user must be able to enter whatever message body they want,
   but you will also need to store the user id of the user that created a message and the time the message was created
1. you will only get credit for this route if the message correctly shows up on the home route after creation

**Task 6:**

*Route `/search`*
1. a link to this page should always be visible
1. the user should be given an input field to enter a search query
1. after the search query has been entered, a FTS should be performed over the messages, and the results returned in a format similar to the home (`/`) route
1. if many messages match search pattern, then the resulting messages must have next/previous buttons to traverse the pages
1. for full credit on this route:
    1. you must use a RUM index instead of a GIN index for the FTS
    1. you must order the results by most relevancy
    1. you must highlight search terms that match the query

        > **HINT:**
        > Find the following slide in [this PGConf presentation](https://www.slideshare.net/jamesphanson/full-textsearchw-rankedresultsv10).
        > 
        > <img src=rank.jpg width=300px />
        >
        > You can find a video version of this presentation [on youtube](https://www.youtube.com/watch?v=ynlCCqKM4cY).

**Task 7:**

Update the `/search` route to provide spelling suggestions for misspelled words.
1. use the `pg_trgm` extension
1. the presentation above covers techniques for doing this

**Other Notes:**
1. Good front end styling is not required, but it might make the development experience "more fun", so it might be worth spending 20 minutes to do
1. If any route results in an error (404, 503, etc.), then you will not get any credit for that route.
1. If any route has a SQL injection vulnerability, then you will get -8 points for the route.  (That is negative points overall, not a zero.)

    <img src=sqlinjection.png width=500px />

    The video lectures above and [this stackoverflow question](https://stackoverflow.com/questions/332365/how-does-the-sql-injection-from-the-bobby-tables-xkcd-comic-work) cover SQL injections in detail.

## Grading

You will demo your webpage to me live during the final exam.

In the exam:

1. You will have your web server already running at the start of the demo.
1. You will tell me what port it is running on, and I will connect to the web server using my computer.

    > **Hint:**
    > You should ensure that someone else can connect to your webpage before the demo.
    > If I can't connect, this will result in a major penalty.

1. I will traverse your webpages, verifying all of the functionality and checking that the SQL queries are fast by checking that the pages load in a reasonable amount of time.
1. In order to implement the routes as specified above, you will have to implement at least one of each of the following:
    1. a query without a JOIN
    1. a query with a JOIN
    1. a full text search query

1. At various points in my exploration of the webpage, I will ask you to explain different SQL concepts on the whiteboard related to what your code does.

    For example:
    1. When creating a new user account: I may ask you to explain how your code is able to efficiently ensure that the user does not already exist.  This will require you to tell me about UNIQUE indexes, walk through how a btree works, and how data is physically stored on the harddrive.
    1. When testing the `/search` route, I may ask you to explain to me how disabling autovacuum would affect the performance of the underlying GIN index.
    1. When creating a new message, I may ask you about why you chose a normalized vs denormalized representation for messages (or vice versa) and what the tradeoffs are.

    General advice:
    1. There will never be "one correct answer" to any question, and many things you can talk about.
        Part of the final exam is you demonstrating the ability to talk about the parts of the design you know/understand well
        (and gracefully steering the discussion to those parts).
    1. Draw lots of pictures.
        It is always a good idea to answer a question by drawing pictures.
