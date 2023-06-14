# Overview
This will contain commenting rules, style guides, naming conventions, and best practices/tips. The goal of this guide is to make it so that we can easily use and read each other's code as easily as possible.

## Table of Contents
- [Commenting](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#commenting)
  - [Classes, Structs, Delegates, & Enumes](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#classes-structs-delegates--enums)
  - [Functions](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#functions)
  - [Fields & Properties](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#fields--properties)
- [Style Guide](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#style-guide)
- [Best Practices](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#best-practices)
  - [Other Resources](https://github.com/Orhu/Summer2023Project/wiki/Coding-Standards#other-resources)

# Commenting
Comments should be added to every class, struct, enum, function, fields, and property. Comments should always be complete sentences ending in periods.

## Classes, Structs, Delegates, & Enums
Comments for these should be formatted using the auto-generated `///` and should describe what the class(or whatever it is) is used for. ex:

![image](https://github.com/Orhu/Summer2023Project/assets/56327428/9b07ba8c-2db6-4f54-9fa5-14ee384349c9)


Comments for these should always be added unless only used for a single private serialized variable to make the inspector view more user-friendly like this PlayTime enum:

![image](https://github.com/Orhu/Summer2023Project/assets/56327428/df5a3f6d-026c-4b83-9536-f24a3f4379eb)


## Functions
Functions should always be commented using the auto-generated `///` comments. The summary should describe what the function does, but avoid explanations of parameters, or when and how the function is used. The parameter descriptions should describe how the parameter values affect what the function does, and any restrictions on the parameter values. Make sure to add spaces after the period on parameter descriptions and similar.

![image](https://github.com/Orhu/Summer2023Project/assets/56327428/8079009c-ab37-4cc7-a69c-be79bbbedb03)

## Fields & Properties
Fields and properties should be commented using a single-line comment, and should describe the data stored. If it is serialized a tooltip attribute should be used instead of a comment. When possible any value restrictions should be specified using attributes instead of being described in comments.

![image](https://github.com/Orhu/Summer2023Project/assets/56327428/e90c8867-fe0e-44c8-977c-e82d9ada68e0)

If a property has a backing field, the comment should be on the backing field only.

![image](https://github.com/Orhu/Summer2023Project/assets/56327428/b1be37f4-d6e6-4d48-8f81-431d122cafd5)

# Style Guide
## Class layout
Classes should contain things in the following order with the given number of line breaks. Every element within each of the categories should have a single line break after it.

Regions should be used frequently and should be nested if that helps. If you are debating between creating a region and not, make one. There are two ways to structure your regions: 
* To separate chunks of each of the below categories into related categories but without changing the order of categories. For example, if you have a bunch of variables relating to movement and physics on a projectile you should wrap them all in a region.
* To group functions and variables only used by those functions by grouping them together into what I'll call a functionality region. This will change the order of things; however, within a functionality region things will be organized as if they are within an inner class. An example of this could be creating a region for an interface implementation that requires you to make variables not used throughout the rest of the class, and putting those variables at the top of the region.

See the SaveManager.cs file for a good example.
| Category                |
| ----------------------- |
| public const Fields     |
| private const Fields    |
| `2 Line Breaks`         |
| serialized public Vars  |
| serialized private Vars |
| `2 Line Breaks`         |
| public static Vars      |
| private static Vars     |
| public Vars             |
| private Vars            |
| `3 Line Breaks`         |
| public Inner Classes    |
| private Inner Classes   |
| `3 Line Breaks`         |
| Constructors            |
| public Functions        |
| private Functions       |
| `3 Line Breaks`         |
| functionally #region 1  |
| `3 Line Breaks`         |
| functionally #region 2  |
| `3 Line Breaks`         |
| functionally #region 3  |
| ect...                  |

# Naming Conventions

# Best Practices

## Other resources
Here are some videos that very well explain some core concepts and give really good advice, and are the basis for how I code. Feel free to check out the other videos by this person, but they stray a bit from these coding standards.
* [Naming Things in Code](https://youtu.be/-J3wNP6u5YU)
* [Why You Shouldn't Nest Your Code](https://youtu.be/CFRhGnuXG-4)
* [The Flaws of Inheritance](https://youtu.be/hxGOiiR9ZKg)

Another good youtube channel that explains a lot of stuff especially low-level computer logic and shaders. Also, he has some really fun and cool projects. Though this content has less practical applications in your code.

https://www.youtube.com/@SebastianLague

[Exploring How Computers Work Playlist](https://www.youtube.com/playlist?list=PLFt_AvWsXl0dPhqVsKt1Ni_46ARyiCGSq)