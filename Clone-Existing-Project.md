<html><body>
<!--StartFragment--><h2 id="exercise-clone-an-existing-repository"><a class="link" href="https://www.vogella.com/tutorials/EclipseGit/article.html#exercise-clone-an-existing-repository">5. Exercise: Clone an existing repository</a></h2>
<div class="sectionbody">
<div class="paragraph">
<p>
In this exercise you will clone a Git repository and import the existing projects from this repository into your workspace.</p>
</div>
<div class="paragraph">
<p>For this, select <span class="menuseq"><b class="menu">File</b> <i class="fa fa-angle-right caret"></i> <b class="menuitem">Import…​|Git|Projects from Git</b></span>.</p>
</div>
<div class="imageblock"><div class="content"><img src="https://www.vogella.com/tutorials/EclipseGit/img/egit_import08.png" alt="Importing projects via EGit" loading="lazy"></div></div>
<div class="paragraph">
<p>Select <em>Clone URI</em> in the next dialog.</p>
</div>
<div class="imageblock"><div class="content"><img src="https://www.vogella.com/tutorials/EclipseGit/img/egit_import09.png" alt="URI selected in EGit" loading="lazy"></div></div>
<div class="paragraph">
<p>Enter the URL to your Git repository which you want to clone.
You can use the following example URI.</p>
</div>
<div class="paragraph">
<p>git://github.com/vogella/eclipse4book.git</p>
</div>
<div class="imageblock"><div class="content"><img src="https://www.vogella.com/tutorials/EclipseGit/img/egit_import10.png" alt="URI entered in the dialog" loading="lazy"></div></div>
<div class="paragraph">
<p>The above link uses the git protocol, alternatively you can also use the http protocol: <a href="http://github.com/vogella/eclipse4book.git" class="bare">http://github.com/vogella/eclipse4book.git</a></p>
</div>
<div class="admonitionblock note">


  | Git supports several protocols, e.g. git://, ssh:// and https://. You can paste the clone URL to the first line of the dialog, the rest of the dialog is  filled based on this data.   Some proxy servers block the git:// and ssh:// prThe above link uses the git protocol, alternatively you can also use the http protocol: http://github.com/vogella/eclipse4book.gitotocols. If you face issues, please try to use the https:// or http:// protocol.
-- | --


</div></div><!--EndFragment-->
</body>
</html>[5. Exercise: Clone an existing repository](https://www.vogella.com/tutorials/EclipseGit/article.html#exercise-clone-an-existing-repository)

In this exercise you will clone a Git repository and import the existing projects from this repository into your workspace.

For this, select File  Import…​|Git|Projects from Git.
Importing projects via EGit

Select Clone URI in the next dialog.
URI selected in EGit

Enter the URL to your Git repository which you want to clone. You can use the following example URI.

git://github.com/vogella/eclipse4book.git
URI entered in the dialog

The above link uses the git protocol, alternatively you can also use the http protocol: http://github.com/vogella/eclipse4book.git
	

Git supports several protocols, e.g. git://, ssh:// and https://. You can paste the clone URL to the first line of the dialog, the rest of the dialog is filled based on this data.

Some proxy servers block the git:// and ssh:// prThe above link uses the git protocol, alternatively you can also use the http protocol: http://github.com/vogella/eclipse4book.gitotocols. If you face issues, please try to use the https:// or http:// protocol.

After pressing the Next button the system will allow you to import the existing branches. Select at least the master branch.
URI entered in the dialog

The next dialog allows you to specify where the repository should be copied to and which local branch should be created initially.
Define target directory for Git repository

After the Git repository is cloned, you can import existing projects.
Importing projects

Once this dialog is completed, you have clone the remote repository into a local Git repository. You can use Git operation on these projects.
	

The project may not compile, as you may miss pre-requisites. For this exercises, this can be ignored, the purpose of it was to learn how to clone a repository.