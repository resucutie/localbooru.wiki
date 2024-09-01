LocalBooru's format is open and anyone can interact with it

# Structure
A booru, on LocalBooru's view, is a folder containing a file called `repoinfo.json` and a folder called `files`. There's also a folder called `thumbnails` which holds compressed files that are the same size and have the same name as the original files. Each time LocalBooru tries to load an image, it creates that folder and creates the thumbnail, but that folder is not required for the specification
```
booru/
├─ files/
│  ├─ a.png
│  ├─ b.png
│  ├─ c.png
├─ thumbnails/ (only used by LocalBooru's app)
│  ├─ a.png
│  ├─ b.png
│  ├─ c.png
├─ repoinfo.json
```

# repoinfo.json
The repoinfo.json contains all of the metadata information about the whole booru, such as tags for each image, tag types, etc. It is in the JSON format and it is intended to be readable for user maintainance if needed.

## Structure

### `files`
Type: Array<[Image](#type-image)>  
Present since: 1.0.0  
Required

It contains the metadata of all images

### `specificTags`
Type: Object<String, Array<String>>  
Present since: 1.2.0  
Required

It contains the type of each tag  
The key of the object is set as the tag type's name and the value is all of the tags that are under that tag type  
There are 4 types that are predicted by LocalBooru, that is: `artist`, `character`, `copyright` and `species`

This example shows that when the tags `unknown_artist sylveon umbreon pokemon pokemon_(creature)` are put in analysis, `unknown_artist` should be the artist, `sylveon` and `umbreon` should be marked as the characters, `nintendo` and `pokemon` the copyright holders, and `pokemon_(creature)` the species
```json
{
    "specificTags": {
        "artist": [
            "unknown_artist",
            "anonymous_artist",
            "third-party_edit",
            "artist_name"
        ],
        "character": [
            "fan_character",
            "umbreon",
            "sylveon"
        ],
        "copyright": [
            "nintendo",
            "pokemon"
        ],
        "species": [
            "pokemon_(creature)",
            "pokemon_(species)"
        ]
    }
}
```

### `collections`
Type: Array<[Collection](#type-collection)>  
Present since: 1.6.0-prerelease1  
Required

Collections are sets of orderned images that contains a name

## Type: ImageID
Type: String

Is just a string with an integer representing an image ID. It has to follow the order of the array that's storing the file

## Type: CollectionID
Type: String

Is just a string with an integer representing an collection ID. It has to follow the order of the array that's storing the collection

## Type: Rating
Type: `"safe"` | `"questionable"` | `"explicit"` | `"illegal"`

It contains 4 possible values: `safe`, `questionable`, `explicit`, `illegal`. The `none` value does not exist

## Type: Image
Type: Object

Is an object containing the image metadata

### `id`
Type: [ImageID](#type-imageid)  
Present since: 1.0.0  
Required

It contains the ID of the image

### `filename`
Type: String  
Present since: 1.0.0  
Required

The name of the file that's referring to. It is assumed that the file is on `files/`

Example: `a.png`

### `tags`
Type: String  
Present since: 1.0.0  
Required

All of the tags associated with the image. The tags should be separated with a space and it should not include any [modifiers](Searching#modifiers) or [metatags](Searching#metatags)

Example: `solo 1boy chibi`

### `rating`
Type: Rating
Present since: 1.4.0  

Sets the rating of the image. If not given, [the rating "none"](Ratings#-none-ratingnone) should be assumed when the field is not given

### `sources`
Type: Array<String>  
Present since: 1.0.0  

Array of URLs that the image comes from

### `related`
Type: Array<[ImageID](#type-imageid)>  
Present since: 1.5.0

ID of images that corelate with eachother

### `note`
Type: String
Present since: 1.5.0

A note to add with the message. It is expected that this property does not stay empty

## Type: Collection
Type: Object

It is an object containing information about a collection

### `id`
Type: [CollectionID](#type-collectionid)
Present since: 1.6.0-prerelease1  
Required

The ID of the collection

### `pages`
Type: Array<[ImageID](#type-imageid)>
Present since: 1.6.0-prerelease1  
Required

The images that the collection holds

### `name`
Type: String
Present since: 1.6.0-prerelease1  
Required

The name of the collection