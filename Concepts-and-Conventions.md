# What is Date Taken?
Date Taken (often shortened to DT) represents the date and time a particular photo or video was taken. Having Date Taken data—and also having it be correct—is absolutely essential for keeping your photos and videos organized. Date Taken data can come from the file's metadata, the filename, or from you the user.

# How Date Taken Metadata Is Read and Updated
Date Taken data of photos and videos is read using my slick [DateTakenExtractor](https://github.com/ellman12/DateTakenExtractor/) NuGet package. PSS uses its `GetDateTakenAuto` method, which first tries examining the internal metadata of the item. If the method can't find any data there, it then tries examining the filename for common filename timestamp patterns like `20210512_104433.jpg`, `IMG_20210512_120126.jpg`, etc. If the method can't find Date Taken in the metadata or the filename, it returns `null`. 

Internal Date Taken metadata for files is updated when they are added to your library or modified by you later, using the command line program `exiftool`. This feature is most useful for jpg/jpeg image files, and mp4/mov video files, as they are designed to store this kind of data. Png files can kind of/sort of hold Date Taken metadata, but it's not really standardized. Mkv files are weird and I don't think they can contain much, if any, metadata like this. But PSS/exiftool can still write metadata to them anyways. Of course, this `exiftool` stuff only affects the file's internal metadata; PSS stores this data as part of the database.

# What Is a Short Path?
A **short path**, also known as **shortPath**, **DB short path**, or **database short path** is the path to a photo or video in your library, relative to `pss_library` (your library folder). The PSS database stores these and uses them to locate and display the items in your library.<br>
E.g., imagine an item in your library with the Date Taken of 5/12/2021 10:44:33 and the filename of `20210512_104433.jpg`. PSS would give it a short path of `2021/4/20210512_104433.jpg`. In V2.0 and beyond, `null` Date Taken is now supported, and items without a DT get short paths that look like `Unknown/filename.jpg`.

What's nice about this is it makes it super easy to move your library. Since all the short paths are relative to the library folder, you can move your library folder and nothing will need to change in the database.