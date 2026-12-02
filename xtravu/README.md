# Xtravu 🏃‍♂️📊

**Xtravu** is a feature-rich, modern Android running and fitness companion application built natively with **Jetpack Compose** and **Material 3**. Designed for runners, endurance athletes, and fitness enthusiasts, Xtravu combines advanced running analytics, World Masters Athletics (WMA) age grading, race predictions, pace calculators, and Garmin FIT file activity analysis into a sleek, fast, and local-first mobile experience.

---

## 🌟 Key Features

### 1. Age Grading & WMA Standards (`AgeGrade`)
- **World Masters Athletics Standards**: Calculates age-graded percentages and performance levels using official WMA road standards (Male & Female road tables up to 2025).
- **Comparative Analysis**: Compare your race times and performance against world-class standards across different ages and distances.

### 2. Comprehensive Running Calculators (`Calculator` & `Converter`)
- **Pace, Distance, & Time**: Seamlessly calculate any running variable given the other two.
- **Unit Flexibility**: Switch instantly between metric (kilometers, meters, min/km) and imperial (miles, yards, min/mile).
- **Custom Pickers**: Interactive, smooth custom time/distance/pace pickers designed for mobile usability.

### 3. Race Predictor (`Predictor`)
- **Predictive Modeling**: Estimate race finish times (5K, 10K, Half Marathon, Full Marathon, etc.) based on recent performance data using established endurance formulas (e.g., Riegel's formula).

### 4. Garmin & FIT File Analysis (`Garmin` & `Tools`)
- **FIT File Parsing**: Import and extract detailed lap data, splits, heart rate, cadence, and elevation profiles from `.fit` activity files.
- **Fastest Splits Chart**: Visualize fastest split intervals and training progress over time.
- **Training Progress**: Track weekly/monthly mileage, consistency, and pacing trends.

### 5. Athlete Profile & Secure Storage (`Profile` & `Security`)
- **Personal Metrics**: Manage runner profile data, birthdate, gender, and default units.
- **Secure Key Storage**: Encrypted local storage for API tokens and user credentials using Android Security crypto libraries.

---

## 🛠️ Tech Stack & Architecture

Xtravu follows modern Android architecture guidelines (MVVM, Repository pattern, Clean Architecture principles):
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose) with [Material 3](https://m3.material.io/) design components and dynamic theming.
- **Architecture Components**: ViewModel, StateFlow, Lifecycle, and Navigation Compose.
- **Dependency Injection**: [Hilt](https://dagger.dev/hilt/) for robust, testable dependency management.
- **Local Persistence**: [Room Database](https://developer.android.com/topic/libraries/architecture/room) for caching activities, splits, and laps, combined with Jetpack DataStore Preferences for user settings.
- **Data Parsing**: Custom FIT file extractor (`net.tintreach:fit`) and JSON activity parsers.
- **Language**: 100% Kotlin with Coroutines & Flow for asynchronous computations.
