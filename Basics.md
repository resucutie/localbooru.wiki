LocalBooru is an image board application where images are stored and searched using tags, while working exclusively on local storage

# Creating a booru
When starting up, the first thing that will appear is this screen. It asks if you want to select an existing booru or create a new one.
![](/assets/start_screen.png)

A booru, for LocalBooru, is essentially a folder structured in a way that they can work with. It always contains a `repoinfo.json` file and a `files` folder, and those are automatically set up when creating a booru folder

To create one, select "Create a new one", create a folder where it will be your booru, and select the created folder
![](/assets/creation.mp4)

# Adding an image
You can add an image by pressing the "Add Image" button on the sidebar or on the top header
![](/assets/add_button.png)

You'll see this screen, that will be where you'll add your image
![](/assets/add_screen.png)

By hitting the big plus button, you can select the image to be added

The field below is where you'll add tags. You can automatically add them by clicking the "Generate Tags" button, but be aware that the results may not be accurate  
You may have noticed that there's multiple fields, and that's because on LocalBooru you can make a distinction between general tags, artists, characters, copyright holders and species, just like on well-known image boards like e926 and gelbooru

Below that there's the [rating](Ratings) field, which contains information about how safe is the content presented

You can also attach sources to your image, informing where you obtained it

And the last field shows related images to your image, basically similar to the parent/child system on image boards. Useful if there's alternatives version of an image
![alt text](/assets/add_screen_filled_example.png)

When done, click the "Done" button to add

## Auto-import

On LocalBooru, to make the process of adding images more convenient, you can click the "Import from service" button, which will prompt you to inser an URL. LocalBooru will automatically setup every field depending of the site. Currently it can autoimport from most booru sites by just sharing the link to the post

To make it even more convenient, if you're on mobile, sharing the URL to the app will automatically go to the prompt.

# Searching
LocalBooru works similarly to image boards, where you can filter images by typing the tag you want to filter the results. [You can read more on how to optimize your search over here](Searching)

Also, on the home screen, you can see a "recent posts" button. When clicking it, it will show all of the recent added posts.