While the reminder screen editor gives you a bunch of options, I decided to not include some of the options that I think won't be used much and that would clutter the editor's settings pages. For example: if you create a rectangle shape with rounded corners, all corners need to have the same roundness. I did this because I think having four sliders for each of the four corners would just be confusing and messy. But I still wanted to give users the possibility to do this if they really wanted to. That is where direct file editing comes in.

  

Before I explain how to do this, a few important points:

*   While you have this guide to help you get going, I will not provide assistance with this type of editing. Please do not contact me if you don't understand it, or if you broke your file by doing this.
*   There is a huge chance you will at one point break your file, so always create a copy before you start editing.  
    
*   Editing the reminder screens directly requires some technical knowledge. For most people, the editor should be more than enough.

# Opening the .sirs file

To get started, export your screen as a .sirs file (just tap share) and move the file to your computer. You can open the file with most archiving programs that can open .zip files (I recommend WinRar). If your archiver refuses to open the .sirs file, you can change its extension to .zip and try again. Remember to change it back to .sirs when importing it back into the app.  

  

# Editing the file

﻿When you've opened the file, you can see it has more files inside. The most important ones are:  

*   Info.json: contains file info, like the file version, the screens title, description, and author
*   design.json: This file contains the actual screen design.

  
As you can see, all data is stored in JSON format. For more info on JSON, visit [w3schools](https://www.w3schools.com/js/js_json_intro.asp "Link: https://www.w3schools.com/js/js_json_intro.asp").

  

If you want to start editing the files directly I recommend first opening the default screen and reading the design.json to get a feeling for how this all works. While I'm not going to provide exact instructions on what is possible and how you should do it, I will give the solution to the example I used at the start of this guide (differently rounded corners on a rectangle).

  

Let's say you open your file and this is the shape you want to change:

`   ``{`  
  `"type":"rectangle",`  
  `"elevation":20,`  
  `"topStartCorner":{`  
      `"type":"sharp",`  
      `"size":0.0`  
  `},`  
  `"topEndCorner":{`  
      `"type":"sharp",`  
      `"size":0.0`  
  `},`  
  `"bottomStartCorner":{`  
      `"type":"round",`  
      `"size":0.5`  
  `},`  
  `"bottomEndCorner":{`  
      `"type":"round",`  
      `"size":0.5`  
  `}`  
`}`

  

As you can see the two upper corners are not rounded. Let's make them rounded, but with a size of 0.1 (which is different than the size of the bottom corners, which are 0.5). Then our shape becomes this:

  

`{`  
  `"type":"rectangle",`  
  `"elevation":20,`  
  `"topStartCorner":{`  
      `"type":"round",`  
      `"size":0.1`  
  `},`  
  `"topEndCorner":{`  
      `"type":"round",`  
      `"size":0.1`  
  `},`  
  `"bottomStartCorner":{`  
      `"type":"round",`  
      `"size":0.5`  
  `},`  
  `"bottomEndCorner":{`  
      `"type":"round",`  
      `"size":0.5`  
  `}`  
`}`  

  

And just like that, you now have a shape with differently rounded corners on the top and the bottom.

  

As for the rest of the options, you'll have to figure those out yourself. Happy Editing!