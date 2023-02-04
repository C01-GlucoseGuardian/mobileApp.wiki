# Business Logic Architecture with BLoC
Brief explanation:
For every interaction with the API we're going to have an event, a state and a bloc.
- An event represents the action we want to do, ex. if we want to get all notifications, we're going to need a GetNotifications event
- A state is the response we're getting from the business logic to a given event. There will be 3 states for every event:
  - LoadingState
  - LoadedState
  - ErrorState
- A BLoC will be the place where all the business logic and the interaction with the API provider is done. On a new Event bloc will take care to handle it correctly and emit the states where the "interaction" will be in. An example flow will be like: RECEIVED GetNotifications STATE, EMIT LoadingState, CALL API AND WAIT FOR RESPONSE, THEN EMIT LoadedState WITH DATA, IF THERE IS AN ERROR EMIT ErrorState.

## BLoC list

### MeasurementList
- event
  - GetLastMeasurement
  - GetLastN(int n) (check if necessary)
  - GetMeasurementsInRange(int startTime, int endTime)
- state
  - LoadingState
  - LoadedState
  - ErrorState
- bloc

### Agenda
- event
  - GetAgendaList
- state
  - LoadingState
  - LoadedState
  - ErrorState
- bloc

### Notifications
- event
  - GetNotificationsList
- state
  - LoadingState
  - LoadedState
  - ErrorState
- bloc

### Doctor
- event
  - GetDoctorInfo
- state
  - LoadingState
  - LoadedState
  - ErrorState
- bloc

### Patient
- event
  - GetPatientInfo*
- state
  - LoadingState
  - LoadedState
  - ErrorState
- bloc
* We'll need a ChangePassword event, this is just to get an idea on the architecture
Missing: Auth process, Tutore view

