# Auto Layout

After creating a reasonably simple app, connecting the calculator function and adding a little bit of my own, a function to check if DIV / 0 Error, I decided to take on Auto Layout.

I'll be honest - it was complicated. Initially just working through the relationship between the constraints had me thinking how this all worked. Eventually I came across a tutorial which helped me work through exactly the problem I wanted to solve. How do I manage a cluster of views, in my case buttons.

Well eventually it ended up being fairly simple. It's all about creating constraints with the top buttons to where you want to link these buttons and the bottom buttons to where you want to link these buttons. Then making sure all the different buttons are related to each other. This means create]ing constraints for the left and right edges, creating constraints to ensure the width and height are equal.

Finally I got to a point where everything worked as expected.

A big lesson I have learnt from this is iOS development is so much more about the coding, so much of my time has been spent dealing with more design type issue. The app is still ugly, but at least I'm one step closer to creating an application which I can publish on the App Store.


