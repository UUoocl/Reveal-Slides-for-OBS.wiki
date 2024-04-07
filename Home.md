Welcome to the Reveal-Slides-for-OBS wiki!

### Plugin logic
Sequence describing how the Slides and SpeakerView communicate. 


```mermaid
sequenceDiagram
     
speakerView->>+CiF: n key pressed
participant CiF as CurrentSlide iFrame
    CiF->>+Slides: 'next' ws
    Slides->>AdvSceneSwitcher: 'next' ws  
    Slides->>Slides: next method API
    Slides->>-Slides: Slide Changed Event
    Slides->>CiF: SpeakerView update ws
    CiF->>speakerView: update speaker view notes ws
    Slides->>AdvSceneSwitcher: AdvSceneSwitcher trigger ws
```
