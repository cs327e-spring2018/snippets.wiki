# Navigating to desired directory
1. After installing the git client, open **Git Bash/Git** using the search tool of your OS. This would open the git command line.
2. The command to change directories in git is `cd`. For example, to navigate to a folder called **School Work** in the **Desktop** folder the following command would be used:
```
cd C:/Users/'Prithvi Chowhan'/Desktop/'School Work'/'CS 327E'
```
**Please note that any folder name that has space must be enclosed in `''`.**

![Navigation 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Navigation/Navigation1.PNG)

# Cloning GitHub Repo
1. Once you have navigated to your desired directory, open the main page of the repository you want to clone on GitHub.
2. On the right hand side, click on **Clone or download**. Copy the cloning link from the dialog box.
![Cloning 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Cloning/Cloning1.PNG)
3. In Git, type the following command and press **Enter**:
```
git clone [CLONE LINK]
```
**Replace [CLONE LINK] with the link you copied in the previous step.**

![Cloning 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Cloning/Cloning2.PNG)

# Adding and committing and pushing to GitHub
1. Once you have saved the file in your repository folder on your computer, you first need to use the `git add` command to stage the file for committing. Please make sure you have saved the file to you local repository. You can add the file using the following command:
```
git add [FILENAME]
```
**Replace [FILENAME] with the file you want to add.**

![ACP 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Adding%20Commiting%20Pushing/ACP1.PNG)
2. Next step is to commit the changes. You can use the following command to commit:
```
git commit -m "[COMMIT DESCRIPTION]"
```
**Replace [COMMIT DESCRIPTION] with a message that describes your commit.**

![ACP 2](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Adding%20Commiting%20Pushing/ACP2.PNG)

3. Now to push your commits to the repository, you can used the following command:
```
git push
```
You will see the an output similar as below:

![ACP 3](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Adding%20Commiting%20Pushing/ACP3.PNG)

4. To locate the commit ID, navigate to main page of the repository on GitHub and click on **n commits**.

![ACP 4](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Adding%20Commiting%20Pushing/ACP4.png)

5. Search for the commit you want the commit ID for and copy it by clicking on the following button:

![ACP 5](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Git%20Guide/Adding%20Commiting%20Pushing/ACP5.png)

# Pulling from GitHub
The `git pull` command is used to update the changed that may have taken place in your remote repository in GitHub, to you local repository. To pull your repository, navigate to you repository on your computer and simply type `git pull`.