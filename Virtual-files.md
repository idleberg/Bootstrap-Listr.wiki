## Description
Through virtual files, you can bring together your actual files with cloud-based media. The virtual file is a simple JSON file storing information about a media embed, currently supporting Flickr image, SoundCloud music, and videos on YouTube or Vimeo. To make use of this feature, `enable_viewer` must be enabled.

## File Format

### Flickr

    {
        "id": "3334093628",
        "user": "george_eastman_house",
        "album": "72157614812011773", // optional
        "name": "Two women seated on bench, interior"
    }

### Vimeo

    {
        "id": "48551671",
        "name": "Until the Quiet Comes"
    }

### YouTube

{
    "id": "vg0Ozh46mak",
    "name": "BADBADNOTGOOD - Bugg'n"
}