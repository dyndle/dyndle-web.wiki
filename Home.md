# Introduction

## What is Dyndle? 

Dyndle (short from Dynamic Delivery) is the new .Net development kit for websites powered by SDL Tridion Sites, built on top of the renowned [DD4T](https://dd4t.org/) framework. Dyndle is a product that is offered free-of-charge and developed open-source. [Trivident](https://trivident.com) is the company that manages pull request and releases, but anyone can contribute. [Trivident](https://trivident.com) can also arrange support for Dyndle as part of the professional services.

From an architecture point of view, Dyndle preserves one of the big benefits of DD4T: the fact that you own and control your web application. Dyndle adds many useful features to DD4T, but still leaves you in full control of your own web application.  

The Dyndle framework consists of multiple modules that provide different functionality. During implementation process, you can choose which modules to use, based on the requirements. 

## Getting Started

The easiest way to try out Dyndle is setting up a fresh solution using a Visual Studio template or by using a Dyndle.Quickstart.Web NuGet package. Below you can find detailed steps of how to get your first Dyndle web application up and running. 

If you are interested in using Dyndle in an existing implementation, please check [Adding Dyndle to an existing implementation](). For more information on installation and setup, please refer to [the corresponding section](). 

### Visual studio template

- [Download and install Visual Studio template]()
- Create a new project
- Configure connection to Tridion

### Quickstart using NuGet package

- Create an empty .Net Framework MVC5 project
- Install [Dyndle.Quickstart.Web]() NuGet package
- Configure Global.asax to inherit from ApplicationBase
- Configure connection to Tridion

### Set up Tridion CM

Dyndle requires certain items to be present in Tridion. Individual modules and features may depend on their own set of items. To make your life easier, we have provided a Dyndle CLI to do this for you.

- [Download the latest version of the Dyndle CLI]()
- Run it and install 'Quickstart' configuration 

### Run your own test application

Now that you have set up both Visual Studio project and Tridion CM, you can run your first Dyndle application! 

- Build and run the web application
- Go to /dyndle/ 
- You should see a page containing a number of component presentations
- Go to /admin/cache
- You should see a cache viewer that shows all objects stored in the cache
- ... and you take it away from here! Happy dyndling!

## Dyndle Modules

- Core
    - Provides foundation for other Dyndle modules
    - Adds MVC capabilities: controllers, model binders, areas, etc.
    - Adds Web capabilities: HTML helpers, object and output caching, etc. 
- Management
    - Adds a cache browser
    - Adds a debugging mode
- Image Enhancement
    - Adds a controller that lets you transform images on the fly
- Navigation
    - Adds a service that allows you generate any navigation based on the sitemap
- Search
    - Adds an interface to talk to Solr
- ... more to come!

## Dyndle Fundamentals

It's good. 
