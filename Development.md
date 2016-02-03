> Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live - John Woods

Welcome to the Development Page! This page is broken into four sections, each targeted for a different level of competency. All of them are about Front end development; I will create the Back end page later. Don't worry if you are not experienced enough to understand a section. If you really want to add a feature, I believe in you to learn how. 
* Beginners - This is if you have no programming background whatsoever.
* Intermediate - This is if you have a little experience with HTML/CSS. 
* Advanced - This is what I'd consider myself to be, given that Delta Sigma Pi is a business fraternity. 
* Guru - you don't even need this page; edit to your heart's content. You will know if you're at this level.

***

**Beginners**:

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

> People think that Web browsers are elegant computation platforms, and Web pages are light, fluffy things that you can edit in Notepad as you trade ironic comments with your friends in the coffee shop. _Nothing could be further from the truth_. A modern Web page is a catastrophe. It's like a scene from one of those apocalyptic medieval paintings that depicts what would happen if Galactus arrived: people are tumbling into fiery crevasses and lamenting various lamentable things and hanging from playground equipment that would not pass OSHA safety checks. - James Mickens in [To Wash It All Away](https://www.usenix.org/system/files/1403_02-08_mickens.pdf)

Hello! If you are here, I am assuming that you have some knowledge about HTML, including how to edit it and view how it will look in a browser. If you don't yet know this, please read the Beginner section. In this section, I would like to cover 4 points. CSS, Version Control Flow, WorkFlow, and Basic JavaScript. 

CSS:

CSS stands for Cascading Style Sheets. This is the primary way in which you add different effects and features to your content - the HTML files. These are typically grouped in a `css/` folder, with each file styling various themes or aspects of a webpage. Generally, `css` pages look a little like this:
```
header {
  color: #fff;
  padding-top: 80px;
  padding-bottom: 10vh; //Visual height
}
h3 {
  color: #fe2;
  font-align: center;
}
```
The `//` denotes that the following content is a comment; it is ignored by the browser when the page is displayed. If you would like to have multi-line comments, you can start it with `/*` and end the comment with `*/`. For HTML, you comment by starting the comment with `<!--` and ending with `-->`. Keep in mind for HTML you cannot have nested comments. When one html page has multiple stylesheets (css files) affecting it, the order of imports or the rank of the element being changed affects which style takes precedence. I highly recommend Free Code Camp's tutorial on CSS, as it will give a strong understanding of how different CSS works. Additionally, imagine how you would create some style to be applied on many files. If you have x files all styled by the same sheet, then you can change the style for all x files through changing merely one! 
Typically, an import for a stylesheet will look like this, which will be inside the `<head></head>`:
``` 
<head>
  ...
  <link rel="stylesheet" type="text/css" href="style.css"> <!-- The style.css is the path. If it is in the css folder, then it becomes href="css/style.css" -->
  ...
</head>
```

Version Control Flow:

  At this point, you should have a decent understanding of how Github works. If you don't, please go through the Atlassian tutorial for Github that can be found on the sidebar. For us, there are two primary aspects. First, you may edit the site through your own account or through the dsp-nurho Github account. If you are accessing through your own, then be sure to log into the dsp-nurho Github account to give yourself push permissions unless you want to send frequent pull requests. If you don't know what pull requests are, then I suggest you take this time to familiarize yourself with StackOverflow. It's a great resource. Second, there is the method of working with Github. Github has a concept called _branches_. Each branch represents a different state of the project. Typically, with two Webmasters, there will 3 branches. `master`, `[name_of_webmaster_1]`, and `[name_of_webmaster_2]`. Here is the workflow. First, copy the contents of master onto each webmaster's branch. You can do this with
```
git branch new-feature-webmaster-1 (this makes the branch)
git checkout new-feature-webmaster-1 (this switches you over to the branch)
```
You work on your own branch to complete a feature so that half-completed code doesn't get pushed online. When it is finally ready, switch back to the `master` branch and `merge` the changes. 
```
git checkout master
git merge new-feature-webmaster-1
```
You may get merge conflicts, which occurs when multiple people have accessed and changed the same part of a file to different things. To resolve this, you must open the conflicted files and find the `<<<<<` `======` and `>>>>>` tags. These will indicate the content of each version. Github's Client has a built-in UI (User Interface) for solving this, as does Atlassian's Git Client. Overall, Git will take a while to get used to. However, it is far more beneficial than detrimental, especially once you master and understand how it works. Remember, the internet is your friend.  

WorkFlow:

There are three main ways to edit code for the website. The first is to use an IDE, or Integrated Development Environment. These take care of a large part of the grunt work for you such that you may focus on developing content. They also typically provide Debuggers, which are tools that help you find the errors in your code. Personally, I highly suggest WebStorm (by JetBrain). You can get a student account with your ucdavis.edu email to use it. Next, you might use a lightweight editor such as Sublime Text to edit code, then view the results in your browser. At this point, you probably use the Github Client to push and pull code, and switch back and forth between various branches. Finally, you have terminal. 
> A GUI (graphical user interface) makes difficult things easier. A CLI (command line interface) makes impossible things possible. - Sean Davis
With the terminal, I highly suggest using a *nix environment such as Linux or OSX. You can learn popular commands with the shell commands reference in the sidebar. This is the most powerful tool of all; it is perfectly possible to develop all your code here, open the file in browser to find out how it looks and then use the browser to debug. It is also possible to interact with Github purely through the command line. As a matter of fact, this is what I do. If you choose to take this path, I applaud you since the learning curve is quite steep but also extremely rewarding. As a word of advice, I highly recommend that you download Homebrew. This can be found in the side bar, but basically Homebrew will take care of the programming technologies that you need, and also take care of their dependencies for you (aka if Program A relies on Program B, can A find B?)

Basic JavaScript:
JavaScript is in charge of defining logic for the website, and can actually be used for both front end and back end development. In fact, this is what I am currently learning to do with `Meteor.js`. 

***

**Advanced**:
At this point, you should have a solid knowledge of how to use the command line on a *nix System, as well as a decent knowledge of HTML/CSS, with perhaps some JavaScript. Just in case, here are two extremely useful linux commands:
```
grep -r "name" .
```
```
find . -name "*.html"
```
The first command, ```grep```, will search the CONTENTS of files for the string "name". The ```-r``` flag means that it will search recursively. For more information, please refer to Sean's guide on the sidebar or type ```man grep``` into Terminal. Next, the ```find``` command will search through the NAMES of files. For instance, the ```*``` indicates that any string of any length can go there, and will return all results that end with ```.html```. 

Other useful tips at this point are IDE's. IDE stands for Integrated Development Environment, and will allow you to develop much more quickly and also help you debug your code. I highly recommend WebStorm, made by JetBrains. At this point, you should try creating pages and sites of your own or even optimizing code and adding new features. Congratulations! 

***

**Guru**: