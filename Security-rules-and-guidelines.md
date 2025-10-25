This document concerns itself with how we implement rules for users to access data.

As you all know, in a social media platform, users should not have access to all of the other users' data, especially considering that we want to implement a mechanism to block users from seeing someone else's posts unless they are friends.

Therefore, we need to make the following separation:

1. Data that is available to every user in order for them to discover other users on the platform
2. Data that is proprietary to the user and cannot be accessed by anyone else unless consent is given.

### 1. Data that is available to every user

At this point in time (later updates will be included here), we have decided that only the following elements will be available for every user:

- The uid of the user
- The username of the user

In this way, we can check whether two users are friends and also make users discoverable through the search functionality.

### 2. Data that proprietary to the user

Here is any other type of data not included above. This includes but it is not limited to:

- The posts on the feed 
- Editing / adding items to a post that they are creating
- Details about their friend list, etc. 

### Implementing these security rules

As we have done in the milestone 3 for the bootcamp, each piece of data will have a field called ownerId which will represent which user owns that piece of information.

Then, in the repository where we access that data, we need to set the ownerId every time with the authenticated user's id. For a good example of how this is implemented check out this link [M3 solution repository example](https://github.com/swent-epfl/bootcamp-25-B3-Solution/blob/main/app/src/main/java/com/github/se/bootcamp/model/todo/ToDosRepositoryFirestore.kt).

Lastly, the firestore rules need to be updated. While the M3 soluton rules seem correct, they might ignore some cases that we have been using in testing, for example,  reading a document in firestore which is not actually there. In order to accomodate all of our usecases, we should update the rules with the following permissions:

```
match /items/{itemId} {
      allow read: if isAuthed() &&
                        (resource == null || resource.data.ownerId == request.auth.uid);

      allow create: if isAuthed()
          && request.resource.data.ownerId == request.auth.uid;

      allow update: if isAuthed()
             && resource.data.ownerId == request.auth.uid;

      allow delete: if isAuthed()
             && (resource == null || resource.data.ownerId == request.auth.uid);
    }
```

Here of course, the itemId is the unique identifier of the piece of data and items is just a placeholder for the name of the collection of the data you want to add. When doing the implementation, don't forget to change these two things.

Remember that this is not set in stone, for example, for the outfit posts we have additional security rules such that if you are a friend of someone you can also see their posts in your feed. Take the above rules as guidelines.

### Debugging

If you run into issues when modifying your tests to accomodate the security rules, remember that the **tests need to be changed to accomodate the security rules, not the other way around!** As such, here are some tips for debugging when things go wrong:

1. Do not forget that when trying to gather all items, if you do not filter by ownerId then you will get permission denied. This was also explained in the M3 handout and you can see how to handle it in the solution above.
2. If you are implementing features that are trying to discover new users, please use the class for the data that is shared by all users. This class will be named UserMetadata and will be implemented in S3. 
3. If you still get Permission Denied, use the firestore emulator interface and look at the requests that go wrong. Try to isolate the problem by commenting out multiple operations of the firestore until you are left with the one that has problems. 
