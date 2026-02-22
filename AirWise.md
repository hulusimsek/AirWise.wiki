📖 AirWise Documentation Wiki
Welcome to the technical documentation of AirWise. This wiki provides a deep dive into the architectural decisions, data flow, and implementation details of the application.

🏛 1. Architecture Overview
AirWise is built using Clean Architecture principles, combined with the MVVM (Model-View-ViewModel) pattern. The primary goal is separation of concerns, making the codebase highly testable, maintainable, and scalable.

Layered Structure
The project is divided into three main layers:

Domain Layer: The core of the application. It is independent of any other layer and contains Business Logic, Entities, and Use Cases.

Data Layer: Responsible for providing data to the domain layer. It implements the interfaces defined in the domain layer (Repository Implementation) and manages data sources like Retrofit (Remote).

Presentation Layer: Handles the UI logic using Jetpack Compose. It observes State from ViewModels, which interact with Use Cases.

Note: Dependency Inversion is strictly followed. The Domain layer defines the "what" (interfaces), and the Data layer defines the "how" (implementations).

🛰 2. Data Layer & Networking
The Data layer manages all external data communication.

Remote Data Source
Retrofit & Gson: Used for consuming the [WeatherAPI](https://www.weatherapi.com/).

Mappers: Since API response models (DTOs) should not leak into the UI, we use Mapper classes to transform WeatherResponseDto objects into Domain Weather entities.

Repository Pattern
The WeatherRepositoryImpl acts as the single source of truth. It handles the API calls within a Resource wrapper to manage states like Loading, Success, and Error.

🧠 3. Domain Layer & Business Logic
This layer represents the "Brain" of AirWise.

Entities
Simple POJO/Data classes that represent the weather information used throughout the app.

Use Cases
Instead of calling repositories directly from ViewModels, we use Use Cases (e.g., GetWeatherUseCase).

Single Responsibility: Each Use Case performs exactly one task.

Reusability: Use cases can be shared across different ViewModels if needed.

🎨 4. Presentation Layer (UI)
Built entirely with Jetpack Compose, the UI is reactive and state-driven.

State Management
We use UI State classes (e.g., WeatherState) to represent the screen's condition at any given time. This ensures Unidirectional Data Flow (UDF).

ViewModel: Holds the State in a StateFlow or mutableStateOf.

Compose UI: Observes the state and recomposes only when necessary.

Dependency Injection (Hilt)
Dagger-Hilt is used to manage the lifecycle of dependencies.

AppModule: Provides Retrofit instances and Repository implementations.

ViewModelComponent: Used for injecting Use Cases into ViewModels.

📍 5. Location & Permissions
AirWise utilizes Google Play Services Location for real-time tracking.

FusedLocationProviderClient: Used to fetch the last known location.

Accompanist Permissions: A modern way to handle Android's runtime permissions within the Compose lifecycle.

Fallback Mechanism: If permission is denied, the app gracefully falls back to a default location (e.g., Istanbul) to ensure a smooth user experience.

🛠 6. Best Practices Applied
SOLID Principles: High emphasis on Interface Segregation and Dependency Inversion.

Clean Code: Meaningful naming conventions and modularized logic.

Performance: Image loading is optimized using Coil's memory and disk caching.

Scalability: The architecture allows adding a local database (Room) with minimal changes to the Domain or Presentation layers.

🚀 Future Roadmap
[ ] Local Persistence: Implementing Room DB for offline access.

[ ] Unit Testing: Adding JUnit and Mockk tests for Use Cases and ViewModels.

[ ] Multi-language Support: Localization for global reach.