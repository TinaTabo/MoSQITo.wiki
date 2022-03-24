! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/cover-page.png)

# Welcome to the MoSQITo Start Tutorial.  
If you have decided to contribute to this project, in this tutorial you will find the steps to follow to get started and to solve some of the most common problems you may encounter.  

Each function, class or method developed in MoSQITo consists of its corresponding files to conduct its programming (in Python programming language), a test file (program to check the correct operation of the function, method or class developed), a tutorial of use in a Jupyter Notebook and in many cases a validation also in Jupyter Notebook. All this is accompanied by a documentation file with the relevant information of the new function, method or class developed.  

To conduct the development of the above mentioned, in this tutorial you will find the instructions to prepare your computer with a suitable environment and the first steps on how to contribute to the MoSQITo project. (The installation conducted as an example in this tutorial has been conducted on Windows 10 and using Visual Studio Code software for handling Git.)  

So, let's get started!...  

## Contents 
 * [1. Anaconda Environment Installation] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#1-anaconda-environment-installation)
 * [2. Visual Studio Code Installation](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#2-visual-studio-code-installation)
 * [3. Git Installation](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#3-git-installation)
 * [4. Installation of the MoSQITo Library] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#4-installation-of-the-mosqito-library)
 * [5. GitHub: Fork EOMYS MoSQITo Repository] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#5-github-fork-eomys-mosqito-repository)
 * [6. GitHub: Cloned the Repository using Visual Studio Code] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#6-github-cloned-the-repository-using-visual-studio-code)
 * [7. Local Repository Synchronization with GitHub] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#7-local-repository-synchronization-with-github)
 * [8. GitHub: How to Do a Merge (Synchronize changes in EOMYS main repository with our local repository)] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#8-github-how-to-do-a-merge-synchronize-changes-in-eomys-main-repository-with-our-local-repository)
 * [9. GitHub: How to Make a Pull Request (Incorporate the modifications in our local repository to the main EOMYS repository)] (https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#9-github-how-to-make-a-pull-request-incorporate-the-modifications-in-our-local-repository-to-the-main-eomys-repository)

## 1. Anaconda Environment Installation
1. Go on the [Anaconda's](https://www.anaconda.com/products/individual?modal=commercial) website to download the software.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-1.png)

2. After the download completes, run the .exe file to start the installation of the environment.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-2.png)

3. Continue the installation as shown in the following gif:  
  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-3.gif)

4. We already have successfully installed the Anaconda environment! 
We can see that we have installed some very useful tools such as Python, Jupyter Notebook and the pip package manager.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-4.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-5.png)

## 2. Visual Studio Code Installation

1. Go to the official website of the [Visual Studio Code] (https://code.visualstudio.com/Download) software and download the version compatible with our operating system.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-1.png)  

2. After the download completes, run the .exe file to start the installation.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-2.png)  

3. Continue with installation using the configuration that you can see in the following gif:  
  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-3.gif)  

4. When the installation finishes, the program is executed.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-4.png)  

5. Next we go to the plugin store, look for the plugin to develop code in Python language and install it. Now we can create Python programs with all the [advantages of VSCode] (https://code.visualstudio.com/docs/editor/whyvscode#:~:text=With%20support%20for%20hundreds%20of,navigate%20your%20code%20with%20ease.)!  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-5.png)

## 3. Git Installation

To synchronize our local repository with the repository hosted on GitHub, it's necessary to install the 'GIT' package. This package allows you to use a terminal or compatible program (e.g., Tortoise, VSCode) to sync repositories.  

1. We go to the [Git](https://git-scm.com/downloads) website and download the version compatible with our operating system.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/git/installation-git-1.png)  

2. Below you can see the configuration used to continue with installation:  
  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/git/installation-git-2.gif)

## 4. Installation of the MoSQITo Library

To install the MoSQITo library and thus be able to use its functions, classes and methods in the development of our codes, you must follow these steps:  

1. Open a Terminal ("cmd" in Windows).  

2. Activate Anaconda environment (our development environment in this example) by running the command: `conda activate`.  

3. To install the MoSQITo library we will use the 'pip' package management system (installed in the Anaconda environment) by executing the command: `pip install mosqito`.  

In the following image you can see the complete installation process:  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/mosqito/installation-mosqito.png)  

## 5. GitHub: Fork EOMYS MoSQITo Repository

To contribute to the MoSQITo project, we need to create a copy of the original repository in our personal GitHub account. This copy is where we will do the modifications and tests before incorporating our contribution to the original repository.  
To create this copy, we must make a "Fork" of the repository, following these steps:  

1. Go to the original MoSQITo repository, found on the EOMYS ENGINEERING GitHub.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-fork/github-fork-1.png)  

2. Within the MoSQITo repository, we find the "Fork" button and click on it.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-fork/github-fork-2.png)  

3. We see that a copy of the MoSQITo repository has been created in our personal GitHub account.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-fork/github-fork-3.png)  


## 6. GitHub: Cloned the Repository using Visual Studio Code

We already have a copy of the MoSQITo repository in our personal GitHub account. Now we need to create a local copy (on our pc) of said repository to be able to make the modifications and tests.  

