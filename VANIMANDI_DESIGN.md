# Design Document: VaniMandi (AI-Driven Multilingual Trade Bridge)

## Overview

VaniMandi is a comprehensive web platform that bridges language barriers in Indian agricultural markets through AI-powered voice translation, real-time price discovery, and intelligent negotiation assistance. The system combines modern web technologies with specialized AI services to create an accessible, voice-first trading environment for vendors with varying literacy levels.

The platform follows a microservices architecture with a React.js frontend, Python FastAPI backend, and integration with government APIs (Bhashini, Agmarknet) for translation and market data services. The design prioritizes performance, scalability, and accessibility while maintaining data security and regulatory compliance.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile Web Browser]
        B[Desktop Web Browser]
    end
    
    subgraph "Frontend Layer"
        C[React.js/Next.js App]
        D[Voice Interface Module]
        E[Price Discovery UI]
        F[Negotiation Assistant UI]
    end
    
    subgraph "API Gateway"
        G[FastAPI Gateway]
        H[Authentication Middleware]
        I[Rate Limiting]
    end
    
    subgraph "Backend Services"
        J[Translation Service]
        K[Price Discovery Service]
        L[Negotiation Bot Service]
        M[User Management Service]
        N[Analytics Service]
    end
    
    subgraph "Data Layer"
        O[PostgreSQL - User Data]
        P[Redis - Cache & Sessions]
        Q[File Storage - Audio Files]
    end
    
    subgraph "External APIs"
        R[Bhashini API]
        S[Whisper API]
        T[Agmarknet API]
        U[OpenAI/LLM API]
    end
    
    A --> C
    B --> C
    C --> D
    C --> E
    C --> F
    D --> G
    E --> G
    F --> G
    G --> H
    H --> I
    I --> J
    I --> K
    I --> L
    I --> M
    I --> N
    J --> R
    J --> S
    K --> T
    L --> U
    M --> O
    N --> O
    J --> P
    K --> P
    L --> P
    J --> Q
```

### Translation Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant TranslationService
    participant Bhashini
    participant Whisper
    participant TTS
    
    User->>Frontend: Speaks in regional language
    Frontend->>TranslationService: Audio data + source language
    TranslationService->>Bhashini: Speech-to-Text request
    alt Bhashini available
        Bhashini-->>TranslationService: Transcribed text
    else Bhashini unavailable
        TranslationService->>Whisper: Fallback STT request
        Whisper-->>TranslationService: Transcribed text
    end
    TranslationService->>Bhashini: Translation request
    Bhashini-->>TranslationService: Translated text
    TranslationService->>TTS: Text-to-Speech request
    TTS-->>TranslationService: Audio response
    TranslationService-->>Frontend: Translated audio + text
    Frontend-->>User: Plays translated audio
```

## Components and Interfaces

### Frontend Components

#### VoiceInterface Component
```typescript
interface VoiceInterfaceProps {
  sourceLanguage: string;
  targetLanguage: string;
  onTranslationComplete: (result: TranslationResult) => void;
  onError: (error: TranslationError) => void;
}

interface TranslationResult {
  originalText: string;
  translatedText: string;
  audioUrl: string;
  confidence: number;
}
```

#### PriceDiscovery Component
```typescript
interface PriceDiscoveryProps {
  location: GeolocationCoordinates;
  onPriceUpdate: (prices: MarketPrice[]) => void;
}

interface MarketPrice {
  commodity: string;
  market: string;
  minPrice: number;
  maxPrice: number;
  modalPrice: number;
  date: string;
  distance: number;
}
```

#### NegotiationBot Component
```typescript
interface NegotiationBotProps {
  currentOffer: number;
  marketData: MarketPrice[];
  productDetails: ProductInfo;
  onAdviceGenerated: (advice: NegotiationAdvice) => void;
}

interface NegotiationAdvice {
  recommendation: 'accept' | 'reject' | 'counter';
  suggestedPrice?: number;
  reasoning: string;
  confidence: number;
}
```

### Backend Service Interfaces

#### Translation Service API
```python
class TranslationService:
    async def speech_to_text(
        self, 
        audio_data: bytes, 
        source_language: str
    ) -> STTResult
    
    async def translate_text(
        self, 
        text: str, 
        source_lang: str, 
        target_lang: str
    ) -> TranslationResult
    
    async def text_to_speech(
        self, 
        text: str, 
        language: str
    ) -> TTSResult
    
    async def voice_to_voice_translate(
        self, 
        audio_data: bytes, 
        source_lang: str, 
        target_lang: str
    ) -> VoiceTranslationResult
```

