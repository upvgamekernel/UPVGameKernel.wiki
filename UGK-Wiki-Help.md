## Instructions to create wiki pages

1. [Login to Github](https://github.com/login)
2. Add new wiki pages directly to your repository using the web interface. [Adding wiki pages](https://help.github.com/articles/adding-wiki-pages-via-the-online-interface/)
3. Now we can start editing our new page. We can see how to edit a page (in Markdown mode) with different components. The buttons on the top, help us to be easier for us to accomplish the task. If you do not want to use the buttons in the edit mode Markdown, we use the following syntax

```txt
     # Text: Big title
     ## Text: This would be a middleweight title
     ### Text: Small Title
     [[Page name to link]]: Link to a Wiki page
     [External link Text](http://www.google.com): Link to an external page to the Wiki
     ![Alt text to image](http://www.destination.com/img/image.png): Image and alternative text
     **Text**: Bold text
     _text_: Italics
     ```xml
     <tag> XML code </ tag>
     ```: This write a block of XML code
     ```txt
     Code plaintext
     ```: This write a block of code in plain text
     + Text element unnumbered list
     - Text: unnumbered item list
     * Text: unnumbered item list
     1. Text: Element numbered list
     ***: Separator
     > Text: Text Block
```

GitHub Wiki allows us to clone our repository to our local repository. This will allow us to work offline with all files. Download [Git shell for windows](https://msysgit.github.io/) here. We need to use some [command lines](https://help.github.com/articles/pushing-to-a-remote/) with git shell, you can review the command line link. 

Open the git shell an write: git clone https://github.com/upvgamekernel/UPVGameKernel/wiki

***

**To commit correctly:**
 1. git commit -a -m "Some text to describe what are you commiting"
 2. git pull
 3. git push


