![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/cover-page.png)

# Welcome to the MoSQITo Getting Started Tutorial.  
If you have decided to contribute to this project, in this tutorial you will find the steps to follow to get started and to solve some of the most common problems you may encounter.  

Each function, class or method developed in MoSQITo consists of its corresponding files to carry out its programming (in Python programming language), a test file (program to check the correct operation of the function, method or class developed), a tutorial of use in a Jupyter Notebook and in many cases a validation also in Jupyter Notebook. All this is accompanied by a documentation file with the relevant information of the new function, method or class developed.  

To carry out the development of the above mentioned, in this tutorial you will find the instructions to prepare your computer with a suitable environment and the first steps on how to make a contribution to the MoSQITo project. (The installation carried out as an example in this tutorial has been carried out on Windows 10)  

So, let's get started...  

## Contents 
 * [1. ANACONDA ENVIRONMENT INSTALLATION](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#1-anaconda-environment-installation)
 * [2. VIRTUAL STUDIO CODE INSTALLATION](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#2-virtual-studio-code-installation)
 * [3. GIT INSTALLATION](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#3-git-installation)
 * [4. INSTALLATION OF THE MOSQITO LIBRARY](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#4-installation-of-the-mosqito-library)
 * [5. GITHUB: FORK EOMYS MOSQITO REPOSITORY](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#5-github-fork-eomys-mosqito-repository)
 * [6. GITHUB: CLONED THE REPOSITORY USING VISUAL STUDIO CODE](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#6-github-cloned-the-repository-using-visual-studio-code)
 * [7. LOCAL REPOSITORY SYNCHRONIZATION WITH GITHUB](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#7-local-repository-synchronization-with-github)
 * [8. GITHUB: HOW TO DO A MERGE (Synchronize changes in EOMYS main repository with our local repository)](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#8-github-how-to-do-a-merge-synchronize-changes-in-eomys-main-repository-with-our-local-repository)
 * [9. GITHUB: HOW TO MAKE A PULL REQUEST (Incorporate the modifications in our local repository to the main EOMYS repository)](https://github.com/TinaTabo/MoSQITo/wiki/MoSQITo-Project:-Start-Tutorial#9-github-how-to-make-a-pull-request-incorporate-the-modifications-in-our-local-repository-to-the-main-eomys-repository)

## 1. ANACONDA ENVIRONMENT INSTALLATION
1. Go on the [Anaconda's](https://www.anaconda.com/products/individual?modal=commercial) website to download the software.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-1.png)

2. When the download is complete, run the .exe file to start the installation of the environment.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-2.png)

3. Perform the installation as shown in the following gif:  
  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-3.gif)

4. We have already installed the Anaconda environment! 
We can see that we have installed some very useful tools such as Python, Jupyter Notebook and the pip package manager.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-4.png)  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/anaconda/installation-anaconda-5.png)

## 2. VIRTUAL STUDIO CODE INSTALLATION

1. Go to the official website of the [Visual Studio Code](https://code.visualstudio.com/Download) software and download the version compatible with our operating system.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-1.png)  

2. Once the download is finished, we run the .exe file to start the installation.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-2.png)  

3. Perform the installation using the configuration that you can see in the following gif:  
  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-3.gif)  

4. When the installation finishes, the program runs.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-4.png)  

5. Next we go to the plugin store, look for the plugin to develop code in Python language and install it. Now we can create Python programs with all the [advantages of VSCode](https://code.visualstudio.com/docs/editor/whyvscode#:~:text=With%20support%20for%20hundreds%20of,navigate%20your%20code%20with%20ease.)!  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/vscode/installation-vscode-5.png)

## 3. GIT INSTALLATION

In order to synchronize our local repository with the repository hosted on Github, it's necessary to install the 'GIT' package. This package allows you to use a terminal or compatible program (e.g. Tortoise, VSCode) to sync repositories.  

1. We go to the [Git](https://git-scm.com/downloads) website and download the version compatible with our operating system.  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/git/installation-git-1.png)  

2. Below you can see the configuration used to perform the installation:  
  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/git/installation-git-2.gif)

## 4. INSTALLATION OF THE MOSQITO LIBRARY

To install the MoSQITo library and thus be able to use its functions, classes and methods in the development of our codes, you must follow these steps:  

1. Open a Terminal ("cmd" in Windows).  

2. We activate the Anaconda environment (our development environment in this example) by running the command: `conda activate`.  

3. To install the MoSQITo library we will use the 'pip' package management system (installed in the Anaconda environment) by executing the command: `pip install mosqito`.  

In the following image you can see the complete installation process:  
![](https://github.com/TinaTabo/MoSQITo/blob/master/wiki/img/start-tutorial/mosqito/installation-mosqito.png)  

## 5. GITHUB: FORK EOMYS MOSQITO REPOSITORY

## 6. GITHUB: CLONED THE REPOSITORY USING VISUAL STUDIO CODE

## 7. LOCAL REPOSITORY SYNCHRONIZATION WITH GITHUB

## 8. GITHUB: HOW TO DO A MERGE (Synchronize changes in EOMYS main repository with our local repository)

## 9. GITHUB: HOW TO MAKE A PULL REQUEST (Incorporate the modifications in our local repository to the main EOMYS repository)