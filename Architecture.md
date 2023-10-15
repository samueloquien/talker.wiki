# Context diagram

```mermaid
C4Context
    title System Context diagram for Talker
    Person(user, "User")
    Boundary(sb1, "Talker App", "MOBILE/DESKTOP"){
        System(UI, "GUI", "Graphical user interface")
        System(appBackend, "App backend", "Python classes for application <br/> logic and interaction with cloud")
    }
    Boundary(b2,"External services", "THIRD_PARTY"){
        Boundary(sb2, "Google Cloud Services", "CLOUD"){
            System(TTS, "Text-to-speech", "Converts a text string into audio")
            System(STT, "Speech-to-text", "Converts an audio into a text string")
        }
        Boundary(sb3, "OpenAI server", "CLOUD"){
            System(gpt, "ChatBot", "Chat service based on an LLM")
        }
    }
    BiRel(user, UI, "talks to")
    Rel(appBackend, TTS, "request audio from text")
    Rel(appBackend, STT, "recognize audio into text")
    Rel(appBackend, gpt, "ask questions")
    
    UpdateLayoutConfig($c4ShapeInRow="1", $c4BoundaryInRow="2")
```
