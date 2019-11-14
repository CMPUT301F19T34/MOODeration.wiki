This page discusses the design philosophy of MOODeration. The role and responsibilities of each type of class are explained, and an example is provided for the different components of the app provided.

## Activity
The app is designed around a single activity that handles navigation and dispatches the correct Fragment.

* TODO discuss adding new fragments
* TODO discuss top level fragments
* TODO update with actual example from source code

**Note!** The code shown here is not final and may be changed as the project progresses.

## Fragments
Each Fragment handles the UI for a different screen of the app. The navigation manager makes navigating between apps simpler and allows for useful features such as a navigation drawer.

```Java
public class MoodHistoryFragment extends Fragment {
    private MoodHistoryViewModel viewModel;
  
    // other class members

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        viewModel = ViewModelProviders.of(getActivity()).get(MoodHistoryViewModel.class);
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.mood_history_layout, container, false);

        // setup other UI elements (buttons, etc)

        viewModel.getMoodHistory().observe(this, moodEvents -> {
            // update UI
        });

        return view;
    }
}
```

## ViewModels
Each Fragment should have a corresponding ViewModel that feeds the UI data to display and handles user interactions. ViewModels act as intermediates between UI and the model classes.

```Java
public class MoodHistoryViewModel extends ViewModel {
    private MutableLiveData<List<MoodEvent>> moodHistory;
    private MoodHistoryRepository moodHistoryRepository;

    public MoodHistoryViewModel() {
        this.moodHistoryRepository = MoodHistoryRepository.getInstance();
    }

    public LiveData<List<MoodEvent>> getMoodHistory() {
        if (moodHistory == null) {
            moodHistory = new MutableLiveData<>();
            loadMoodHistory();
        }

        return moodHistory;
    }

    public Task<Void> addMoodEvent(MoodEvent moodEvent) {
        return moodHistoryRepository.addMoodEvent(moodEvent);
    }

    public Task<Void> deleteMoodEvent(MoodEvent moodEvent) {
        return moodHistoryRepository.deleteMoodEvent(moodEvent);
    }

    private void loadMoodHistory() {
        moodHistoryRepository.getMoodHistory().addSnapshotListener((queryDocumentSnapshots, e) -> {
            // listener updates live data
        });
    }
}
```

ViewModel classes should be unit tested. The current approach uses the Tasks API to wait for asynchronous tasks to complete and Mockito to mock observers. **Note!** This is likely to change in the near future.

```Java
@RunWith(JUnit4.class)
public class MoodHistoryViewModelTest {
    private MoodHistoryViewModel moodHistoryViewModel;
    @Mock
    private Observer<List<MoodEvent>> observer;

    @Rule
    public InstantTaskExecutorRule instantTaskExecutorRule = new InstantTaskExecutorRule();

    // testing helper functions

    @Before
    public void setUp() throws ExecutionException, InterruptedException {
        // sign in as an anonymous user
        Tasks.await(FirebaseAuth.getInstance().signInAnonymously());
        Participant participant = new Participant(
                FirebaseAuth.getInstance().getUid(), "user");

        MockitoAnnotations.initMocks(this);

        moodHistoryViewModel = new MoodHistoryViewModel();
        moodHistoryViewModel.getMoodHistory().observeForever(observer);

        ParticipantRepository participantRepository = new ParticipantRepository();
        Tasks.await(participantRepository.remove(participant).continueWith(
                task -> participantRepository.add(participant)));
    }

    @Test
    public void testAddMoodEvent() throws ExecutionException, InterruptedException {
        MoodEvent moodEvent = mockMoodEvent();
        Tasks.await(moodHistoryViewModel.addMoodEvent(moodEvent));

        // check mood event was added
        assertEquals(moodEvent, moodHistoryViewModel.getMoodHistory().getValue().get(0));
    }
}
```

## Repositories
The repository classes main role is to abstract the data sources from the rest of the application. Repository classes should be singletons.

