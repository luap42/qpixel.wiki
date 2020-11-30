All issues should have an assessment, how complex they are.

There are three basic categories: "easy", "average" and "hard". The following assessment rules can help you to assess the complexity of an issue, but they are not in any way obligatory. However, you can post your assessment based on them, which allows other to be able to get started with the issue more easily.

## Example Assessment

This is a real-life example assessment built using these criteria:

> Complexity: lower end of average
> 
> ------
> 
> What needs to be done (with a topical area and estimated complexity)
> 
> * **[Design 2/10]** Find how to link to the feature (for example, I'd rather have it as a new link in the category-specific header, next to "Posts" and "Tags" as "Suggested Edits", but that's just my humble opinion)
> 
> * **[Config 1/10]** Add a new route for the feature (either per-category as above or per-community)
> 
> * **[View 3/10]** Add a template listing all pending suggestions and link to them. Bonus points for nice design.
> 
> * **[Bonus 2/5]** Add nice filtering options for the view, possibly allow mods to see completed reviews.
> 
> 
> **Total Score: 3/10 (low average complexity)**

## How to get the fancy scores

The whole rating is based on determining the complexity of the tasks that need to be done to solve the issue.

**1.** Get the list of things that the person solving the issue will need to do. Don't be too specific; you don't want to solve the issue for them. Also, look for some bonus tasks, which aren't neccessary, but nice-to-have.

**2.** Write these tasks down together with a short explanation (if neccessary) and some of your considerations, that might be helpful or simplifying to the person who wants to take on the task (if applicable, not too excessive). 

Categorize each task, so that potential issue solvers can see, which kind of tasks prevail. For a software project, those may be (for example): Config, Views, Design, Database, Backend. For bonus tasks, use the Bonus category. The set of categories should help others to assess, which skills are needed for the issue (for example: more backend stuff vs frontend stuff).

**3.** Assess the complexity for each of those tasks. Give it a number between 1 and 10 (for bonus tasks: between 1 and 5).

Here's a table, which might lead your assessment:

Rating | Description
-------|-----------
1      | should be really easy if you have at least some ideas, where everything is; mostly changing a few values or fixing some "spelling" mistakes
3      | needs some creativity, but you can heavily borrow from existing code; no "complex issues"
5      | needs some conceptual design
7      | rather hard and complex, you should know ruby and the system rather well, potentially involves some future oops
10     | extremely complex TODO, requires good knowledge of ruby and the system, likely involves a lot of complex stuff, that can bite you again in a few months.

**4.** Once you have assessed all tasks, take the maximum rating from the asks and use it as the rating for the whole issue. You may deviate a little bit from that value (in both directions) if you think that this would help rating the issue more realistically. This is your total issue rating.

**What does this number mean?**

Rating | Complexity
-------|-----------
1, 2   | Easy
3, 4, 5, 6 | Average
7, 8, 9, 10 | Hard