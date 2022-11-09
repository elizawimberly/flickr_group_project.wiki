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
      },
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