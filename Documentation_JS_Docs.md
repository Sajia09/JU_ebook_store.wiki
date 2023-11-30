# Documenting JavaScript Code with JSDocs
JSDoc is a documentation generator for JavaScript. It allows you to add documentation comments to your code, which can then be used to generate API documentation. It extracts comments written in the JSDoc format from the source code and generates HTML or other output formats. JSDoc is similar to Javadoc and phpDocumentor.  

## Why you need JSDocs
As we all know, writing code documentation can be very tedious. Therefore, we need something to cut time. The main idea behind JSDocs is to generate documentation for functions, classes, and methods.  
The benefit of using JSDocs for your code is how easy it is to export to HTML. Moreover, it integrates well with IDE’s and code editors such as VS Code which has an extension for it.  

## Goal
By the end of this tutorial, the reader should have learned how to initialize JSDocs in a JavaScript program and use it in a real-life programming scenario. We will write code snippets that are documented using JSDocs to demonstrate this concept.  

## Insight
If you take a look at the function below, it is easy to tell what the function does as it speaks for itself.  
From the function name to its parameters, we can tell that this function calculates the area of a rectangle by taking the length and width as parameters.    
![Insight_1](https://github.com/Sajia09/JU_ebook_store/assets/50767962/b7683d1d-695a-4630-b818-dc88463a5754)  
If we change the function and parameter names, this function could mean something else. We can use the JSDocs documentation API to help us describe the function better than it speaks for itself.    
You add a line of comment starting with an asterisk * before the function name to document it:    
![Insight_2](https://github.com/Sajia09/JU_ebook_store/assets/50767962/28251cb4-3fb7-43ce-b3f4-163611042099)  

## JSDocs Annotations
Writing the function name alone is not enough. With JSDocs annotation, we can make things more interesting by documenting parameters as well.  
For each parameter, we take note of its type and the description of what it does in the code. The syntax for a function parameter is shown below.    
![Annoutation](https://github.com/Sajia09/JU_ebook_store/assets/50767962/1bafcd9e-f626-4dbb-a349-2a1ff2e71cff)  
* Type: parameter type may be a string, integer, array, floating-point, etc.
* Name: every parameter must have a name for referencing purposes in the code and when the function is called.
* Description: an explanation of what the parameter is about.

## Getting Started/ Installation
To get started with JSDoc, you will need to install the JSDoc package. Create a folder and name it.   
Head over to your terminal and run the following commands.    
![Installation](https://github.com/Sajia09/JU_ebook_store/assets/50767962/77f20450-737c-4541-9384-f647077692d7)  
We need a config file to use JSDocs. In the root folder of the application, create a file named ```jsodc.json``` and paste the following snippet.    
![Installation_2](https://github.com/Sajia09/JU_ebook_store/assets/50767962/e5269f7c-3e99-42dc-b843-c49e3868b8a8)  
In the root folder, create a new folder named source and add a new file named ```index.js``` inside it. Here is where we are going to write the code whose documentation is to be generated.    

## Creating the Startup Script
Add the snippets below in the Script Object in the ```package.json``` file:   
![Startup](https://github.com/Sajia09/JU_ebook_store/assets/50767962/4e7d82a8-9ad0-46f9-9d3f-56ef1514fd9d)  
Now run  the command.    
![Startup_2](https://github.com/Sajia09/JU_ebook_store/assets/50767962/fed57f07-0e86-4b9a-a204-6940bba745e7)    
After which you’ll see a folder called documentation in your root folder. At this time, your folder structure should be as shown below:    
![Startup_3](https://github.com/Sajia09/JU_ebook_store/assets/50767962/31fe34c0-2a64-4f27-82a7-2ac45ece7b37)    
If you open your ```index.html``` file in the ```documentation``` folder, you should see the auto generated page where your documentation will go.    
![Startup_4](https://github.com/Sajia09/JU_ebook_store/assets/50767962/6b59ce9c-ae10-4063-bea9-30955183d9dd)  

## Basic Tags
JSDoc uses a variety of tags to document your code. The most basic tags are:
* @name: This tag specifies the name of the item being documented.
* @description: This tag provides a description of the item.
* @return: This tag specifies the return type of a function.
* @param: This tag specifies the parameters of a function.
* @type: This tag specifies the type of a variable or property.
For example, the following code documents a function called add:    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/1620ee71-aa60-49c2-9ab5-476a8e20daf3)  

## Advanced Tags
JSDoc also supports a variety of advanced tags, such as:
* @abstract: This tag indicates that an item is abstract and must be implemented by a subclass.
* @access: This tag specifies the access level of an item (public, private, protected, or package-private).
* @alias: This tag creates an alias for an item.
* @async: This tag indicates that a function is asynchronous.
* @augments: This tag indicates that an item inherits from another item.
* @author: This tag specifies the author of an item.
* @borrows: This tag indicates that an item borrows something from another item.
* @class: This tag indicates that a function is a constructor.
* @classdesc: This tag provides a description of a class.
* @constant: This tag indicates that a variable is a constant.
* @constructs: This tag specifies the constructor for a class.
* @deprecated: This tag indicates that an item is deprecated and should not be used.
* @enum: This tag declares an enum.
* @event: This tag documents an event.
* @example: This tag provides an example of how to use an item.
* @extends: This tag indicates that an item inherits from another item.
* @external: This tag indicates that an item is defined in an external library.
* @file: This tag documents a file.
* @global: This tag indicates that a variable is a global variable.
* @ignore: This tag indicates that an item should be ignored by JSDoc.
* @inherits: This tag indicates that an item inherits from another item.
* @instance: This tag indicates that a member is an instance member.
* @memberof: This tag specifies the class that an item belongs to.
* @module: This tag documents a module.
* @namespace: This tag documents a namespace.
* @package: This tag specifies the package that an item belongs to.
* @private: This tag indicates that an item is private.
* @protected: This tag indicates that an item is protected.
* @property: This tag documents a property.
* @public: This tag indicates that an item is public.
* @requires: This tag specifies the dependencies of an item.
* @returns: This tag specifies the return type of a function.
* @see: This tag provides a reference to another item.
* @since: This tag specifies the version of the software in which an item was introduced.
* @static: This tag indicates that a member is a static member.
* @template: This tag declares a template.
* @throws: This tag specifies the exceptions that a function can throw.
* @typedef: This tag declares a typedef.
* @type: This tag specifies the type of.  

## Documenting data types
JavaScript has various data types like strings, numbers, arrays, and objects. The snippets below show how to document each of them using JSDocs.      
**Strings:**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/dac40b56-438b-4c7b-895b-0d608c08e2c4)  
**Number:**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/b826f15f-9f1d-4198-b0a8-178dd0bd23df)  
**Array:**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/c5c45282-c1ad-485e-bd02-2bfb4dc832d4)  
**Object:**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/dc615de9-b5be-4075-8ce1-ba9fb39c18ab)  

## Documenting functions
Now that we know how to create JSDocs annotations for types, we can document functions by borrowing the same knowledge.    
We describe what a function does, the parameters it takes, and what it returns.    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/cac47140-33fa-475b-b2ec-e9c3c572aab8)  

## Creating Custom Types
Let us say we want to create a custom data type called programming language. We will define the custom type using the typedef keyword to specify the language object and the object name.    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/2c35b4fe-2c7d-4900-a7ca-a45899463ccc)  

## Working with Classes
Now let’s look at how we document JavaScript classes using JSDocs.    
A JavaScript class usually has a class name, data members, and methods that can be performed on it. The snippet below explains how to work with classes in JSDocs.    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/e586cfff-fd2d-4133-b5d9-058410dfc215)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/e89b492a-6804-41fa-a2ff-105368639fd0)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/24bc3eb7-0a4a-4930-9e7d-cf32773386a4)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/0e6aa915-f6a0-4eed-afc0-e6a3e1421585)  

