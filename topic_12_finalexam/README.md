# Last Day

<img src=img/brace.jpg width=300px />

## Final Exam

Oral, 1 on 1 exam in my office at the scheduled time.
1. Goal is to prepare you for interview situations
1. Combination of a SQL interview and System Design interview

I will grade your final project first.
1. You will tell me what port on the lambda server it is available at.
1. I will connect to that port on my own device and run through my tests.

I will ask two SQL questions based on your final project.
1. Examples:
    1. How did you check if the user's password was correct?
    1. What is the SQL you used for the search page?
    1. How are you getting the list of tweets out of the database on the main page?
1. 10-20 minutes / question => 20-40 minutes overall.

Grading:
1. Exam is out of 64 points
1. Each question will be worth 32 points:
    1. 8 points for providing reasonable SQL
    1. 8 points for explaining how to make the SQL query fast
        1. You will provide any needed indexes
            1. Correct syntax is much less important than the right idea
        1. Then describe what you expect the EXPLAIN query plan would look like
            1. why it's fast
            1. why it can't be made faster (if applicable)
        1. I might ask some minor followup questions here to help you get more points
    1. 16 points for detailed followup questions:
        1. You should be prepared to draw any of the figures from the required reading
        1. **Anything in the reading is fair game for the exam**
        1. Examples of things you should know that we did not cover in class in detail:
            1. CLUSTER command
            1. ANALYZE command
            1. partial indexes with WHERE clause
            1. using ASC/DESC in multicolumn indexes
            1. covering indexes with and without the INCLUDE clause
            1. xid wraparound problem
1. I will tell you your grade immediately after the final is over


<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

## Class Takeaways

**Good habits make good programmers.**

1. Use tools effectively

    <img src=img/vim.jpg width=300px />

    1. This class highly opinionated:
        1. vim
        1. command line / shell

    1. Other tools okay, but only if you **master** them

    1. You WILL BE JUDGED by how you use your tools

        > **Corollary:**
        > If you compliment people's tool use, they will like you :)

    1. good tool use is a sign of laziness

        <img src=img/gates.jpg width=400px />
        <br/>
        <img src=img/the-three-chief-virtues-of-a-programmer-are-laziness-impatience-and-hubris-larry-wall.jpg width=400px />

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

1. Use git in *everything*

    <img src=img/git.jpg width=300px />

    1. always run `git init` before you start a project

        always run `git add` and `git commit` before leaving your computer

    1. setup continuous integration

    1. don't upload credentials though

1. Use docker in *almost* everything.
    1. reproducibility! reproducibility! reproducibility!

        <img src=img/works-on-my-machine.jpeg width=300px />

    1. "real" programmers mess up docker

        <img src=img/headache.jpg width=300px />

        1. (2025) Deepseek: [Internal database exposed due to bad port management](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak)
        1. (2018) Tesla: [Hackers hijack Tesla’s cloud system to mine cryptocurrency](https://www.cnbc.com/2018/02/21/hackers-hijack-teslas-cloud-system-to-mine-cryptocurrency-redlock.html)

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

1. Use lindy software

    <img src=img/lindy.png width=300px />

    Examples: shell (POSIX/bash/zsh/dash), SQL

    Goal for sqlite3: Remain relavent past 2050.

    Why?

    1. Whatever you learn will still be valuable throughout your whole career.
    1. AI will have good answers for you.
    1. These tools much more powerful than 1-off custom big data tools.

        (And they're free!)

        <img src=img/bash-meme.jpg width=300px />

        <br/>

        <img src=img/sql-meme.png width=300px />

    **BIG TAKEAWAY:**

    If you are ever tempted to store something in a file,
    you should probably store it in a sqlite3 database instead.

    <img src=img/sqlite-meme.jpg width=300px />

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

1. Don't break backwards compatibility

    <img src=img/lego.jpg width=300px />

    1. intentional breaking changes are a sign of evil:

        `docker-compose` vs `docker compose`

        `master` vs `main` <https://github.com/mikeizbicki/cmc-csci143/issues/750>

    1. unintentional breaking changes are a sign of incompentence:

        1. version control your versions

            ```
            $ pip3 freeze > requirements.txt
            $ git add requirements
            $ git commit
            ```

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

Please fill out course surveys :)

Specifics about the following particularly useful:
- AI assignments / AI policy
