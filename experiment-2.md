```mermaid
flowchart TD
    A["The Great Treasure<br/>12 Chocolate Frogs"] --> B{"The Sharing Command<br/>Give 3 to each friend"}
    B --> C[Perform Subtraction Spell<br/>12 - 3 = 9]
    C --> D{Any Treasure Left?<br/>Is result > 0?}
    D -- Yes --> C
    D -- No --> E["Count the Subtraction Spells!<br/>We did it 4 times"]
    E --> F["The Division Answer<br/>12 ÷ 3 = 4"]
    
    F -.->|The Reversing Spell| G["The Multiplication Check<br/>4 friends × 3 frogs = 12 frogs"]
    G -.-> A
    
    subgraph "The Secret Revealed: Division is Repeated Subtraction"
        C --> D
    end

```
