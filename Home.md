Welcome to the github-issues-5930-f21-rfilinge wiki!

a. Time spent on each part of this assignment
Part 1: 5 hours 
Part 2: 2 hours
Part 3: 2 hours 
Part 4: 5 hours
b. Did you run into any challenges, and if so, how did you solve them?
At one point I was unable to run as JUnit tests because my Java jdk file was outdated. By looking into the settings when creating a JUnit test, I was able to see that this was the reason was unable to run it.
It took me about two hours to realize that the reason my output text file was not appearing in my project directory was because I had not pushed it to GitHub as I created 20 different text files with no success.
It took me another 2 hours to realize that the 4th issue was printing out on separate lines due to a /r/n sequence in the description of the issue. I removed this and replaced it with (next line) as the instructions say that each issue should only take up one line.
Took me forever to figure out why I was getting a filenotfound error for the output text file when running at the command line so I switched to BufferedWriter
d. What did you learn by doing this assignment?
I learned how to perform TDD, how GitHub issues work, how to edit GitHub issues from Postman, use PATs in order to call information from GitHub, how to modify that information once called, and how to run it from the command line passing a PAT as an argument