```Java
public class MoodHistoryRepository {
    private static MoodHistoryRepository globalInstance = null;

    private FirebaseFirestore database;
    private FirebaseUser currentUser;

    public synchronized static MoodHistoryRepository getInstance() {
        if (globalInstance == null) {
            globalInstance = new MoodHistoryRepository();
        }

        return globalInstance;
    }

    // private default constructor
    private MoodHistoryRepository() {
        database = FirebaseFirestore.getInstance();
        currentUser = FirebaseAuth.getInstance().getCurrentUser();

        // listen for auth state change
        FirebaseAuth.getInstance().addAuthStateListener(auth ->
            currentUser = auth.getCurrentUser());
    }

    public CollectionReference getMoodHistory() {
        return database.collection("users")
                .document(currentUser.getUid())
                .collection("mood_history");
    }

    public Task<Void> addMoodEvent(MoodEvent moodEvent) {
        String moodEventId = String.valueOf(moodEvent.getDate().getTime());
        return getMoodHistory().document(moodEventId).set(moodEvent);
    }

    public Task<Void> deleteMoodEvent(MoodEvent moodEvent) {
        String moodEventId = String.valueOf(moodEvent.getDate().getTime());
        return getMoodHistory().document(moodEventId).delete();
    }
```

Repositories classes need to be unit tested. The current approach uses the Tasks API to wait for asynchronous tasks to complete. **Note!** This is likely to change in the near future.

```Java
@RunWith(JUnit4.class)
public class MoodHistoryRepositoryTest {
    private MoodHistoryRepository moodHistoryRepository;
    private ParticipantRepository participantRepository;

    private MoodEvent mockMoodEvent() {
        return new MoodEvent(
                new Date(),
                EmotionalState.HAPPY,
                SocialSituation.NONE,
                "No reason");
    }

    @Before
    public void setUp() throws InterruptedException, ExecutionException {
        moodHistoryRepository = MoodHistoryRepository.getInstance();
        participantRepository = new ParticipantRepository();

        FirebaseFirestore db = FirebaseFirestore.getInstance();
        FirebaseAuth auth = FirebaseAuth.getInstance();
        Tasks.await(auth.signInAnonymously());

        Participant participant = new Participant(auth.getUid(), "user");
        Tasks.await(participantRepository.remove(participant).continueWith(
                task -> participantRepository.add(participant)));
    }

    @Test
    public void testAddMoodEvent() throws ExecutionException, InterruptedException {
        MoodEvent moodEvent = mockMoodEvent();

        assertEquals(0, Tasks.await(moodHistoryRepository.getMoodHistory().get()).size());

        moodHistoryRepository.addMoodEvent(moodEvent);
        assertEquals(moodEvent,
                Tasks.await(moodHistoryRepository.getMoodHistory().get())
                        .iterator().next().toObject(MoodEvent.class));
    }

    @Test
    public void testDeleteMoodEvent() throws ExecutionException, InterruptedException {
        MoodEvent moodEvent = mockMoodEvent();

        moodHistoryRepository.addMoodEvent(moodEvent);
        assertEquals(1, Tasks.await(moodHistoryRepository.getMoodHistory().get()).size());

        moodHistoryRepository.deleteMoodEvent(moodEvent);
        assertEquals(0, Tasks.await(moodHistoryRepository.getMoodHistory().get()).size());
    }
}

```

## Data Access Objects
Data access objects are referenced in the *Guide to app architecture* as the way Repository classes should interact with the database. While this may make sense with database used in the example, our application is simple enough that this is not be necessary. Firestore is also simple enough to make the extra layers of abstraction unnecessary.

## References
* [Guide to app architecture](https://developer.android.com/jetpack/docs/guide)
* [Firebase Firestore Using View Models and LiveData (Kotlin, Android)](https://medium.com/@deepak140596/firebase-firestore-using-view-models-and-livedata-f9a012233917)
* [How to make the perfect singleton](https://medium.com/@kevalpatel2106/how-to-make-the-perfect-singleton-de6b951dfdb0)
* [Build local unit tests](https://developer.android.com/training/testing/unit-testing/local-unit-tests.html)
* [Unit Testing for ViewModel](https://medium.com/mindorks/unit-testing-for-viewmodel-19f4d76b20d4)