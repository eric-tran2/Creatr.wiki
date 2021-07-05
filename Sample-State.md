```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'iAmEric',
        profilePicture: 'my-linked-in-photo-43261345.png',
        accountCreated: '2021-07-02 11:23:53 UTC '
      }
      2: {
        id: 2,
        username: 'jimmyPestos@gmail.com',
        profilePicture: 'jimmy-pestos-from-bobs-burger.png',
        accountCreated: '2022-02-02 02:35:01 UTC'
      }
    }

    photos: {
      88: {
        id: 88,
        uploaderId: 46,
        title: 'Cresent Moon at Sunset',
        description: 'Made it to the top of the mountain to get this shot!',
        image: 'sunset-take-42.png',
        uploadedAt: '2021-10-11 07:07:05 UTC'
      }
      96: {
        id: 96,
        uploaderId: 25,
        title: 'Too fast, too furious',
        description: 'I love cars, can't you tell?',
        image: 'my-brand-new-lfa.png',
        uploadedAt: '2021-08-16 06:57:12 UTC'
      }
    }

    albums: {
      1:{
        id: 1,
        uploaderId: 25,
        title: 'My cars',
        photos: [
          7,
          12,
        ],
        albumCreated: '2022-08-16 11:42:12 UTC'
      }
      2: {
        id: 2,
        uploaderId: 72,
        title: 'My portrait shots for clients',
        photos: [
          2,
          9,
          11,
          25
        ],
        albumCreated: '2021-12-21 01:47:02 UTC'
      }
    }

    comments: {
      32: {
        id: 32,
        comment: 'Photo looks a little distorted',
        commenterId: 12,
        photoId: 2,
        commentedAt: '2021-12-25 11:17:11 UTC'
      }
      22: {
        id: 22,
        comment: 'Not bad',
        commenterId: 2,
        photoId: 19,
        commentedAt: '2021-12-20 12:07:02 UTC'
      }
    }

    tags: {
      7: {
        id: 7,
        photoId: 11,
        tag: 'Cars'
      }

      8: {
        id: 8,
        photoId: 24,
        tag: 'Animals'
      }
    }

    session: {
      currentUser:{
        id: 12
      }
    }

    errors: {
      loginFailure: ['Invalid username/password'],
      album: ['Title cannot be blank'],
      photos: ['Incorrect file format, please try saving it as a photo format']
    }
  }
}
```