#### Price Discovery Service API
```python
class PriceDiscoveryService:
    async def get_market_prices(
        self, 
        commodity: str, 
        location: Optional[Location] = None
    ) -> List[MarketPrice]
    
    async def get_nearby_markets(
        self, 
        location: Location, 
        radius_km: int = 50
    ) -> List[Market]
    
    async def get_price_trends(
        self, 
        commodity: str, 
        days: int = 30
    ) -> PriceTrend
```

#### Negotiation Bot Service API
```python
class NegotiationBotService:
    async def analyze_offer(
        self, 
        offer: float, 
        market_data: List[MarketPrice], 
        product_info: ProductInfo
    ) -> NegotiationAdvice
    
    async def generate_counter_offer(
        self, 
        current_offer: float, 
        fair_value: float, 
        negotiation_context: NegotiationContext
    ) -> CounterOffer
```

## Data Models

### User and Authentication Models
```python
class User(BaseModel):
    id: UUID
    phone_number: str
    preferred_language: str
    location: Optional[Location]
    created_at: datetime
    last_active: datetime
    verification_status: bool

class UserSession(BaseModel):
    session_id: str
    user_id: UUID
    expires_at: datetime
    device_info: str
```

### Translation Models
```python
class TranslationRequest(BaseModel):
    audio_data: bytes
    source_language: str
    target_language: str
    user_id: UUID

class TranslationResult(BaseModel):
    original_text: str
    translated_text: str
    audio_url: str
    confidence_score: float
    processing_time: float
```

### Market Data Models
```python
class MarketPrice(BaseModel):
    commodity: str
    market_name: str
    state: str
    district: str
    min_price: float
    max_price: float
    modal_price: float
    date: date
    arrival_quantity: Optional[float]

class PriceQuery(BaseModel):
    commodity: str
    location: Optional[Location]
    date_range: Optional[DateRange]
    user_id: UUID
```

