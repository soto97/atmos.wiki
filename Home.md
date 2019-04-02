# Documentation for Atmos, PHOTOCHEM, and CLIMA
This wiki is a one-stop-shop for instructions on running and modifying the coupled 1D photochemical and climate model. Throughout this wiki, the coupled model is often called Atmos, while the photochemical model is PHOTOCHEM and the climate model is CLIMA.

# Using ATMOS
If you want to learn how to use Atmos, CLIMA, and/or PHOTOCHEM, here are the resources:

  *  **[How to Run Atmos](How%20to%20Run%20Atmos)**. 
  * There is also a map of the **[Atmos directory structure](atmos_directory_structure)**. 
  * You can check that the model is running correctly by using a pre-existing template to compare your results with some **[converged output examples](Converged_Output_Examples)**.
  * Here are instructions for **[perturbing an existing template to a new state](Perturbation%20Runs)**.




# Credit where credit is due

This wiki also provides details on the [contributors](Contributors) and the [contribution/development history](Contributors_and_Development_History).

This wiki started from the scattered wiki's created by [Ravi Kopparapu](https://bitbucket.org/ravikopparapu), but Alejandro Soto has expanded the content and scope.

---



# Wiki features



The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately. You can clone this wiki to a local machine by typing at the command line: ``` $ git clone https://github.com/soto97/atmos.wiki.git ``` 

Wiki pages are text files, with the .md extension. You can edit them locally, as well as creating new ones. This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax, in particular, the [Github Flavor Markdown](https://guides.github.com/features/mastering-markdown/). Here's a nice [cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) to help you learn Markdown.

You can also highlight snippets of text. GitHub wikis use [Linguist](https://help.github.com/en/articles/creating-and-highlighting-code-blocks#syntax-highlighting) to match syntax highlighting to the relevant language used in the snippet. You can check out the source of this page to see how that's done. Here's an example of some Python code:

```python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```
And here's some FORTRAN code:
```fortran
REAL, DIMENSION(:), INTENT(INOUT) :: pressure
INTEGER :: loop

! A comment about the do loop.
DO i=1,loop
    pressure(i) = 1000 !-- millibars
ENDDO
```