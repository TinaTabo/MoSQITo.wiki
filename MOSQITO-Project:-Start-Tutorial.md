![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/cover-page.png)

# Welcome to The quick-start tutorial of MOSQITO  
If you have decided to contribute to this project, in this tutorial you will find the steps to follow to get started and to solve some of the most common problems you may encounter.  

Every function, class or method , which is developed in MOSQITO, consists of its code (in Python programming language), a test file (a program to check the correct operation of the developed function, method or class developed), a tutorial of use and, in many cases, a validation, both in Jupyter Notebook. All this is accompanied by a documentation file with the relevant information of the new function, method or class.  

In this tutorial you will find the instructions to prepare your computer with a suitable environment and the first steps to contribute to the MOSQITO project. (The example installation in this tutorial was performed on Windows 10 and using Visual Studio Code software for handling Git.)  

So, let's get started!...  

## Contents 
 * [1. Installation of Anaconda Environment](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#1-installation-of-anaconda-environment)
 * [2. Installation of Visual Studio Code](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#2-installation-of-visual-studio-code)
 * [3. Installation of Git](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#3-installation-of-git)
 * [4. Installation of the MoSQITo Library](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#4-installation-of-the-mosqito-library)
 * [5. GitHub: Fork EOMYS MoSQITo Repository](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#5-github-fork-eomys-mosqito-repository)
 * [6. GitHub: Cloned the Repository using Visual Studio Code](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#6-github-cloned-the-repository-using-visual-studio-code)
 * [7. Synchronization of the Local Repository with GitHub](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#7-synchronization-of-the-local-repository-with-github)
 * [8. GitHub: How to Do a Merge (Synchronize changes in EOMYS main repository with your local repository)](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#8-github-how-to-do-a-merge-synchronize-changes-in-eomys-main-repository-with-your-local-repository)
 * [9. GitHub: How to Make a Pull Request (Incorporate the modifications in your local repository to the main EOMYS repository)](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#9-github-how-to-make-a-pull-request-incorporate-the-modifications-in-our-local-repository-to-the-main-eomys-repository)

## 1. Installation of Anaconda Environment
1. Go to the [Anaconda's](https://www.anaconda.com/products/individual?modal=commercial) website to download the software.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-1.png)  
Figure 1: Anaconda's website.

2. After the download, run the .exe file to start the installation of the environment.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-2.png)  
Figure 2: Anaconda's download.

3. Follow the installation as shown in the Figure 3:  
  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-3.gif)  
Figure 3: Installation steps of Anaconda.

4. We have already successfully installed the Anaconda environment! 
You can check that we have installed some very useful tools such as Python, Jupyter Notebook and the pip package manager.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-4.png)  
Figure 4: Anaconda Navigator.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-5.png)  
Figure 5: Python and Pip intalled versions.

## 2. Installation of Visual Studio Code

1. Go to the official website of the [Visual Studio Code](https://code.visualstudio.com/Download) software and download the version which is compatible with our operating system.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-1.png)  
Figure 6: Visual Studio Code's website.

2. After the download, run the .exe file to start the installation.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-2.png)  
Figure 7: VSCode's download.

3. Continue the installation using the configuration that you can see in the Figure 8:  
  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-3.gif)  
Figure 8: Installation steps of VSCode.

4. When the installation is done, the program automatically executed.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-4.png)  
Figure 9: VSCode interface.

5. Next, go to the plugin store, look for the plugin to develop code in Python language and install it. Then, you can create Python programs with all the [advantages of VSCode](https://code.visualstudio.com/docs/editor/whyvscode#:~:text=With%20support%20for%20hundreds%20of,navigate%20your%20code%20with%20ease.)!  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-5.png)  
Figure 10: Plugin store of VSCode.

## 3. Installation of Git

To synchronize our local repository with the repository hosted on GitHub, it's necessary to install the 'GIT' package. This package allows you to use a terminal or compatible program (e.g., Tortoise, VSCode) to synchronize repositories.  

1. Go to the [Git](https://git-scm.com/downloads) website and download the compatible version with our operating system.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/git/installation-git-1.png)  
Figure 11: Git's website.

2. Below, you can see the used configuration to continue with installation:  
  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/git/installation-git-2.gif)  
Figure 12: Installation steps of Git.

## 4. Installation of the MOSQITO Library

 You must follow these steps to install the MOSQITO library and use its functions, classes and methods in the development of your code:  

1. Open a Terminal (i.e."cmd" in Windows).  

2. Activate Anaconda environment (our development environment in this example) by running the command: `conda activate`.  

3. To install the MOSQITO library use the 'pip' package management system (installed in the Anaconda environment) by executing the command: `pip install mosqito`.  

In the Figure 13 you can see the complete installation process:  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/mosqito/installation-mosqito.png)  
Figure 13: Terminal with the execution of MOSQITO installation commands.

## 5. GitHub: Fork EOMYS MOSQITO Repository

To contribute to the MOSQITO project, you need to create a copy of the original repository in your personal GitHub account. This copy is where you will do the modifications and tests before contributing to the original repository.  
To create this copy, you must make a "Fork" of the repository, following these steps:  

1. Go to the original MOSQITO repository, which can be found in the GitHub of EOMYS ENGINEERING.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-fork/github-fork-1.png)  
Figure 14: EOMYS ENGINEERING GitHub.

2. Within the MOSQITO repository, click on the "Fork" button.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-fork/github-fork-2.png)  
Figure 15: MOSQITO repository in EOMYS ENGINEERING GitHub.

3. You can check that a copy of the MOSQITO repository has been created in your personal GitHub account.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-fork/github-fork-3.png)  
Figure 16: MOSQITO repository in your personal repository.


## 6. GitHub: Cloned the Repository using Visual Studio Code

You already have a copy of the MOSQITO repository in Your personal GitHub account. Now, you need to create a local copy (in your pc) of the repository to be able to make the modifications and tests.  

1. In the MOSQITO repository, which is hosted in your personal GitHub account, click on the "Code" button. This will open a small window where you will find several options to make a "clone". You must find the URL of your repository in the "HTTPS" tab and click on the copy button.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-1.png)  
Figure 17: MOSQITO repository in your personal GitHub.