1. In the MoSQITo repository found in our personal GitHub account, we click on the "Code" button. This will open a small window where we will find multiple options to make a "clone". We must find the URL of our repository in the "HTTPS" tab and click on the copy button.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-1.png)  

2. We open VSCode and look for the "command palette".  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-2.png)  

3. Once the command palette is open, we write the word "clone" and select the first option that appears in the drop-down list.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-3.png)  

4. Next we select the option "Clone from GitHub".  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-4.png)  

5. We paste the URL of our repository (copied in step 1) and hit "Enter". Then we choose where we want to save the local copy of the repository on our PC and the download begins.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-5.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-6.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-7.png)  

6. When the download finishes, VSCode gives us the possibility to add the repository to your workspace. We accept and we can see the repository like this:  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-clone/github-clone-8.png)

## 7. Local Repository Synchronization with GitHub

At this point, we should have a copy of the MoSQITo repository in our personal GitHub and another locally, as well as a suitable development environment installed on our PC.
The next step is to set up synchronization between GitHub and VSCode to manage changes between the local repository and the one hosted on GitHub.  

1. In VSCode we create a test file (it can have a comment, a short code, ... whatever you want!) and we are going to incorporate it into our GitHub repository by making a first "commit".  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-1.png)  

2. We go to the "Source Control" tab that we find in the left vertical bar, and we see that VSCode detects that there is a new file in the local repository that we can incorporate to the GitHub repository. To add these changes, we click on "+". Next, we will give a title to the commit that will incorporate the new changes to the GitHub repository. We confirm the changes as shown in the image.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-2.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-3.png)  

3. As it is the first time that we are going to do a synchronization from VSCode, it is necessary to configure Git by setting up the data of our personal GitHub account. For this reason, a warning window appears, we click on "Open Git Log".  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-4.png)  

4. In the "OUTPUT" tab we will find the commands that we must execute in a terminal to configure Git.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-5.png)  

5. We open a new terminal as shown in the image.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-6.png)  

6. Once the new terminal is open, we execute the commands. (The GitHub account details shown in this tutorial are not real, they are just an example)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-7.png)  

7. We are done configuring Git. Now we can see that in the "Source Control" tab there is a commit ready to be synchronized. We click on "Sync Changes". Since this is the first time, we need to authorize from GitHub for Git to update our remote repository. In the window that has been opened by clicking on "Sync Changes", we click on the "Sing in with your browser" button.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-8.png)  

8. The browser opens, and we must authorize the use of Git in GitHub.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-9.png)  

9. Once the permissions are granted, if we go to our repository on GitHub, we can see that our first commit was successful. The configuration has been done correctly and for future commits it will not be necessary to repeat this whole process.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-10.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-vscode-sinc/vscode-github-sinc-11.png)  


## 8. GitHub: How to Do a Merge (Synchronize changes in EOMYS main repository with our local repository)

The MoSQITo project evolves thanks to the contributions of various programmers, so while you are developing your future contribution, the main repository can be updated and change code that may affect your next contribution. This is why it is important that your cloned repository stays up to date with the original repository. This can be achieved through a "Merge".
To do a "Merge" there are two methods. Let's see an example for each:  

- Method 1
   1. On the GitHub platform, we open our MoSQITo repository and find the "Fetch upstream" button. We click on it and a small window opens where you can see a message saying that we can update our repository with 29 new commits (in this example) that have been incorporated into the original EOMYS ENGINEERING repository. Then we click on the "Fetch and Merge" button.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-1-1.png)  

   2. The merge has been done successfully and our repository is up to date with the original.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-1-2.png)  

- Method 2
   1. As in Method 1, we check that there are 29 new commits in the original repository that we have not yet checked into our repository. In this case, we then go to the "Pull request" tab.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-1.png)  

   2. We click on the "New pull request" button.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-2.png)  

   3. We add a title that will be the new merge, we verify that the synchronization will be conducted from the EOMYS MoSQITo repository to our personal repository, and we click on "Create pull request".  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-3.png)  

   4. We see that the merge has been created correctly but has not yet been executed. Its status is "open".  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-4.png)  

   5. We scroll to the end of the web page and here we can consider two options:
      - Option 1: We can use the "Merge pull request" button. We click and the merge will be completed.
      - Option 2: We can't use the "Merge pull request" button, so we have to do the merge manually using a terminal. To do this, click on the "view command line instructions" option. A list is displayed with the commands that we must execute in order to perform the merge. You can see the process in the following images:  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-5.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-6.gif)  

   6. The Merge has been a success. We see that the repository is up to date with the original.  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-7.png)  
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/github-merge/github-merge-2-8.png)  

NOTE: In order for the MoSQITo library installed on your PC to work with the new updates, you will need to reinstall it. To do this, repeat the instructions in section 4 of this Tutorial.  

## 9. GitHub: How to Make a Pull Request (Incorporate the modifications in our local repository to the main EOMYS repository)

! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/coming-soon.png)

## Authors
- [Cristina Taboada Mayo] (https://github.com/TinaTabo)

## License
! [] (https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/attribution-share-alike-creative-commons-license.png)

## Links
- [EOMYS ENGINEERING] (https://github.com/Eomys)
