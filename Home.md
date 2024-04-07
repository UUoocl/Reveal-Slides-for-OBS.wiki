Welcome to the Reveal-Slides-for-OBS wiki!

### Plugin logic

```mermaid
sequenceDiagram
    SpeakerView->>+SpeakerView: n key pressed ws
    SpeakerView->>+Slides: 'next' ws
    Slides->>AdvSceneSwitcher: 'next' ws  
    Slides->>Slides: next method API
    Slides->>-Slides: Slide Changed Event
    Slides->>SpeakerView: SpeakerView update ws
    Slides->>AdvSceneSwitcher: AdvSceneSwitcher trigger ws
```
