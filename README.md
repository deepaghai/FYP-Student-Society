# University Student Societies

A **Flutter and Firebase** app for managing student societies, developed as a final-year Computer Science project at SZABIST.

A society head can plan an event, allocate a budget and assign volunteer tasks. Students can follow updates, volunteer for activities and receive certificates for their contributions. The app also supports society elections.

## Features and source code

| Feature | Where to look |
| --- | --- |
| Account registration, sign-in and password recovery | [Registration](lib/SIGNUP/), [Authentication](lib/Authpage.dart), [Password recovery](lib/forgot.dart) |
| Student and society head profiles | [Profiles](lib/Profiles/) |
| Event planning and budget allocation | [Events](lib/event/), [Budgets](lib/event%20budget/) |
| Volunteer assignments and certificates | [Volunteering](lib/Volunteer/), [Certificates](lib/Certificate.dart) |
| Society elections | [Elections](lib/Election/) |
| Campus news, workshops and notifications | [Posts](lib/Posting/), [Notifications](lib/notificationController/) |

## Running locally

The app uses Dart and Flutter with Firebase Authentication, Cloud Firestore and Firebase Storage. [main.dart](lib/main.dart) initializes Firebase before launching the app.

1. Choose a Flutter SDK compatible with the [Dart constraint](pubspec.yaml) of `>=2.12.0 <3.0.0`. A Flutter installation bundled with Dart 3 will require a dependency migration.
2. Clone the repository and install dependencies.

   ```sh
   git clone https://github.com/deepaghai/FYP-Student-Society.git
   cd FYP-Student-Society
   flutter pub get
   ```

3. Create a separate Firebase project for development. Set up Authentication, Firestore and Storage with appropriate access rules. Use the FlutterFire CLI to generate [firebase_options.dart](lib/firebase_options.dart) for your own project and target platform.
4. Start an emulator or connect a device, then run the app.

   ```sh
   flutterfire configure
   flutter run
   ```

Use test accounts for both roles and sample data for events and elections. A new Firebase project starts without the original society records.

## QA scenarios

The existing [widget test](test/widget_test.dart) checks Flutter’s sample counter. The following manual checks are proposed for the society workflows and have not been run as part of this documentation update.

| Scenario | Test action | Expected result |
| --- | --- | --- |
| Role permissions | Sign in as a student and try to edit an event budget. | The change is blocked and the saved amount stays the same. |
| Budget validation | Enter a negative amount, then enter a valid amount and reopen the event. | The invalid value is rejected and the valid amount persists. |
| Event visibility | Create an event as a society head and open it from a student account. | The event title, date and details match on both accounts. |
| Duplicate volunteering | Submit the same volunteer request twice for one event. | Only one request is recorded for that student and event. |
| Election integrity | Cast a vote, reopen the election and try to vote again with the same account. | The second attempt does not increase the vote count. |
| Notifications | Publish an update and open the notification on a student device. | The notification opens the matching update. |
