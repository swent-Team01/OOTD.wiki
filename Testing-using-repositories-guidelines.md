With the new refactoring added to the tests, there need to be some guidelines when writing new ones, especially if you want to use repositories created by other people.

# How to add new repositories when testing?

In the current format of tests, any new repository needs to be added in the class BaseTest, in its setUp function. The way you do this is exactly as the format of the other repositories, let's look for example at the outfitRepository because it is the only one right now which does not have a provider.

The class BaseTest has the variable:

```lateinit var outfitPostRepository: OutfitPostRepositoryFirestore```

In the setUp function we have the line:

```outfitPostRepository = OutfitPostRepositoryFirestore(FirebaseEmulator.firestore, FirebaseEmulator.storage)``` 

Practically, you just need to create a lateinit var with the same name as your repository and then initialize it in the setUp function. This way it can be accessible by anyone wanting to use it, for example, for end2end tests!

# How to write new tests?

If you want to use tests that use the FirebaseEmulator, you need to inherit the class FirestoreTest. This makes sure that the setting up and tearing down of all the resources is done properly, including the cleaning up of the database.

# How to use repositories in the new tests?

Just use them as simple attributes of the class because they are inherited from FirestoreTest. Therefore if you want to access the outfitPostRepository, you just need to do outfitPostRepository.yourFunction()


Link for the User Beta test: [docs](https://docs.google.com/document/d/1BlSI4H9mYibaUJ6K45IAn0UybfhD3scmbfdlxPQSAUE/edit?usp=sharing)