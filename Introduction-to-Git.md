# Introduction to Github

## ![Github-logo](https://cdn4.iconfinder.com/data/icons/iconsimple-logotypes/512/github-512.png)

**Github** is a free and open-source version control system, that helps you keep track of changes to files in a 
  filesystem or repository over time. It helps you track all the changes made to a file or a directory in general, thus enabling development in teams or organizations. Git comes with the git-shell which has a set of commands that can help you perform different operations on your repositories. Github is a service that hosts your repositories online and lets you collaborate with others through it. You can use Github through the browser or the git-shell on your pc.

## How to Install Git and Github

- ### Installing **Git** on **Windows**
  **Download** *Git* from [Git for Windows](http://msysgit.github.io/) and **install it**

- ### Installing **Git** on **Linux**

Determine which **Linux** distribution your system is based on. See [List of Linux distributions – Wikipedia](http://en.wikipedia.org/wiki/List_of_Linux_distributions) for a list of different Linux Distributions. Most **Linux** systems – including **Ubuntu** – are **Debian**-based.


### **Debian**-based Linux Systems

[Open a terminal window](https://help.ubuntu.com/community/UsingTheTerminal). Copy & paste the following into the terminal window and hit **`Return`**. You may be prompted to enter your password.

```shell
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install git
```

You can use *Git* now.

- ### Installing **Git** on a **Mac**

[Open a terminal window](http://www.youtube.com/watch?v=zw7Nd67_aFw).

### Step 1 – Install [**Homebrew**](http://brew.sh/)

> [Homebrew](http://en.wikipedia.org/wiki/Homebrew_%28package_management_software%29) simplifies the installation of software on the Mac OS X operating system.

**Copy & paste the following** into the terminal window and **hit `Return`**.

```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew doctor
```

You will be offered to install the *Command Line Developer Tools* from *Apple*. **Confirm by clicking *Install***. After the installation finished, continue installing *Homebrew* by **hitting `Return`** again.

### Step 2 – Install *Git*

Copy & paste the following into the terminal window and hit `Return`.

```shell
brew install git
```

**You can use *Git* now.**

# Commands you'll need in this project
>First, create a Github ID, then move on.

- Clone the IECSE-App-Winter-Project-20 repository  
```git clone https://github.com/skully-coder/IECSE-App-Winter-Project-20.git```

- Create a branch  
```git checkout -b <branch-name>```

- Change into another branch  
```git checkout <branch-name>```

- Adding Files to be committed  
```git add <filename1> <folder_name>\<filename2>``` - Adds filename1 in current directory and filename2 in the 
  folder.  
```git add .``` - Adds all files in the current directory

- Adding a commit message  
```git commit -m "<message>"```

- To check the status of files  
```git status```

- Pushing the committed changes to the GitHub repository  
```git push origin <branch-name>```  
**Note: Never push to the master branch, create your own branch and change into that and then push.**

- Pulling changes from the GitHub repository  
```git pull origin <branch-name>```

A detailed article on Git and Github: https://medium.com/@abhishekj/an-intro-to-git-and-github-1a0e2c7e3a2f