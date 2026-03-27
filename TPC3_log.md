# Acceptance Test Log: TPC#3

## Goal
This individual assignment experiments with automated acceptance tests for one scenario of my own mobile app (built in TPC#1), using Flutter.
Because the current app version does not include a login screen yet, I validated one real scenario that exists in the app:

### BDD Scenario
- **Given** the app is closed
- **When** the user opens the app
- **Then** the app should navigate to the main screen
- **And** the text `"Hi! my name is Tomás"` should be visible

## Process and Tasks

### Task 1: Add Dependency for Integration Testing
**Goal:** Enable acceptance/integration tests in Flutter.

**Input (`pubspec.yaml`):**
```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  integration_test:
    sdk: flutter
```

**Command executed:**
```bash
flutter pub get
```

### Task 2: Create the Automated Acceptance Test
**Goal:** Automate the selected BDD scenario.

**File created:** `integration_test/app_test.dart`

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

import 'package:application1/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('app starts and shows Tomas greeting', (tester) async {
    app.main();
    await tester.pumpAndSettle();

    expect(find.text('Hi! my name is Tomás'), findsOneWidget);
  });
}
```

### Task 3: Execute the Test
**Command used (working version):**
```bash
flutter test integration_test/app_test.dart -d linux
```

**Output (summary):**
```text
00:00 +0: loading integration_test/app_test.dart
Building Linux application...
+1: All tests passed!
```

## Tools and Materials Used
- Flutter SDK
- `integration_test` package
- Flutter docs: https://docs.flutter.dev/testing/integration-tests

## Critical Analysis
Automated acceptance tests help Agile development by reducing repetitive manual checks and providing objective validation of user-visible behavior.

In this assignment, the BDD scenario was directly mapped to test implementation (`pumpAndSettle` + `expect`). This ensured clear traceability between requirement and automated verification.

Even with a simple app state, this process already demonstrates value: every change can be validated quickly, and regressions in key user-facing behavior are caught early. This improves developer confidence and supports continuous integration practices.
