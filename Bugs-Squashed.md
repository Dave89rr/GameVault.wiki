![bug1](https://user-images.githubusercontent.com/100968885/173371478-a7d4af53-f420-4e15-bc19-c7fd67301c2e.png)
* This one little line added into our Collection model associations solved an issue we encountered trying to delete collections
* Because collections contain entries, another table in our database, it was neccessary to delete all the associated entries upon deletion of a collection

![bug2](https://user-images.githubusercontent.com/100968885/173372920-a3078ac7-2bb0-4365-a198-38b529f50687.png)
* This was a surprisingly tricky router to build, partially because it took us a moment to realize that you cannot use a where clause inside of the sequelize .destroy() function. This we solved by using .findByPk() first
* The other tricky part of this router came upon realizing that the URL for this DELETE would need to be different than the URL for POSTing and PATCHing. Because we are deleting a specific entry into a collection, it was neccessary for the path to be `/entries/:entryId` rather than `/entries`
