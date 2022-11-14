```js
const store = {

     // Slice 1
    session: {

        // Branch A
        user: {
            id: number,
            firstName: string,
            lastName: string,
            email: string,
            token: string,
        },
    },


    // Slice 2
    photos: {

        // Branch A
        // normalized object
        allPhotos: {
            [photoId]: {
                id: number,
                userId: number,
                albumId: number,
                name: string,
                about: string,
                url: string,
                private: boolean,
                takenOn: string,
                createdAt: string,
            },
        },

        // Branch B
        // normalized object
        userPhotos: {
            [photoId]: {
                id: number,
                userId: number,
                albumId: number,
                name: string,
                about: string,
                url: string,
                private: boolean,
                takenOn: string,
                createdAt: string,
            },
        },

        // Branch C
        singlePhotoDetails: {
            id: number,
            userId: number,
            albumId, number,
            name: string,
            about: string,
            url: string,
            private: boolean,
            takenOn: string,
            createdAt: string,
            // normalized object
            Comments: {
                [commentId]: {
                    commentId: number,
                    userId: number,
                    comment: string,
                },
            },
            // normalized object
            Tags: {
                [tagId]: {
                    tagId: number,
                    tag: string,
                }
            },
        },
    },


    // Slice 3
    albums: {

        // Branch A
        // normalized object
        allAlbums: {
            [albumId]: {
                id: number,
                userId: number,
                name: string,
                about: string,
                createdAt: string,
                },
            },
        },

        // Branch B
        singleAlbumDetails: {
            id: number,
            userId: number,
            name: string,
            about: string,
            createdAt: string,
            // normalized object
            Photos: {
                [photoId]: {
                    id: number,
                    userId: number,
                    albumId: number,
                    name: string,
                    about: string,
                    url: string,
                    private: boolean,
                    takenOn: string,
                    createdAt: string,
                },
            },
        },
    },
};
```