## Looking into Modules
Maybe you’re wondering how to work around having different documents and files in the same project. Well, here is where we’ll work that out.  
You can bring modules in your documentation by importing them into the main ```index.js``` file in the source folder. For instance, we can create a module called functions, write our functions in it, and documented it.    
Create a file named ```functions.js``` in the source folder and add the snippet below.      
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/bfc989ae-e471-4ee0-8b52-c894649590f0)  
Bring the functions module into ```index.js``` by adding the following line at the top of the file.  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/20d1393a-eaf0-442d-b59c-07a4b47c5f36)  
If you run the command ```npm run doc```, you will see the module functions documented as below:    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/23d5a6f4-e703-4ea1-8d17-e5f10cd95520)  

## Tutorials
Follow the below tutorial for more understanding.  
[Documenting Your JavaScript](https://youtu.be/YK-GurROGIg?si=OIZjg4IL1JaZxr3h)  
Follow the below repo for more knowledge.  
[JSDoc project on GitHub](https://github.com/jsdoc/jsdoc)  

## Conclusion  
In this tutorial, we have learned how to use JSDocs to document JavaScript code. We took a look into documenting basic data types, arrays, objects, function parameters, and classes.  
This tutorial gives the topic a beginner-friendly approach with easy-to-understand snippets to enable you to get the maximum knowledge of the concept.  