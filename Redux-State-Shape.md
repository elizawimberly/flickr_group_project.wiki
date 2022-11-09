```js
store = {
  session: {},
  photos: {
    allPhotos: {
      [photoId]: {
        photoData,
      },
      Owner: {
          ownerData,
        }
      optionalOrderedList: [],
    },
    singlePhoto: {
      photoData,
      Owner: {
          ownerData,
      },
      tags: [tagsData],
      comments: [commentsData],
    },
  },
  albums: {
    allAlbums: {
      [albumId]: {
        albumData,
        Owner: {
          ownerData,
        },
        AlbumImage: {
          albumImageData,
        },
      },
    },
    // In this slice we have much more info about the album than in the allAlbums slice.
    singleAlbum: {
      albumData,
      Owner: {
        ownerData,
      },
      Photos: [photoData]
    },
  },
};
```