Welcome to the Reveal-Slides-for-OBS wiki!

### Plugin logic
Sequence describing how the Slides and SpeakerView communicate. 


```mermaid
sequenceDiagram
     
speakerView->>+CiF: n key pressed postMessage
participant CiF as CurrentSlide iFrame
    CiF->>+Slides: 'next' webSocket
    Slides->>AdvSceneSwitcher: 'next' webSocket  
    Slides->>Slides: next method API
    Slides->>-Slides: Slide Changed Event
    Slides->>CiF: SpeakerView update webSocket
    CiF->>speakerView: update speaker view notes webSocket
    Slides->>AdvSceneSwitcher: AdvSceneSwitcher trigger webSocket
```
