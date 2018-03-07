# Documentation for Atmos, PHOTOCHEM, and CLIMA
This wiki is a one-stop-shop for instructions on running and modifying the coupled 1D photochemical and climate model. Throughout this wiki, the coupled model is often called Atmos, while the photochemical model is PHOTOCHEM and the climate model is CLIMA.

# Using ATMOS
If you want to learn how to use Atmos, CLIMA, and/or PHOTOCHEM, here are the resources:

  *  **[How to Run Atmos](https://bitbucket.org/themartians/atmos/wiki/How%20to%20Run%20Atmos)**. 
  * There is also a map of the **[Atmos directory structure](https://bitbucket.org/themartians/atmos/wiki/atmos_directory_structure)**. 
  * You can check that the model is running correctly by using a pre-existing template to compare your results with some **[converged output examples](https://bitbucket.org/themartians/atmos/wiki/Converged_Output_Examples)**.
  * Here are instructions for **[perturbing an existing template to a new state](https://bitbucket.org/themartians/atmos/wiki/Perturbation%20Runs)**.




# Credit where credit is due

This wiki also provides details on the [contributors](https://bitbucket.org/themartians/atmos/wiki/Contributors) and the [contribution/development history](https://bitbucket.org/themartians/atmos/wiki/Contributors_and_Development_History).

This wiki started from the scattered wiki's created by [Ravi Kopparapu](https://bitbucket.org/ravikopparapu), but Alejandro Soto has since greatly expanded the content and scope.

---



# Wiki features

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax. The [MarkDownDemo tutorial](https://bitbucket.org/tutorials/markdowndemo) shows how various elements are rendered. [Bitbucket documentation](https://confluence.atlassian.com/display/BITBUCKET/Use+a+wiki) has more information about how using a wiki. You can clone this wiki to a local machine by typing at the command line: ``` $ git clone https://bitbucket.org/themartians/atmos.git/wiki ```

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately. Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones. You can also highlight snippets of text (we use the excellent [Pygments][] library). You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.

Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```





[Pygments]: http://pygments.org/
[lexers]: http://pygments.org/docs/lexers/