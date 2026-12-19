---
layout: project
type: project
image: img/micromouse/micromouse-square.jpg
title: "Password Generator"
date: 2026
published: True
labels:
  - Projects
  - Software 
  - Python
summary: "Password generator in python"
---

The random password generator is a simple application that helps users create a strong passwords. Different websites and applications require different password requirements. One app may allow you to have your birthday as your password but not on application where your sensitive information may be involved like a banking app. This password generator is also helpful for reducing security risks involving reused and weak passwords. Since we tend to just reuse or create passwords we can easily remember, and creating passwords 
especially with password requirements like minimum password length, special characters, lowercase, uppercase, numbers, etc. may seem like a chore, this password generator will generate the password for you. 

This program is a guided tutorial for beginers in python. After learning the fundamentals in python, a password generator seems like the perfect beginner project to start with. Through building this project, I was able to put use all the fundamentals I have learned and create something useful from it. This was far from perfect as it lacks input validation and can be easily crashed by users. 

To execute the app, clone the program to your local device and run the following
```
python3 ./main.py
```

Upon executing, it will ask you immediately what length you want the password to be. It will ask you if a special character and a number needs to included in your password. Once you have answer all the prompts it will display a random password with all your requirements. 

Example: 
<img class="img-fluid" src="../img/password_.png">

<hr>
Source: <a href="https://github.com/LuoLou7/password_generator"><i class="large github icon "></i>LuoLou7/password_generator</a>