# Intro
This tool will use exported bookmarks from Chrome/Brave and generate screenshots of each URL in the bookmarks file.

A companion docker image called `sa7ori/bookmark2screenshot_gallerymaker` 

This tool is part of a family of tools to help with management, archiving, and analysis of data collected during large research projects:
|Tool | Link | Description |
|-|-|-|
|OCRDocker | https://hub.docker.com/r/sa7ori/ocrdocker | Extract text from image files and archive it | 
| GoALPoST | https://github.com/s7ephen/goalpost | Extract all names, proper nouns from ebooks, pdfs, and text files using Natural Language Processing "Part o    f Speech Tagging" | 
| Seacrane | https://github.com/s7ephen/seacrane/wiki#finding-duplicate-files-and-making-a-directory-snapshot-filedups | Finding Duplicate Files and directory tree-diffing | 
| ArchiveBox | https://archivebox.io/ | not my tool, but highly recommend. (I have a similar private project, i will release soon). It is like running http://archive.is on your own computers(s). |
 
# Requirements
- Firefox
- sed/awk
- to keep it simple it should just be on a linux system with the above

Eventually it will hopefully be in a standalone docker container.

# How it works
1. Export your Bookmarks to html from Brave/Chrome/Chromium
2. Use `bookmark2screenshot` to extract URLs from bookmarks file
3. Run `bookmark2screenshot` to generate screenshot images from the bookmarks.
4. Generate a webgallery of the images by using a companion tool called [bookmark2_screenshot_gallerymaker](https://hub.docker.com/r/sa7ori/bookmark2screenshot_gallerymaker)

which can then be used to generate a static HTML gallery (with "lightbox" feature) from the generated screenshots.

Eventually I'd like to put bookmark2screenshot and the companion gallery making tool that is bundled into [sa7ori/bookmark2_screenshot_gallerymaker](https://hub.docker.com/r/sa7ori/bookmark2screenshot_gallerymaker) into a single docker container that can do both the screenshotting and gallery generation. (But bundling Firefox/x11 headless in docker is non trivial.)

Nonetheless there is value to having the gallery making tool in a container by itself (because of all the fonts and image manipulation libraries that tend to conflict with other stuff).

## Using Bookmark2Screenshot
First we need to export our bookmarks ![7eb3e80b5dcd3a816ee109a8b7294e82.png](./media/884f29d1f88648fbb75c38ba0bc74337.png)

### 1. Extract URLs from Bookmarks
Next we generate the URLs file by running `bookmark2screenshot` to see what needs to be done.
(eventually this step will just be integrated, but I wanted to make it flexible across browser versions for now)
![cf0871f4be5e59db63883bf8c3443aa7.png](./media/c22b31812700469c816e74016736f319.png)
We run the recommended command:
`cat bookmarks_7_12_23.html | sed -e 's/^A HREF="//' | awk -F\" '{ print $2 }' | sort | uniq > bookmarks_7_12_23.txt`

After running the command to generate the URLs we now have a text file with one URL (from the bookmarks) per line. 
![6c4ed86fe9c7acd51ec1e8eb4513929d.png](./media/4a6849f98f5d42cf9507f4dc1bb8410c.png)
As an artifact of how the URL extraction is done, there may be some invalid URLS, you can delete those lines by editing the file (they will usually be sorted to the top of the file). Leaving them will just generate screenshots of unresolved URLs.
![58a61f1293e9f2e71c15e0c32d48abff.png](./media/76f21a4d75b548928466b992a12c6d36.png)

### 2. Generate Screenshots
Now we can commence the screenshot generation using the URLs file we generated. To do this you will need Firefox installed unfortunately. (As mentioned above I'd like to get this into a docker container to it future proof and more portable.)
![94e05b29f636f0d4494a895fb8dabb96.png](./media/98ca17dddeeb475db8fdacbe5e55d2b9.png)
![d4a342b8084f306aa7cf9d589a9a2f10.png](./media/b8fef2853b104ba6b82c0e092a8926ea.png)

The tool will preview some of the URLs for you, show you the total count, generate an output directory, and commence screenshotting. When it is done it will jump a json log of URLs and screenshots to disk, but keep in mind there will also be a text file of the same name as the screenshot that contains the URL of the screenshot. When the tool is done executing you can see all the screenshots in the output directory that was created by the tool
![01687fa8258bb3d807151bc2b1091db8.png](./media/d90364a4575b45cf9bfc43f7dab35e4f.png)
![09896f6a8a92793cdf8c2194e8882f75.png](./media/d5e29842664b4bc4831a005a62cbc37e.png)

### 3. Generating a Gallery from these screenshots
Now that we have created a directory full of screenshots of our bookmarks, we can also now optionally create a gallery of these. For this we will be using the `bookmark2screenshot_gallerymaker` docker container. 
Found here: https://hub.docker.com/r/sa7ori/bookmark2screenshot_gallerymaker

To make downloading and executing of this container easier there is a shellscript included in this repository. 

You can manually `docker pull` the image, but it is not necessary. Simply run the `bookmark2screenshot_gallerymaker.sh`
You will see in the Usage that it takes two arguments. 
1. The Directory full of images from which to create the HTML gallery.
2. The output directory to place the HTML gallery in
![c55723c070d815007c5c7ef75fb99768.png](./media/5ca17fdf66d64a6fbae1b2da791f0732.png)

#### Run bookmark2screenshot_gallerymaker.sh 
So we run `bookmark2screenshot_gallerymaker.sh` and it passes all the necessary arguments and options into the docker container, downloading it first if necessary. (Make sure to pass fully qualified file paths to it, because docker is dumb and complains about relative paths)
![2f899c5d69dbe6d5b6cb90c2900a9b4d.png](./media/b03a8631c92d44ef9479ba4a2fd09c91.png)

After a short while it will be done and a new directory containing a web-gallery of our images should be there:
![355e2ee8c80f3fbf19bc3ad28d276743.png](./media/fb543c41fef14762b79390fc5b9ae60a.png)

We can then use the HTTP Server built into [Seacrane](https://github.com/s7ephen/seacrane/wiki#share-a-directory-via-http-httpdir) (or any other way to serve that directory to a webbrowser) to see the results.
![972e56530b90a22cda4ed603661c1056.png](./media/afbbb9d9b3904452bfd619fd90f773e1.png)

#### It all works!
Excellent, it seems to be working:
![9fa759e3a1f846348790919815b6c845.png](./media/8d419c30c593405aa5459f9ccc29523b.png)

#### Video demo of the results
Let's try from another computer since [seacrane](https://github.com/s7ephen/seacrane/wiki#share-a-directory-via-http-httpdir) is serving it to the network.
This is a video demo of the gallery. 
[bookmark2screenshot_gallery_demo_2x.mp4](./media/590eccbde350496f8e99b6f9e9c9f01c.mp4)


![LargeGifEmbed](./media/bookmark2screenshot_gallery_demo_4x_much_lowerrez.gif)