2. Open VSCode and look for the "command palette".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-2.png)  
Figure 18: VSCode interface: look for the "command palette".

3. Once the command palette is open, write the word "clone" and select the first option that appears in the drop-down list.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-3.png)  
Figure 19: VSCode interface: write the word "clone" and select the first option.

4. Next, select the option "Clone from GitHub".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-4.png)  
Figure 20: VSCode interface: select the option "Clone from GitHub".

5. Paste the URL of your repository (copied in step 1) and click "Enter". Then, choose the path to save the local copy of the repository on your PC, and the download would begin.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-5.png)  
Figure 21: VSCode interface: Paste the URL of your repository.
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-6.png)  
Figure 22: VSCode interface: choose the path to save the local copy of the repository on your PC.
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-7.png)  
Figure 23: VSCode interface: the download would begin.

6. When the download is done, VSCode gives you the possibility to add the repository to your workspace. Accept and the repository becomes like you can see at Figure 24:  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-8.png)  
Figure 24: VSCode interface: local MOSQITO repository.

## 7. Synchronization of the Local Repository with GitHub

At this point, you should have a copy of the MOSQITO repository in your personal GitHub and another locally, as well as a suitable development environment installed in your PC.
The next step is to set up synchronization between GitHub and VSCode to manage changes between the local repository and the one hosted on GitHub.  

1. In VSCode, create a test file (it may have a comment, a short code, or whatever you want!) and you are going to add it into your GitHub repository by making a first "commit".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-1.png)  
Figure 25: VSCode interface: new file.

2. Go to the "Source Control" tab, which is in the left vertical bar, and see that VSCode detects that there is a new file in the local repository. This file may be added to the GitHub repository. To add these changes, click on "+". Next, give a title to the commit that will incorporate the new changes to the GitHub repository. Confirm the changes as shown in the Figure 26 and Figure 27.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-2.png)  
Figure 26: VSCode interface: To add the changes, click on "+".
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-3.png)  
Figure 27: VSCode interface: Give a title to the commit.

3. It is necessary to configure Git by setting up the data of our personal GitHub account, as it was the first time. For this reason, a warning window appears, click on "Open Git Log".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-4.png)  
Figure 28: VSCode interface: Warning window (click on "Open Git Log")

4. In the "OUTPUT" tab, find the commands that you must execute in a terminal to configure Git.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-5.png)  
Figure 29: VSCode interface: OUTPUT tab.

5. Open a new terminal as shown in the Figure 30.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-6.png)  
Figure 30: VSCode interface: Open new terminal.

6. Once the new terminal is open, execute the commands. (The GitHub account details shown in this tutorial are not real, they are just an example)  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-7.png)  
Figure 31: VSCode interface: Git commands.

