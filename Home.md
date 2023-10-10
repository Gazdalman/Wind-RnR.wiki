Welcome to the Wind-RnR wiki!

One of the things I struggled with was just getting my dates to compare properly. In the end, I used the moment.js library to handle the comparisons.
![Screenshot (92)](https://github.com/Gazdalman/Wind-RnR/assets/137526632/395abb48-8621-4be2-bbf0-912fbdd5083c)


While I like that solution, it isn't the cleanest piece of code and I would like to find a way to improve it drastically. It also isn't really DRY and while it is primarily just checking the booking dates to see if they overlap, it doesn't seem to follow SRP either.

A bit of code that I did think was pretty clean and looked nice to me is the middleware I created to handle my pagination.
![Screenshot (93)](https://github.com/Gazdalman/Wind-RnR/assets/137526632/bc9ad347-f19f-4ba7-9b8d-b19b5373ae52)

I used these and multiple other middleware to make my main code for my routes A LOT DRYer. Abstracting the checks for whether something exists or is owned by the user really helped keep me from typing the same lines of code over and over.

While I did struggle with coming up with solutions for the dates, I did pretty well at keeping good time. I did have a lot of small mistakes that lead to big errors so going forward I'm going to be a bit more vigilant as I code.

That being said, as a solo programmer, I found that I still need someone to talk out my ideas with as it helps me work my way through finding a solution that should have been obvious or catch a typo that was breaking my code.

If I were to do this project again, I would have maybe dedicated more time to it. I finished a day early but would have liked to finish a bit earlier so that I could have gotten my code reviewed sooner and maybe gotten a third review just to make absolutely sure it was working. That would have put my mind at ease when it came to finally grading.

While I was just trying to get this project finished, I did want to implement a feature where a user can see another users profile but with less information using a GET /users/:userId. Also with that feature, change my users to have an attribute of private so that their profile couldn't be seen by other users if set to true.

This project was a lot of writing code and watching it fail to produce the desired results. The stress of it didn't make me want to give up but it did make me step away from my computer and get angry. What got me through was the fact that there were other people in my cohort going through the same stress. So I knew i wasn't alone in my struggle.

I have plenty of projects I want to work on in my own time so this project helped me truly realize that no matter how difficult this is and how long the project may be, I still enjoy it at the end of the day. I'm looking forward to learning more languages and completing other projects.

Another thing this project has taught me is that backend development can be pretty challenging and is a bit more complex than just writing a bunch of code. It requires consideration of not just how I think it should work, but how the team thinks it should work.

Trying to format errors was the part I liked the least of this project. Getting those errors to look like the documentation wanted was infuriating and I had to do a lot of research on that subject alone. I don't like that aspect. The rest of the backend work was something I enjoyed.

If given a similar project, I may be able to do it without an instructor. While the code reviews did give me insight to some of my code's issues, I didn't really rely on then much more than issues with render.

If I were to give someone advice,it would be that middleware is going to be your best friend. Creating and utilizing multiple different middlware is going to go a long way in keeping your code looking decent. Also throw comments where you can to keep you on track. 