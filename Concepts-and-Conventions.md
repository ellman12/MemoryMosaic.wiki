# What is Date Taken?
Date Taken (often shortened to DT) represents the date and time a particular photo or video was taken. Having Date Taken data—and also having it be correct—is absolutely essential for keeping your photos and videos organized. Date Taken data can come from the file's metadata and/or the filename. You the user can also set the DT for any item at any time.

## How Date Taken Metadata Is Read and Updated
Date Taken data of photos and videos is read using my slick [DateTakenExtractor](https://github.com/ellman12/DateTakenExtractor/) NuGet package.

Internal Date Taken metadata for files is updated when they are added to your library or modified by you later, using the command line program ExifTool. This feature is most useful for jpg/jpeg image files, and mp4/mov video files, as they are designed to store this kind of data. Png files can kind of/sort of hold Date Taken metadata, but it's not really standardized. Mkv files are weird and I don't think they can contain much, if any, metadata like this. But ExifTool can still write metadata to them anyways. This only affects the file's internal metadata; MM stores this data as part of the database.

# What Is a Relative/Short Path?
A **relative path**, also known as **short path**, **shortPath**, **DB short path**, or **database short path** is the path to a photo or video in your library, relative to `mm_library` (your library folder). The MM database stores these and uses them to locate and display the items in your library.

E.g., imagine an item in your library with the Date Taken of `5/12/2021 10:44:33` and the filename of `20210512_104433.jpg`. MM would give it a short path of `2021/4/20210512_104433.jpg`. In V2.0 and beyond, `null` Date Taken is now supported, and items without a DT get short paths that look like `Unknown/filename.jpg`.

What's nice about this is it makes it super easy to move your library. Since all the short paths are relative to the library folder, you can move your library folder and nothing will need to change in the database. Also, if you ever decide to stop using MemoryMosaic (😢), your items are still organized.