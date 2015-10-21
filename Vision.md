## Introduction

Committr is a blog-like application that only lets the user write posts based on git commits. 

From my own experiences commit messages are often written in an exhausted daze after a feature has been implemented or a bug hunted down and dealt with and never really consist of anything more than meaningless sentences like "fixed stuff", "FINALLY" or "i need a coffee". 

This is where Committr comes in! Committr gives the user a chance to:
* Give a more "fully dressed" account on what the commit actually changed in the code
* Write a memo on what to continue with during the next coding session
* Reflect on how the user felt writing the code
* Report cups of coffee consumed
* Share stupid GIFs

## Target audience

Developers with writer ambitions. 

## Basic requirements

The user should be able to:
* Be able to log in using his/hers GitHub account
* List all repositories
* List all commits for a specific repositorie
* Select a commit and create a new post based around it

## Technologies

Committr will be implemented in vanilla PHP with MongoDB as a back-end.