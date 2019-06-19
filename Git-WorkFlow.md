# Which Git Workflow

We use [Git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) as the git workflow convention in contributing to the project. If you are not conversant with it you can check out this [Git-flow Video](https://youtu.be/aJnFGMclhU8?t=199) to gain a better understanding of the same.
## Branch naming conventions

The git-flow workflow has provisions for five main branches with the examples as to how they should be used:
 - **Master branch**  - Commits cannot be made directly to the master branch. The master branch is updated using the develop branch or a hotfix branch.
 - **Develop branch** - Commits cannot be made directly to the develop branch. It is updated using a feature branch or a bug-fix branch.
 - **Hotfix branch** - Hotfix branches originate from the master branch. They are used to make minor quick fixed to the release in production. They are merged directly to the master and also to the develop branch.

    An example of a hotfix branch would be named as follows **from the master branch**: <br> 
    ```
    $ git checkout -b hotfix/fix-login-crash
    $ git checkout -b hotfix/fix-file-upload
    ```
 - **Release branch** - Release branches originate from the develop branch. They are used to prepare for the next production release. Commits can be made directly to the release branch. 

    The Naming convention for the branch is as follows **from the develop branch**: <br>
    ```
    $ git checkout -b release/v.0.1.0-change-primary-color
    $ git checkout -b release/v.0.1.0.beta-adjust-login-button
    $ git checkout -b release/v.0.1.0.beta.1-change-animation-transition
    ```
 - **Feature branch** - Feature branches originate from develop. They are for development of individual features for some future release.

    The Naming convention for the branch is as follows **from the develop branch**: <br>
    ```
    $ git checkout -b feature/social-authentication-github
    $ git checkout -b feature/backend-server-setup
    $ git checkout -b feature/client-jwt-authentication
    ```

## Simple adjustments to Git-flow

Since the git-flow does not have a provision for `bug-fix` branches we use the following convention in creating a bugfix branch:

 - **Bug-fix** - Bug fix branches originate from the develop branch similar to feature branches. They are used to fix bugs in the develop branch.

    The Naming convention for the branch is as follows **from the develop branch**: <br>
    ```
    $ git checkout -b feature/bugfix/fixes-social-authentication-github
    $ git checkout -b feature/bugfix/fix-backend-server-setup
    $ git checkout -b feature/bugfix/fixes-client-jwt-authentication
    ```
## Commit message conventions

* Provide a brief description of the change in the first line as the title of the commit.
* Insert a single blank line after the first line.
* Provide a detailed description of the change in the following lines, breaking paragraphs where needed.
* The first line should be limited to 50 characters and should not end with a period.
* Subsequent lines should be wrapped at 72 characters.

Below is an example of a commit message:
```
Merge local and remote schemas

This commit merges both local and Github remote schema into one combine
schema. with this, we can be able to access so much data from the
underlying API with one single query. It also introduces new libraries 
such as node-fetch, apollo-link, apollo-link-http
```