### Trade and Analytics Models
```python
class TradeRecord(BaseModel):
    id: UUID
    user_id: UUID
    commodity: str
    quantity: float
    agreed_price: float
    market_price_at_time: float
    negotiation_rounds: int
    timestamp: datetime
    outcome: str  # 'completed', 'cancelled', 'pending'

class UserAnalytics(BaseModel):
    user_id: UUID
    total_trades: int
    average_price_vs_market: float
    successful_negotiations: int
    preferred_commodities: List[str]
    monthly_volume: float
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several areas where properties can be consolidated:

- Translation accuracy properties (1.1, 1.2, 1.3) can be combined into comprehensive translation pipeline properties
- Caching properties (2.5, 9.3) are logically similar and can be consolidated
- Error handling properties (10.1, 10.4, 10.5) share common patterns
- Performance properties (2.1, 7.3, 9.2) test similar timing constraints
- UI responsiveness properties (7.1, 7.4, 7.5) test related interface behaviors

### Core Properties

**Property 1: Voice Translation Pipeline Integrity**
*For any* audio input in a supported language, the complete voice-to-voice translation pipeline (speech-to-text → translation → text-to-speech) should produce audio output in the target language with measurable confidence scores
**Validates: Requirements 1.1, 1.2, 1.3**

**Property 2: Translation Confidence Handling**
*For any* translation request with confidence below 80%, the system should request user retry rather than proceeding with low-confidence results
**Validates: Requirements 1.4**

**Property 3: Noise Filtering Preservation**
*For any* clean audio sample, adding background noise should not prevent successful speech recognition after noise filtering
**Validates: Requirements 1.6**

**Property 4: Price Discovery Performance**
*For any* valid product price query, the system should return market data within 3 seconds
**Validates: Requirements 2.1**

**Property 5: Location-Based Market Prioritization**
*For any* location with nearby markets, price results should prioritize markets within 50km radius over distant ones
**Validates: Requirements 2.2**

**Property 6: Price Aggregation Accuracy**
*For any* set of market prices, the displayed minimum, maximum, and average values should correctly reflect the mathematical calculations of the input data
**Validates: Requirements 2.3**

**Property 7: Data Staleness Detection**
*For any* market data older than 24 hours, the system should display appropriate staleness warnings
**Validates: Requirements 2.4**

**Property 8: Caching Behavior Consistency**
*For any* frequently requested data, subsequent requests within the cache window should return cached results with improved response times
**Validates: Requirements 2.5, 9.3**

**Property 9: API Fallback Reliability**
*For any* primary API failure, the system should seamlessly fallback to alternative services or cached data with appropriate user notifications
**Validates: Requirements 2.6, 8.3**

**Property 10: Negotiation Analysis Completeness**
*For any* negotiation request, the bot should consider all available factors (market data, quality, quantity, seasonal factors) in generating advice
**Validates: Requirements 3.1, 3.3**

**Property 11: Offer Evaluation Logic**
*For any* buyer offer, the negotiation bot should provide consistent accept/reject/counter advice based on market rate comparisons
**Validates: Requirements 3.2**

**Property 12: Multilingual Bot Communication**
*For any* user language preference, negotiation bot advice should be communicated in that language
**Validates: Requirements 3.4**

**Property 13: Volatility Warning Generation**
*For any* market data showing high volatility, the system should generate appropriate risk warnings for vendors
**Validates: Requirements 3.5**

**Property 14: Session Context Preservation**
*For any* negotiation session, conversation context should be maintained across multiple interaction rounds
**Validates: Requirements 3.6**

**Property 15: Voice Command Recognition Accuracy**
*For any* supported voice command, the system should recognize and execute it with at least 85% accuracy
**Validates: Requirements 4.2**

**Property 16: Text-to-Speech Availability**
*For any* displayed information, text-to-speech playback should be available in the user's preferred language
**Validates: Requirements 4.3**

**Property 17: Voice Recognition Fallback**
*For any* voice recognition failure, the system should provide simple visual alternatives for user interaction
**Validates: Requirements 4.5**

**Property 18: Offline Voice Command Support**
*For any* basic navigation command, offline voice recognition should function without network connectivity
**Validates: Requirements 4.6**

**Property 19: Two-Factor Authentication Enforcement**
*For any* sensitive operation, the system should require two-factor authentication regardless of current session state
**Validates: Requirements 5.2**

**Property 20: Data Encryption Compliance**
*For any* data transmission, all trade data and personal information should be encrypted using SSL/TLS
**Validates: Requirements 5.3**

**Property 21: Security Monitoring Response**
*For any* suspicious login activity, the system should trigger notifications and additional verification requirements
**Validates: Requirements 5.6**

**Property 22: Comprehensive Activity Logging**
*For any* user activity (price inquiries, negotiations, trades), the system should create corresponding log records
**Validates: Requirements 6.1**

**Property 23: Trade History Completeness**
*For any* trade history request, displayed transactions should include all required fields (dates, products, prices, outcomes)
**Validates: Requirements 6.2**

**Property 24: Performance Report Generation**
*For any* user with trade history, monthly reports should accurately calculate average selling prices versus market rates
**Validates: Requirements 6.3**

**Property 25: Analytics Presentation Format**
*For any* analytics display, data should be presented in visual charts with voice narration capability
**Validates: Requirements 6.4**

**Property 26: Privacy Protection in Reports**
*For any* comparative report generation, vendor privacy should be protected through data anonymization
**Validates: Requirements 6.6**

**Property 27: Responsive Design Consistency**
*For any* screen size between 4-7 inches, the interface should render correctly and remain fully functional
**Validates: Requirements 7.1**

**Property 28: Network Optimization Behavior**
*For any* poor network conditions, the system should optimize data usage and provide offline functionality
**Validates: Requirements 7.2**

**Property 29: Performance Under Network Constraints**
*For any* 3G network simulation, core features should load within 5 seconds
**Validates: Requirements 7.3**

**Property 30: Orientation Adaptation**
*For any* device orientation change, the interface layout should adapt appropriately without losing functionality
**Validates: Requirements 7.4**

**Property 31: Touch Gesture Support**
*For any* supported touch gesture, the system should trigger the correct navigation or voice input activation
**Validates: Requirements 7.5**

**Property 32: Graceful JavaScript Degradation**
*For any* JavaScript-disabled environment, basic functionality should remain available through server-side rendering
**Validates: Requirements 7.6**

**Property 33: API Monitoring and Alerting**
*For any* API performance degradation, the system should generate appropriate administrator alerts
**Validates: Requirements 8.4**

**Property 34: Rate Limiting Handling**
*For any* API rate limit encounter, requests should be queued and users should be informed of delays
**Validates: Requirements 8.5**

**Property 35: External Data Validation**
*For any* external API response, data should be validated before processing to ensure integrity
**Validates: Requirements 8.6**

**Property 36: Translation Performance Guarantee**
*For any* voice translation request, processing should complete within 5 seconds
**Validates: Requirements 9.2**

**Property 37: Load-Based Function Prioritization**
*For any* high system load condition, critical functions should be prioritized over non-essential features
**Validates: Requirements 9.4**

**Property 38: Query Optimization Behavior**
*For any* database query exceeding 2 seconds, the system should implement optimization or caching
**Validates: Requirements 9.6**

**Property 39: Localized Error Messaging**
*For any* error condition, messages should be provided in the user's preferred language
**Validates: Requirements 10.1**

**Property 40: Offline State Management**
*For any* network disconnection, user progress should be saved and restored when connectivity returns
**Validates: Requirements 10.2**

**Property 41: Privacy-Protected Error Logging**
*For any* system error, logs should be created for administrators while protecting user privacy
**Validates: Requirements 10.3**

**Property 42: User-Friendly Error Translation**
*For any* external API error, the system should provide meaningful explanations to users rather than technical error codes
**Validates: Requirements 10.4**

**Property 43: Automatic Retry Mechanisms**
*For any* transient failure, the system should implement automatic retry logic before reporting permanent failure
**Validates: Requirements 10.5**

**Property 44: Graceful Degradation**
*For any* critical error, the system should maintain partial functionality rather than complete failure
**Validates: Requirements 10.6**

## Error Handling

### Translation Service Error Handling
- **Speech Recognition Failures**: Implement confidence thresholds and retry mechanisms
- **API Unavailability**: Fallback to alternative services (Whisper for Bhashini)
- **Network Timeouts**: Queue requests and provide user feedback
- **Language Detection Errors**: Prompt users to specify source language

### Price Discovery Error Handling
- **API Rate Limiting**: Implement exponential backoff and request queuing
- **Stale Data**: Display warnings for data older than 24 hours
- **Location Services**: Graceful degradation when GPS is unavailable
- **Market Data Validation**: Reject obviously incorrect price data

### User Interface Error Handling
- **Voice Command Failures**: Provide visual alternatives
- **Network Disconnection**: Save state and resume on reconnection
- **Browser Compatibility**: Server-side rendering fallback
- **Touch Gesture Failures**: Alternative navigation methods

## Testing Strategy

### Dual Testing Approach

The VaniMandi system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific API integration examples (Bhashini, Agmarknet)
- Edge cases in price calculations
- Authentication flow validation
- Error condition handling
- UI component behavior

**Property-Based Tests** focus on:
- Universal translation pipeline behavior across all language pairs
- Price aggregation accuracy across all market data combinations
- Caching consistency across all request patterns
- Security enforcement across all user operations
- Performance guarantees across all network conditions

### Property-Based Testing Configuration

- **Testing Library**: Use Hypothesis for Python backend services, fast-check for TypeScript frontend
- **Test Iterations**: Minimum 100 iterations per property test
- **Test Tagging**: Each property test must reference its design document property
- **Tag Format**: `# Feature: vani-mandi, Property {number}: {property_text}`

### Testing Coverage Requirements

1. **Translation Pipeline Testing**
   - Property tests for voice-to-voice translation accuracy
   - Unit tests for specific language pair examples
   - Integration tests for API fallback scenarios

2. **Price Discovery Testing**
   - Property tests for price aggregation mathematics
   - Unit tests for specific market data scenarios
   - Performance tests for API response times

3. **Security Testing**
   - Property tests for authentication enforcement
   - Unit tests for specific attack scenarios
   - Integration tests for data encryption validation

4. **UI/UX Testing**
   - Property tests for responsive design across screen sizes
   - Unit tests for specific accessibility features
   - Integration tests for voice command recognition

The combination of unit and property-based tests ensures both concrete functionality validation and comprehensive input coverage, providing confidence in the system's correctness across all possible usage scenarios.