# Creating Perforce Depots
---------------------------
There are several ways you can set up Perforce Depots, choose what makes the most sense for your game and/or needs.

[Single Depot (Type Local)](#single-depot-type-local)
This is the most simple of the three, you can see it as a folder with file/version control and recovery,
If you are working on your own and need a version control solution this works well.

Perforce comes by default with a single depot (type local) called Depot, if you wanna learn more about perforce depot type local take a look at the Perforce website.

[Single Depot (Type Stream/Branch)](#single-depot-type-streambranch)
This is the same as [Single Depot (Type Local)](#single-depot-type-local) but instead, we use the type stream which means we can branch into different versions of the project, this is similar to how GitHub works with branches if you used that before.

![screenshot](https://i0.wp.com/kahncode.com/wp-content/uploads/2019/11/p4_streams.png?w=727&ssl=1)
> Source: kahncode.com

This type of depot is recommended if you work in a team and works for a single release/shipped game or an active development continues game where you continue to add new features and content.

The idea behind this setup is that you have a single main depot where all changes go including new features/content, and bug fixes from your live game.
![screenshot](https://i.imgur.com/ci3fLw7.jpg)

You can have single or several Development branches where your team works, each team can have a depot they work on, like a coding team, and an artist team and you merge code from the dev branches into the main branch.

![screenshot](https://i.imgur.com/Xhd7hgl.jpg)

When you have a stable and/or want to make a release version ready you create a new depot based on the main with stream type release, you can base releases on release type depot this can be useful for staging. 

![screenshot](https://i.imgur.com/mWsY8ue.jpeg)

>The only issue with this setup is that there is no easy or structured way to update the Unreal Engine source code, this could potentially break your game and push back development until the issues/conflicts are fixed, in case your team wants to keep up to date with Epic's changes and Unreal Engine's releases, the [Multi Depot (Type Stream/Branch)](#multi-depot-type-streambranch) is a better solution for that approach.

[Multi Depot (Type Stream/Branch)](#multi-depot-type-streambranch)


> We use a combination of both Multi Depot and Single Depot (Type Local), the Single Depot is used to distribute UnrealGameSync Installer & Update mechanics, explained more in detail under [What We Use](#what-we-use).

## Single Depot (Type Local)

## Single Depot (Type Stream/Branch)

## Multi Depot (Type Stream/Branch)

## What We Use.
