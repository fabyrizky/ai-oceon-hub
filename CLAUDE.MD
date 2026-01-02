# OceanaSync Hub - Claude AI Context

## Project Overview

OceanaSync Hub is an advanced ocean science and AI research platform built with Streamlit. It combines marine biology data, real-time ocean monitoring, and AI-powered analysis to provide comprehensive insights into marine ecosystems.

**Technology Stack:**
- Python 3.x
- Streamlit (web framework)
- Pandas, NumPy (data processing)
- Plotly (data visualization)
- Meta Llama 4 Maverick (AI assistant)

## Project Structure

```
ai-oceon-hub/
├── app.py                  # Main Streamlit application
├── .streamlit/
│   └── alternative-app.py  # Alternative app version
├── tests/
│   └── __init__.py        # Test suite initialization
├── .devcontainer/         # Dev container configuration
├── requirements.txt       # Python dependencies
├── Dockerfile            # Container configuration
└── CLAUDE.MD            # This file
```

## Core Features

### 1. Marine Dashboard (🏠)
- Global ocean metrics (temperature, pH, CO₂, sea level)
- Biodiversity hotspots tracking
- Real-time bioluminescence monitoring
- Conservation status overview
- Species distribution analysis

**Key Components:**
- `show_marine_dashboard()` - Main dashboard function
- Ocean temperature tracking with 60-day history
- Marine life correlation analysis
- Conservation status metrics (847 critically endangered, 2,341 vulnerable)

### 2. AI Assistant (🤖)
- Meta Llama 4 Maverick integration
- 230K+ marine species database
- 99.2% species identification accuracy
- Real-time marine intelligence queries

**Key Components:**
- `LlamaAIAssistant` class
- Chat interface with session state management
- Pre-configured marine intelligence topics
- Response confidence scoring

### 3. Species Database (🐠)
- 230,000+ catalogued marine species
- Four main categories: Mammals, Fish, Invertebrates, Deep Sea
- Comprehensive species details (population, habitat, depth range, conservation status)
- Interactive filtering and search

**Data Structure:**
```python
{
    "Category": {
        "Species Name": {
            "population": int,
            "status": str,
            "locations": str,
            "size": str,
            "depth": str
        }
    }
}
```

### 4. Multimodal Analysis (🔬)
- AI-powered marine image analysis
- Species identification with confidence scoring
- Environmental assessment (water quality, temperature, salinity)
- Behavior analysis and threat detection
- Bioluminescence detection

**Key Components:**
- `MarineAnalyzer` class
- Image upload and analysis pipeline
- Multi-factor environmental analysis
- Demo mode for testing

### 5. Bioluminescence Lab (✨)
- 12,400+ bioluminescent species tracked
- Global intensity mapping across ocean regions
- Species categorization (fish, jellyfish, plankton, squid, bacteria)
- Function analysis (predation, defense, communication)

### 6. Ocean Zones (🌊)
- Four depth zones analyzed:
  - Epipelagic (0-200m): 45,000 species
  - Mesopelagic (200-1000m): 23,000 species
  - Bathypelagic (1000-4000m): 12,000 species
  - Abyssopelagic (4000-6000m): 3,500 species
- Zone-specific characteristics and key species
- Depth-based species distribution visualization

## Key Classes and Functions

### LlamaAIAssistant
```python
class LlamaAIAssistant:
    model_name: str = "Meta: Llama 4 Maverick"
    api_key: str
    status: str = "🟢 Active"

    def generate_response(prompt: str) -> str
```

**Response Topics:**
- Marine life database queries
- Bioluminescence research
- Fish migration patterns
- Ocean temperature analysis
- Shark population tracking
- Whale migration monitoring

### OceanDataProvider
```python
class OceanDataProvider:
    marine_species_db: Dict[str, Dict[str, Dict]]

    def get_all_marine_species() -> pd.DataFrame
    def get_temperature_data(days=30) -> pd.DataFrame
    def get_marine_life_hotspots() -> pd.DataFrame
```

### MarineAnalyzer
```python
class MarineAnalyzer:
    species_classifier: Dict[str, List]

    def analyze_marine_image() -> Dict
```

**Analysis Output:**
- Primary species identification
- Category classification
- Confidence score (87-99%)
- Water quality assessment
- Depth zone determination
- Bioluminescence detection
- Ecosystem health status
- Behavioral analysis
- Environmental factors
- Conservation status
- Threat detection

## UI/UX Design

### Theme
- Marine-inspired color palette (blues, cyans, ocean gradients)
- Bioluminescent glow effects
- Animated ocean waves and fish
- Glassmorphism cards with backdrop blur
- Custom fonts: Orbitron (headers), Exo 2 (body)

### Animations
- Ocean wave movements
- Swimming fish (5 different speeds/positions)
- Bioluminescent grid pulsing
- Floating plankton particles
- Button hover effects with ripple
- Card hover transforms

## Data Models

### Marine Species Entry
```python
{
    "Species": str,              # e.g., "Blue Whale"
    "Category": str,             # Mammals, Fish, Invertebrates, Deep Sea
    "Population": int/str,       # Numeric or "Billions", "Trillions"
    "Conservation_Status": str,  # Endangered, Vulnerable, Stable, etc.
    "Habitat": str,             # Geographic location
    "Size": str,                # Maximum size
    "Depth_Range": str          # Depth in meters
}
```

