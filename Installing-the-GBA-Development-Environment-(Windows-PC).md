Installing the GBA Development Environment (Windows PC) v0.6 (in progress)

# Installing the GBA Development Environment (Windows PC)

This tutorial will walk you through the steps to set up the standard GBA development environment.

Approximate time to complete: 90 minutes

Tools you’ll be working with:
* Windows Subsystem for Linux
* Node.js
* Visual Studio Code
* TypeScript
* OpenZeppelin
* Azure Blockchain Development Kit for Ethereum extension on WSL
* Python
* Truffle Suite
* Ganache

Because of the extensive amount of existing software, when developing, you will likely have to add a relatively small amount of code to achieve substantial results and copies of GBA code will be available from the GBA’s GitHub site. 

# Tools Overview

All development software recommended is free and we will be using cross-platform software wherever possible. We will also generally select the options with the largest developer market share.

Installation instructions will range from the single, simple command “install <program> from <location>” for problem-free installations to detailed step-by-step instructions where installation is problematic.  

For those not used to developing with open source and/or bleeding-edge technologies, please note that, in these days of constantly changing development packages and large numbers of project dependencies, there are difficulties with previously problem-free setup procedures more often than not.  

## Windows Subsystem for Linux (WSL)

Due to its ubiquity, we will be using a standard Windows PC for the development environment.  You can easily use a Linux machine instead.  Because we will be using the Windows Subsystem for Linux [WSL], the installation instructions will normally be the same for both and we will include them for both where they differ.

Installing the development environment on WSL is Microsoft’s own recommendation for Node.JS, most likely due to the numerous reported problems with node-gyp installations on native Windows (node-gyp is necessary to compile add-on modules for Node written in languages other than JavaScript that are required by other software that we will be using).  

This also makes it easier and less problematic to transfer your software to the runtime environment after developing and testing it locally.

## Node.JS

The core of our development stack is the open-source, cross-platform Node.JS with cross-platform development environment of Visual Studio Code.  Node is a JavaScript runtime environment built on Chrome's V8 JavaScript engine that executes JavaScript code outside of a browser.   It is used by the heaviest of heavy hitters including AliExpress, Amazon, eBay, LinkedIn, Netflix, PayPal, Reddit and Tumblr.  

## Visual Studio Code (VS Code, a.k.a. “Code”)

VS Code is a source-code editor developed by Microsoft for Windows, Linus, and macOS.

## TypeScript

We recommend TypeScript, a type-checking variant of JavaScript, rather than plain vanilla JavaScript as its compiler detects far more runtime errors and tremendously speeds development.

## OpenZeppelin

OpenZeppelin provides tools to write, deploy, and operate decentralized applications, and is the easiest way to write upgradeable Ethereum/Solidity smart contracts.  

Links to their SDK and Starter Kits (including a recommended tutorial) are located under the Products top menu item.  

## Ganache

Ganache allows you to create a personal Ethereum blockchain you can use to run tests, execute commands, and inspect state while controlling how the chain operates.

## Azure Blockchain Development Kit for Ethereum extension on WSL
The Azure Blockchain Development Kit simplifies how you create, connect to, build and deploy smart contracts on Ethereum ledgers.

## Python

Python programming language

## Truffle Suite

Truffle is the most popular development framework for Ethereum.

# Installation Procedure

## Step 1 - Install or Update Windows 10

Install the most recent version of Windows 10 from www.microsoft.com.

If you already have windows installed, navigate to Windows Update: Windows Start button > Settings > Update & Security > Windows Update.

