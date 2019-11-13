This page discusses the design philosophy of MOODeration. The role and responsibilities of each type of class are explained, and an example is provided for the different components of the app provided.

## Activity
The app is designed around a single activity that handles navigation and dispatches the correct Fragment.

* TODO discuss adding new fragments
* TODO discuss top level fragments
* TODO update with actual example from source code

## Fragments
Each Fragment handles the UI for a different screen of the app. The navigation manager makes navigating between apps simpler and allows for useful features such as a navigation drawer.

```Java
// TODO
```

## ViewModels
Each Fragment should have a corresponding ViewModel that feeds the UI data to display and handles user interactions. ViewModels act as intermediates between UI and the model classes.

```Java
// TODO
```

## Repositories
The repository classes main role is to abstract the data sources from the rest of the application. Repository classes should be singletons.

```Java
// TODO
```

## Data Access Objects.
Data access objects are referenced in the *Guide to app architecture* as the way Repository classes should interact with the database. While this may make sense with database used in the example, our application is simple enough that this is not be necessary. Firestore is also simple enough to make the extra layers of abstraction unnecessary.

## References
* [Guide to app architecture](https://developer.android.com/jetpack/docs/guide)
* [Firebase Firestore Using View Models and LiveData (Kotlin, Android)](https://medium.com/@deepak140596/firebase-firestore-using-view-models-and-livedata-f9a012233917)
* [How to make the perfect singleton](https://medium.com/@kevalpatel2106/how-to-make-the-perfect-singleton-de6b951dfdb0)