7. Git configuration is done. Now, you can see that in the "Source Control" tab there is a commit ready to be synchronized. Click on "Sync Changes". You need to authorize from GitHub for Git to update our remote repository because this is the first time. Click on the "Sing in with your browser" button, in the "Sync Changes" window.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-8.png)  
Figure 32: VSCode interface: "Sync Changes" window.

8. The browser opens, and you must authorize the use of Git in GitHub.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-9.png)  
Figure 33: GitHub website.

9. Once the permissions are granted, you can see that your first commit was successful. The configuration has been done correctly and for the next commits, it will not be necessary to repeat this whole process.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-10.png)  
Figure 34: Authorization successful.
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-11.png)  
Figure 35: First commit successful.


## 8. GitHub: How to Do a Merge (Synchronize changes in EOMYS main repository with your local repository)

The MOSQITO project evolves thanks to the contributions of several programmers, so while you are developing your future contribution, the main repository can be updated and change the code. This may affect your next contribution. Thus, your cloned repository should be updated to the original repository. This can be achieved through a "Merge".
To do a "Merge", there are two methods. Let's see an example for each one:  

- Method 1
   1. In the GitHub platform, open your MOSQITO repository and find the "Fetch upstream" button. Click on it and a small window opens with a message regarding the update of your repository with 29 new commits (in this example), which have been added into the original EOMYS ENGINEERING repository. Then, click on the "Fetch and Merge" button.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-1-1.png)  
Figure 36: Personal MOSQITO repository.

   2. The merge has been done successfully and your repository is up to date with the original.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-1-2.png)  
Figure 37: Merge successful.

- Method 2
   1. Check the 29 new commits in the original repository that have not yet been checked into your repository. In this case, go to the "Pull request" tab.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-1.png)  
Figure 38: Personal MOSQITO repository.

   2. Click on the "New pull request" button.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-2.png)  
Figure 39: "New pull request" button.

   3. Include a title for the new merge, verify that the synchronization is performed from the EOMYS MOSQITO repository to your personal repository, and click on "Create pull request".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-3.png)  
Figure 40: Create pull request.

   4. See that the merge has been created correctly but has not yet been executed. Its status is "open".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-4.png)  
Figure 41: Merge created correctly.

   5. Scroll to the end of the web page and, there, consider two options:
      - Option 1: Use the "Merge pull request" button. Click and the merge will be completed.
      - Option 2: Do not use the "Merge pull request" button, and merge manually using a terminal. To do this, click on the "view command line instructions" option. A list is displayed with the commands that you must execute to perform the merge. See the process in the following images:  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-5.png)  
Figure 42: Merge options.
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-6.gif)  
Figure 43: Execution of merge commands.

   6. The Merge has been a success. See that the repository is up to date with the original.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-7.png)  
Figure 44: Merge successful.
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-8.png)  
Figure 45: Merge complete.

NOTE: To install the MOSQITO library in your PC with the new updates, you need to re-install it. To do this, repeat the steps in Section 4.  

## 9. GitHub: How to Make a Pull Request (Incorporate the modifications in our local repository to the main EOMYS repository)

Once we have finished developing the new tool in our local repository, it is necessary to incorporate it into the main repository. To do so, it is necessary to make a "pull request" following the steps below:  
   1. Go to the "Pull request" tab.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-pullrequest/github-pullrequest-1.png)  
Figure 46: MOSQITO local repository.  

   2. Let's create a new pull request by clicking on the green button "New pull request".  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-pullrequest/github-pullrequest-2.png)  
Figure 47: Pull request tab.  

   3. We make sure that the merge will be performed to the main EOMYS repository from our local repository and click on the "Create pull request" button.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-pullrequest/github-pullrequest-3.png)  
Figure 48: Create pull request.  

   4. Create the pull request by adding a title that describes it, and then click on the green "Create pull request" button that is enabled after adding the title.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-pullrequest/github-pullrequest-4.png)  
Figure 49: Create pull request.  

   5. The pull request has been successfully created and is now open waiting for the main MOSQITO developer accept the incorporation of our code to the main EOMYS repository.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-pullrequest/github-pullrequest-4.png)  
Figure 50: Pull request created and open for acceptance.  


## Authors
- [Cristina Taboada Mayo](https://github.com/TinaTabo)

## License
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/attribution-share-alike-creative-commons-license.png)

## Links
- [EOMYS ENGINEERING](https://github.com/Eomys)
