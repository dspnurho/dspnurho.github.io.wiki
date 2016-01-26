> Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live - John Woods

Welcome to the Development Page! This page is broken into four suggestions, each targeted for a different level of competency. All of them are about Front end development; I will create the Back end page later. Don't worry if you are not experienced enough to understand a section. If you really want to add a feature, I believe in you to learn how. 
* [[Beginners|#Beginners]] - This is if you have no programming background whatsoever.
* [Intermediate](#Intermediate) - This is if you have a little experience with HTML/CSS. 
* [Advanced](#Advanced) - This is what I'd consider myself to be, given that Delta Sigma Pi is a business fraternity. 
* [Guru](#Guru) - you don't even need this page; edit to your heart's content. You will know if you're at this level.


***

**#Beginners**:
#Beginners

> Give a man a program, frustrate him for a day.
> Teach a man to program, frustrate him for a lifetime. - Waseem Latif

Hello! I'm proud of you for actually applying to maintain and update the website. By extension, it means I have somewhat succeeded in my pledge-term-long-goal of teaching everybody some CS. Hopefully it serves you well, as it has helped me. I like to think that from your point of view, there are two important options making up one important choice to understand. There are two 'types' of programming relevant to you. The first is the conventional, logic based programming. This is ubiquitous - it is how your computer makes decisions, how your toaster decides to give you something to put your jam on, and how your hopefully future Tesla decides to navigate you to your destination. The second is formatting and displaying data. In terms of the website, it is probably more important for you to learn this first. This way, when you have mastered getting certain elements on the website to show or hide, you will be able to fully focus on how the logic of programming works. Now, I don't typically say this, but for this use case, since you are likely not a Computer Science major, this option is the one that will allow you to work with the rest of the marketing team. However, if you are going for employability and feel that the website is fine as is, then I highly recommend learning the logic of programming. 

The second option, which is the one I will introduce and elaborate on first, is composed of a markup language called HTML. Markups are different from programming languages in that they do not have logic. In this context, HTML has your content (the actual text or images). At this point in time, I will assume that you have no experience with Terminal or *nix shells, and will explain as if you have a Mac. Hopefully you are able to translate it over to PC if you have one, since this part is all pretty similar. 

HTML:

Let's start off with making a document. Create a new folder somewhere on your computer, and name it whatever you want. For my purposes, I will call this your home. Everything starts from here, and resides within this folder (or its subfolders). Create a new text document, with the ending .txt. Open this document, and type these lines:
```
<!doctype html>
<html>
<head>
  <title>My First Webpage!</title>
</head>
<body>
  <p>Hello World!</p>
</body>
</html>
```
Save and close the file, then rename the ending to .html. Finally, double click on the file - it should open up in your browser with the text you just typed. 

There are several aspects at play here. First, the file extension. All files are made out of bits; the file extension doesn't change anything. However, the file extension does tell the computer what program to open the file in. For instance, your computer likely has .html files open in your default browser, and has .txt open in your default txt program, say TextEdit or NotePad. Feel free to change the extension back and forth, opening the file in each respective program. It is also possible to right click, and select "open with" then choose a program. 

Now for the actual code. The first line, `<!doctype html>` tells the browser what kind of file it is, such that it may display it properly. You need this at the top of every html file, which is every different page. Each part that starts with <[sometext]> and ends with </[sometext]> is called a _tag_. The code above has several tags: `head`, `body`, `title`, `p`. Every html file has 2 main parts, the `head` and the `body`. The head specifies information such as the title, which is the content that shows up on the tab icon in browser. This also takes care of imports for css, which I will get into later. The body is the actual content, or body of the page. All of your page's content will appear here. The `<p></p>` tag indicates that the text in between the open and close tags is part of a *p*aragraph.

At this point I'd like to introduce a program called [Sublime Text](http://www.sublimetext.com). This is a widely used text editor for programmers - it has syntax highlighting (basically highlighting different important keywords), plugins, and is extremely quick and lightweight. It is extremely important to optimize your workflow - the general programs and style in which you work. Here's a potential workflow you may use. There are three important aspects: (1) Changing HTML or other code, (2) Viewing and testing code, and (3) Pushing code online. For now, don't worry about the 3rd step. Going back and forth between the first two steps, you might have your home folder open in Finder or Explorer (Mac and Windows respectively), with your HTML or code open in Sublime Text. You edit your code in Sublime, save it, and switch to your browser (Open this in the beginning). For viewing and testing code, refresh the page open in your browser. This is your workflow. Finally, you have step 3. This is the most complex, but at a basic level it involves `push`ing your code online, so that people anywhere may access it through www.dsp-nurho.com. For learning this, I recommend the Atlassian guide to Github, which can be found in the sidebar.

Github:

This is a program that is incredibly important for all aspects of programming, not just website development. Github is, at its very core, a VCS or Version Control System. Think for a moment - How do I work on a program at the same time as the rest of my teammates? (In this case, the marketing team and other Webmasters/Directors of Technology) There must be something in place for concurrent modification, but one person's edits must not interfere with another, especially since if one person is editing they might not know that the other person is editing as well. This means we cannot take a "Google Docs" approach, where the same file can be modified in multiple places simultaneously.  

***

**Intermediate**:

***

**Advanced**:

***

**Guru**: