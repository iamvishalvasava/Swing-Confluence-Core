# Swing Confluence Core
## Strategy Architecture — Version 3.00

### 1. System Overview

Swing Confluence Core uses a multi-timeframe
quantitative framework for XAUUSD.

The architecture combines higher-timeframe
directional analysis with lower-timeframe
signal confirmation.

### 2. Architecture Flow

```mermaid
flowchart TD
    A[XAUUSD Market Data] --> B[Multi-Timeframe Processing]

    B --> C[H4 Quantitative Trend Layer]
    B --> D[M15 Signal Analysis Layer]

    C --> E[Directional Confluence]
    D --> E

    E --> F{Signal Alignment}

    F -->|Bullish Alignment| G[Long Signal]
    F -->|Bearish Alignment| H[Short Signal]
    F -->|No Alignment| I[No New Signal]

    G --> J[Trade Execution]
    H --> J

    J --> K[Position Monitoring]
    K --> L[Exit Management]
