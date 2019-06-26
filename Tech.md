- [Code editer](#code-editer)
- [Extensions](#extensions)
  * [EJS language support](#ejs-language-support)
  * [HTML snippets](#html-snippets)
  * [Auto close tag](#auto-close-tag)
- [Linters](#linters)
  * [ESlint](#eslint)
  * [JSlint](#jslint)
  * [JSHint](#jshint)
- [Command line](#command-line)
- [Github workflow](#github-workflow)

# Code editer

Before I started working on this project I used to work with the code editor named Brackets. Brackets is a lightweight, modern code editor. A couple of selling points for brackets are:
- Inline editors. Brackets allows you to open a window into the code you care the most about. For example if you want to add CSS to a specific ID, just hover over the ID push command/ ctr+e and brackets shows you all the CSS applied to this particular ID.
- Live preview. Get a connection with your browser. Edit something in the code and you will directly see the changes in the browser.
- Preprocessor Support. With Brackets you can use Quick Edit and Live Highlight with your LESS and SCSS files which will make working with them easier than ever.

![5ba9f5a2b6ff8d637b2596a6f284f867](https://user-images.githubusercontent.com/45427711/60181756-357a5e00-9823-11e9-84cd-3e72750f14ba.jpeg)

Although after seeing my professors work with VSC and hearing a lot of positive things about the code editor I decided to do a bit more research.
Pros for VSC are:
- Lots of extensions. There is even a whole market specially for VSC.
- Build in terminal. You do not have to switch between code editor and terminal, because Visual Studio Code had a build in terminal.
- Debugging. Debugging code is made easier with a build in debugging tool.
- Finally and maybe most important, VSC is free.

![visualstudio_code-card](https://user-images.githubusercontent.com/45427711/60181692-0fed5480-9823-11e9-947e-f1d8311275f2.png)

After downloading and testing VSC I decided to switch. Of course I had to let go of the very helpful live editor, but because this project was more about the backend the build in terminal was more important.

# Extensions
After installing VSC I started adding useful extensions to make coding with this code editor easier. 

## EJS language support
Because I am using EJS templating in this project it was easier to download the EJS extension that supports EJS language in VSC and highlights the templating tags.

## HTML snippets
HTML snippets is easy to use. For example when I type in form and hit tab HTML snippets will transform this into <form action=‘ ‘></form>. This will speed up my coding process.

## Auto close tag
When I type in a opening tag this extension will automatically add a closing tag with HTML or JavaScript.

# Linters
“Linting is the process of running a program that will analyse code for potential errors.” (Oded, 14-12-2011)

## ESlint
pros:
- ES 6
- Flexible
- Custom rules

cons:
- Needs a lot of work because of configuration

I chose ESlint, because of the documentation it was easier to follow and understand. By running eslint ./ will fix a lot of errors so it is not only easier to understand but also easier to use.

## JSlint
pros: 
- Is already configured

cons:
- Can’t add custom rules
- bad documentation
- Not configurable

## JSHint
pros:
- ES 6
- Community support

cons:
- No custom rules

# Command line
During this project we were asked to used the terminal for a majority of our projects. This way we could learn what the terminal can and can’t do. They asked us to personalise out terminal, but because I get distracted quickly I liked keeping my terminal as clean as possible. I did change the background and text colour to black and green to give it a more hacker feeling and scaring the passenger sitting next to me in the train.

<img width="1278" alt="Screen Shot 2019-06-26 at 14 41 06" src="https://user-images.githubusercontent.com/45427711/60181496-9d7c7480-9822-11e9-81f7-e09f0c962e1a.png"> 

# Github workflow
For my GitHub workflow I used the Github desktop even though I knew every step to use in the terminal. Using the desktop application allowed me to keep my projects separate and commit, push to a branch within a couple of clicks. During the team project I added branches for every feature I started creating and named them according to the rules we created as a team. The first part defines the type of branche feature, document, fix. The second part will be the name of this feature, document or fix.

<img width="956" alt="Screen Shot 2019-06-26 at 14 40 01" src="https://user-images.githubusercontent.com/45427711/60181547-b84ee900-9822-11e9-9a47-141e053a409c.png">