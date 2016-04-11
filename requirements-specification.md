## "DrugGame" requirements specification

Document version number 1.62

### Material classification

Public

### Rights

This document is owned by Team Jargon.



## Contents

1. [Introduction](https://github.com/TeamJargon/IIZP2010-system-project/wiki/requirements-specification#introduction)
2. [Stakeholders and customers](https://github.com/TeamJargon/IIZP2010-system-project/wiki/requirements-specification#stakeholders-and-customers)
3. [Features](https://github.com/TeamJargon/IIZP2010-system-project/wiki/requirements-specification#features)
4. [Use Cases](https://github.com/TeamJargon/IIZP2010-system-project/wiki/requirements-specification#use-cases)
5. [UI Prototype](https://github.com/TeamJargon/IIZP2010-system-project/wiki/requirements-specification#ui-prototype)
6. [Release plan](https://github.com/TeamJargon/IIZP2010-system-project/wiki/requirements-specification#release-plan-and-prioritizing)

## Introduction

This document specifies the requirements of the game. This is a living document, meaning that it is continually edited and updated.


### Short product description / customer story

The product is a learning game where you should be able to identify the active substance from the most important drugs.

Customer story goes like this: Students of JAMK School of Health & Social Studies have to learn to identify the active substance from different drugs. However, it is difficult and boring to identify it from the long description so they wanted a learning game to make the studying process easier and more fun.

### Client

The client is JAMK School of Health & Social Studies and Niilo Kuokkanen is our contact from there.

### Supplier

The supplier is JAMK Institute of Information Technology.

### Timetable

[Timetable](https://github.com/TeamJargon/IIZP2010-system-project/wiki/project-timetable-and-resources)

## Stakeholders and customers


### Stakeholders

* Students of JAMK School of Health & Social Studies, users
* JAMK Institute of Information Technology, supplier
* JAMK School of Health & Social Studies, client
* Other groups, competitor

## Customer Profiles

[Customer Profiles page](https://github.com/TeamJargon/IIZP2010-system-project/wiki/customer-profiles)

### Stakeholder map

![](http://i.imgur.com/5mu8X4d.png)

### General Customer Journey

![customer journey](http://i.imgur.com/XR9XBbo.png)


### Customer Journey Maps


### Customer Journey deployment from different Customer Profiles perspectives

* The Customer Journey is otherwise exactly the same from different Customer Profiles perspectives except the difficulty level choice.
* Easy difficulty level is meant for Customer Profile 1
* Medium for Customer Profile 2
* Hard for Customer Profile 3


## Features

### Identify the active substance from the drug's name
  * There are several different commercial drug names that have the same active substance
  * **IMPORTANT**: identify the active substance from the drug's name :heavy_exclamation_mark:

### The amount of the active substance

  * **IMPORTANT**: identify the amount of the active substance in the drug :heavy_exclamation_mark:

### Unit conversions

  * minigame to learn to convert grams to milligrams etc.

### Number of drugs in the database

  * ~30 most important drugs

### Drug administration

  * How the drug is administered?

### Symptoms

  * Which drug to prescribe to specific symptoms?

### Difficulty

  * All difficulty levels have the same functionality
  * Easy difficulty level has only the most important drugs
  * Hard difficulty level has wider amount of drugs that are not so common

### Works on all devices and screen sizes

  * Responsive design

## Use Cases

### Use Case 1

![](http://i.imgur.com/i3XfEp2.png)


## Risks

[Risk management plan](https://github.com/TeamJargon/IIZP2010-system-project/wiki/risk-management-plan)


## Service Domain areas

There is only one version of the product which works on all platforms because the game runs on web browser. The design of the web page is responsive so it works on all screen sizes.

Different sections of the software:

  * Game logic
  * UI
  * Database

## Technologies

 * **Client front-end:** Native web browser technologies - HTML, CSS and JavaScript
 * **Game programming:** Suggested framework [Phaser](http://phaser.io/)
 * **Server back-end:** PHP
 * **Database:** MySQL


## UI prototype

[NinjaMock demo](http://student.labranet.jamk.fi/~H8346/projekti/)


## Software architecture

  * Described in the technical documentation. 
  

### Deployment diagram


![](https://raw.githubusercontent.com/TeamJargon/IIZP2010-system-project/master/images/project-milestones/drugger.png)


##  Release plan and prioritizing

Features and order of implementation

  * **Technical:** Game core - February 2016
  * **UI:** Very simple UI - February 2016
  * **Database:** Database core (a couple of drugs only) - February 2016
  * **Game logic:** Identify the active substance from the drug's name - March 2016
  * **Game logic:** Identify the amount of the active substance in the drug - March 2016
  * **Game logic:** Unit conversions - If there is time left
  * **Game logic:** Drug administration - If there is time left
  * **Database:** Increase the amount of drugs in the database - If there is time left
  * **Game logic:** Symptoms - If there is time left
  * **Game logic:** Difficulty levels (easy, medium, hard) - If there is time left
  * **UI:** Works on all devices and screen sizes - If there is time left
  * **UI:** Cool UI - If there is time left

## Sources

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely