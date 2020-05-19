<img src="https://github.com/EthanLi126/y10_3/blob/master/writeup/menuo.gif" width="700">

Shown in Figure 1, I used both arrays and an if statement to toggle the menu overlay when the menu button was clicked. If the Menu Button contained the class "change", it would mean that it had already been clicked as the "change" class animated the button when it had been clicked. The statement would then remove the "change" class and add the "changerev" class which animates the button when the menu has been closed. The statement would also style the height of the overlays to "h[0]", which corresponds to 0% in the array "h". The container for the search bar would also have its width set to "h[0]"and its opacity set to 0 in order to prevent it from appearing immediately when the menu was activated again. 

The else statement does the inverse in terms of classes, while setting the hight of the overlays to "h[1]", which corresponds to 100% in the array "h".

##Figure 1

![](https://github.com/EthanLi126/y10_3/blob/master/writeup/menuif.png)

