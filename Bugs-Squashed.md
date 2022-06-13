![bug1](https://user-images.githubusercontent.com/100968885/173371478-a7d4af53-f420-4e15-bc19-c7fd67301c2e.png)
* This one little line added into our Collection model associations solved an issue we encountered trying to delete collections
* Because collections contain entries, another table in our database, it was neccessary to delete all the associated entries upon deletion of a collection