### Temperature Data
```python
{
    "Date": datetime,
    "Temperature": float,        # Celsius
    "Depth": int,               # Meters
    "Region": str,              # Ocean region
    "Bioluminescence_Level": float  # 0.1-1.0
}
```

### Biodiversity Hotspot
```python
{
    "Location": str,
    "Species_Count": int,
    "Threat_Level": str,        # Low, Medium, High, Very High
    "Protection": str           # Percentage protected
}
```

## Development Guidelines

### Adding New Marine Species
1. Update `marine_species_db` in `OceanDataProvider.__init__()`
2. Follow existing category structure (Mammals, Fish, Invertebrates, Deep Sea)
3. Include all required fields: population, status, locations, size, depth
4. Update species count badges in UI if total changes significantly

### Adding New Analysis Features
1. Extend `MarineAnalyzer` class with new methods
2. Update `show_multimodal_analysis()` to display new results
3. Add analysis option to multiselect in UI
4. Document output format in this file

### Customizing AI Responses
1. Update response dictionary in `LlamaAIAssistant.generate_response()`
2. Add keyword triggers for new topics
3. Follow existing format with emoji + bold title + data
4. Include relevant statistics and actionable insights

### Styling Guidelines
- Use marine-themed colors (cyan: #00ffff, ocean blue: #0099cc)
- Maintain consistent card styling with `metric-card` class
- Add hover effects for interactive elements
- Use appropriate emojis for visual hierarchy
- Keep animations subtle and performant

## Common Tasks

### Running the Application
```bash
streamlit run app.py
```

### Installing Dependencies
```bash
pip install -r requirements.txt
```

### Running Tests
```bash
pytest tests/
```

### Building Docker Container
```bash
docker build -t oceanasync-hub .
docker run -p 8501:8501 oceanasync-hub
```

## API Integration Notes

### Llama AI Assistant
- API Key stored in `LlamaAIAssistant.__init__()`
- Current model: Meta Llama 4 Maverick
- Simulated responses for demo purposes
- Replace with actual API calls for production

**To integrate real API:**
1. Update `generate_response()` method
2. Add proper error handling
3. Implement rate limiting
4. Add API key management via environment variables

## Session State Management

### Chat History
```python
st.session_state.marine_chat = [
    {
        "question": str,
        "answer": str,
        "timestamp": str,
        "confidence": float
    }
]
```

### Analysis Results
```python
st.session_state.marine_analysis = {
    "primary_species": str,
    "category": str,
    "confidence": float,
    "water_quality": str,
    "depth_zone": str,
    "bioluminescence": str,
    "ecosystem_health": str,
    "behavioral_analysis": str,
    "environmental_factors": dict,
    "conservation_status": str,
    "threats_detected": list
}
```

## Performance Considerations

- Plotly charts have fallback mode when library unavailable
- Temperature data limited to 60-day rolling window
- Species database queries filtered before visualization
- Large datasets use pagination via dataframe display
- Background animations use CSS transforms (GPU-accelerated)

## Known Limitations

1. AI responses are currently simulated/demo data
2. Ocean data is algorithmically generated, not real sensor data
3. Image analysis returns demo results (no actual CV model)
4. Some species population counts are estimates
5. Bioluminescence detection is simulated

## Future Enhancement Ideas

- Real-time ocean sensor integration
- Actual computer vision model for species identification
- Historical data trends and predictions
- User authentication and personalized dashboards
- Export functionality for reports
- Mobile-responsive design improvements
- Acoustic analysis for whale songs
- Collaboration features for researchers
- Integration with marine biology databases (GBIF, WoRMS)

## Troubleshooting

### Common Issues

**Plotly charts not displaying:**
- Check `PLOTLY_AVAILABLE` flag
- Verify plotly installation: `pip install plotly>=5.17.0`
- Fallback to basic charts automatically enabled

**Styling issues:**
- Clear browser cache
- Check for CSS conflicts in custom styles
- Verify unsafe_allow_html=True for markdown components

**Session state errors:**
- Initialize state keys before access
- Use `if 'key' not in st.session_state:` pattern
- Clear state with browser refresh or st.rerun()

## Contact & Resources

- **Project Type:** Ocean Science & AI Research Platform
- **Framework:** Streamlit
- **Primary Language:** Python
- **Data Sources:** Simulated ocean data (demo purposes)
- **AI Model:** Meta Llama 4 Maverick (demo integration)

## Notes for Claude AI

When working with this codebase:

1. **Marine Data** - All species data is in `OceanDataProvider.marine_species_db`
2. **UI Components** - Custom CSS in `load_css()` function defines all styling
3. **Navigation** - Page routing handled in `main()` function via selectbox
4. **State Management** - Use Streamlit session_state for persistence
5. **Visualizations** - Always check `PLOTLY_AVAILABLE` flag before using plotly
6. **AI Integration** - Current implementation is demo/simulated responses
7. **Testing** - Test suite in `tests/` directory (currently minimal)

**Code Quality Standards:**
- Follow existing naming conventions (snake_case for functions/variables)
- Maintain consistent emoji usage for visual elements
- Keep functions focused and modular
- Add docstrings for complex functions
- Use type hints where beneficial
- Keep marine theme consistent across all features

**When Adding Features:**
- Ensure mobile compatibility
- Add appropriate error handling
- Update this CLAUDE.MD file
- Test with both plotly available and unavailable
- Maintain performance standards
- Follow existing card/metric display patterns
