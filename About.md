#About this project

This application is our final deliverable for project 2 of UVic's Software Evolution Course. This page includes all of the remaining information that needs to be included such as: project description, threats to validity, project management, future work, and conclusion.

Background info
---------------
Leading up to Project 1, our class discussed the evolution of ultra-large scale systems (ULSS) and how they've evolved over time. We also looked at some different code bases, read a few essays by Fred Brooks (re: "Mythical Man Month"), and learnt about the 8 Laws of Evolution.

For project 1, each student was asked to build some sort of tool. They had to study a code base and answer questions about Software Evolution. Questions such as "Do software development methods, such as agile or waterfall, affect the long-term evolution of a project?" or "Does the amount of funding affect the number of features in a project?" were asked and answered.

Current info
------------
This is our project 2, a web application that hopes to successfully bring all of the above student-created tools into one place. One cohesive evolution hub! It's split into two major areas: the Research Center and Education Center.

In our Research Center, you can execute any tool server-side and have the results displayed right in your browser! In the Education Center, you can learn all about the 8 Laws, attempt to evaluate where your project is in the overall evolutionary process, or follow a couple of cool links for more information.

Project Management
------------------
In class, we were asked: "Whats something really cool about your project timeline?" We responded: "Our super-reasonable task time estimates!"
To prove that what we thought was correct, we created a pair of graphs using data our 'Detailed Project Description Page' Work Log.

![Stacked comparison graph](http://i.imgur.com/ittant2.png)

This is a great graph showing the relative amount of time estimated and spent on each task. As you can see, we predicted we would spent the most amount of time on adding remaining projects (once we figured out how to add the very first one). Unfortunately, having at least 1 project running turned out to be such a large task, that we weren't able to spent much time adding other projects. However, we do predict that will will still take the most amount of time, because even though we may have the technical learning curve out of the way, each project has enough variation that nothing can be easily copy/pasted.

![Direct Task comparison](http://i.imgur.com/o0TtPTa.png)

Here we can see a more direct comparison of estimated vs actual time spent. We gave ourselves lots of time to build the basic structure of the web page (build pages for the Education and research centers, create the home page template and color schemes, add the about page, etc...) but it didn't take nearly so long. Same thing for adding information to these places - the entire web application was built as modular as possible so that any edits - updates, additions, or removals - would be super easy. Unfortunatley, we didn't estimate ANY time for debugging and other "undefines".

Threats to Validity
-------------------

Usually, these kinds of threats only apply to research methodologies, controlled experiments, so on and so forth. But here's a list of what we think could cause problems or break our application in the future:

* Unexpected updates to submodules: There could be an unexpected update to one of the student projects, such as a new, renamed, or deleted executable script that we do not update in time. Thus, when users try to use this from our app, it won't work.

* Errors with submodule histories:We've actually already run into this problem - if a submodule project reverts to a previous commit (essentially deleting that information), our application won't successfully push to Heroku (because there's information missing).

Future work
-----------
* Upload this project to Heroku so it's hosted & anyone can visit!

* Continue adding other project 1 and 2 to both "Question List" and "Codebase list" pages

* Continue with Benchmarking project idea and determine which evolutionary stage a project is in

* Ask development team to write summaries for their projects

* Ask development teams to format ALL their tool results in a visual manner so it's easy to display as a part of this application

* Add more projects to the research center

* Keep adding content to the education center

* Better application styling/design

The Grand Conclusion
--------------------
Overall, this project was successful! Sure, we didn't meet our goal of being able to execute ALL project 1's from our web application (severe time constraints - we only had three weeks to work on this in addition to managing 5 other courses), but we did get at least one working before the deadline. We successfully built a modularized platform in which adding the remaining projects should be really easy. This is a well structured web application that truly shows the potential of this idea; this web application has great potential to be a learning hub for future Software Evolution Courses. The format and information added to the Education Center so far supports this in two ways: 1) The blog-posting style could be used for lesson plans in the future, and 2) links to useful evolution analysis tools, interesting evolution papers, and online books we read in the class have been included. Similary, the research center is cleanly separated into two perspectives, questions and codebases. From both, you can expand for more information about the idea and see the relevant projects you can run. Finally, this application invites user feedback by suggesting visitors to contact us by leaving a comment on our GitHub repository. One of the learning outcomes for this class was to use GitHub in a educational setting, and this is another way in which students can interact with the site.