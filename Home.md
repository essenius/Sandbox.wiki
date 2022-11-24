Welcome to the Sandbox wiki!

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
        +String beakColor
        +swim()
        +quack()
    }
    class Fish{
        -int sizeInFeet
        -canEat()
    }
    class Zebra{
        +bool is_wild
        +run()
    }
```

```mermaid
classDiagram
    Program ..> CollectionCleaner
    Program ..> Logger
    CollectionCleaner ..> ProjectCleaner
    CollectionCleaner ..> ProjectListProvider
    ProjectCleaner ..> Command
    ProjectCleaner ..> Logger
    Program ..> LogParser
    LogParser ..> Command
    LogParser ..> ExtensionClass
    Command ..> Logger
    LogParser ..> Logger
```

