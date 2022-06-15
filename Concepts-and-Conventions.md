# What is Date Taken?
Date Taken (often shortened to DT) represents the date and time a particular photo or video was taken. Having Date Taken data—and also having it be correct—is absolutely essential for keeping your photos and videos organized. Date Taken data can come from the file's metadata, the filename, or from you the user.

# What Is a Short Path?
A **short path**, also known as **DB short path** or **database short path** is, as the name implies, the short path to a photo or video in your library. The PSS database stores these and uses them to locate and display the items in your library. They are relative to your library folder.<br>
E.g., imagine an item in your library with the Date Taken of 5/12/2021 10:44:33 and the filename of `20210512_104433.jpg`. PSS would give it a short path of `/2021/4 April/20210512_104433.jpg`. **HOWEVER, this will change in V2.0 in an effort to reduce wasted storage space by the database. It will likely change to /2021/4/20210512_104433.jpg Also in V2.0, `null` Date Taken will be supported, and those short paths would likely be something like /Unknown/filename.jpg**

What's nice about this is it makes it super easy to move your library. Since all the short paths are relative to/inside of the library folder, you can move your library folder, update the library folder location in PSS settings, and nothing will change.