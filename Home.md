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

https://home.microsoftpersonalcontent.com/contentstorage/CSP_1bd36155-b6f1-4c12-9484-7da168bf7bc5/_layouts/15/guestaccess.aspx?share=EQklrXgcMC5ChzSM-jkOpUYBcfBx1h6FhofWrDBNJ-K33g&e=798T2t&nav=cz0lMkZjb250ZW50c3RvcmFnZSUyRkNTUF8xYmQzNjE1NS1iNmYxLTRjMTItOTQ4NC03ZGExNjhiZjdiYzUmZD1iIVZXSFRHX0cyRWt5VWhIMmhhTDk3eGVzemFQdjNpb1JFb3gzTFRZZE9ObFV0LUQwNDktVjFSS2tiVmRyVFVQT3ImZj0wMVROQk40SUlKRVdXWFFIQlFGWkJJT05FTTdJNFE1SktHJmM9JTJGJmZsdWlkPTEmYT1Mb29wQXBwJnA9JTQwZmx1aWR4JTJGbG9vcC1wYWdlLWNvbnRhaW5lciZ4PSU3QiUyMnclMjIlM0ElMjJUMFJUVUh4b2IyMWxMbTFwWTNKdmMyOW1kSEJsY25OdmJtRnNZMjl1ZEdWdWRDNWpiMjE4WWlGV1YwaFVSMTlITWtWcmVWVm9TREpvWVV3NU4zaGxjM3BoVUhZemFXOVNSVzk0TTB4VVdXUlBUbXhWZEMxRU1EUTVMVll4VWt0cllsWmtjbFJWVUU5eWZEQXhWRTVDVGpSSlVESkJOVUkzVUZaRVNGaFNRVXRIUzBOSVZFZEpWMHBNVHpRJTNEJTIyJTJDJTIyaSUyMiUzQSUyMmQxNjc0YzI1LTViM2MtNDU5MC05YjFhLTg4ZTQzMTRhOGU2MiUyMiU3RA%3D%3D