The layer architecture the application will follow is called [Onion Architecture](https://www.codeguru.com/csharp/understanding-onion-architecture/)

```mermaid
graph TB
subgraph "Presentation"
  subgraph "Infrastructure"
    subgraph "Domain Services"
      subgraph "Domain Model"
      end
    end
  end
end
```