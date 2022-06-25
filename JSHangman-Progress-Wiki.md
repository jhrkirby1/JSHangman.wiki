# Welcome, greetings, salutations!
6-22-22

I have already laid down the foundational work for this hangman game written in JavaScript down.  It's a fun game, and I have a limited amount of words in the library. But I have implemented the recursive search for the guessed letter.  So, if there is more than one of that letter, it will update the word that is shown to the user on the front end.  
My next steps are to...
* create an init() function and implement that.
* implement the images of the traditional hangman game in the ui.
* enhance the UI colors and spacing

And then I'm going to clean out all of the console log comments.  I'd also like to add some jest unit testing and get this hosted on Netifly.

I'm jazzed at how I was able to get the UI to update the way I wanted when I wanted.  I do want to do some more with the buttons.  Such as hiding them or disabling them when appropriate.  They are hidden while playing the game. Which is a good start.

Stay tuned!!!!! 😄 

***
6/24/22

# Oh! how much I've learned!  

I started out adding .svg files which I thought would be the best thing for my game.  But the parcel npm bundler wasn't allowing me to deploy to Netlify with those images.  And the logic I was using to update the index.html was beautiful and clean.  Alas!  I had to change all my files to .png format.  That wasn't such a big deal.  However, parcel was requiring me to import the files into the .js file for the game first.  Then... I had to specify each image file's href link in a switch statement.  It wasn't pretty.  But... it worked!  Maybe there's a plugin or a better bundler.  I will have to look into it.  But for now, here's my first Netlified web game!!!! [https://jshangman-jc.netlify.app/](https://jshangman-jc.netlify.app/)

