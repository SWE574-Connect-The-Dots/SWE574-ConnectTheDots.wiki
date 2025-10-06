# Text-to-Speech (TTS) User Stories

## User Persona: Ayşe Yılmaz

**Age:** 76

**Profession:** Retired History Teacher

**Location:** Kars, Turkey

**Condition:** Age-related macular degeneration (medium vision loss in central vision)

**Experience:** Moderate tech usage, comfortable with smartphone and tablet, learning to use accessibility features. Knows English.

**Goals:** Read and contribute to discussions on spaces related to local history and folklore of Kars region with younger generations, preserve cultural knowledge

**Background Story:**

Ayşe taught history in Kars for 40 years before retiring. She has extensive knowledge of local history, Armenian-Turkish cultural heritage, and regional folklore. Five years ago, she was diagnosed with macular degeneration and can no longer read printed books or see fine details on screens. Her grandson introduced her to text-to-speech on her tablet, which opened a new world for her. Now she wants to use Connect The Dots to browse spaces connecting historical events, cultural traditions, and important figures from Kars region. She's passionate about preserving this knowledge but needs strong audio support to navigate digital platforms independently.

---

## User Story 1: Ayşe Enables, Configures, and Uses TTS

**As** Ayşe, a retired history teacher with severe vision loss

**I want to** easily enable and configure text-to-speech, then use it to explore and contribute to discussions

**So that** I can independently join discussions on Kars regional history without relying on others to read content to me

### Ayşe's Journey

Ayşe's grandson Mehmet helps her register for Connect The Dots. After login, she navigates to Settings. In the Accessibility section, she finds the TTS toggle and enables it. 

Now she's ready to explore. She navigates to a space called “Historic Events at Kars during Seljuk Empire era”. When she taps on a node labeled "Ancient City of Ani", TTS reads: "Node: Ancient City of Ani. Armenian capital in 10th century. 5 connections." 

She taps to hear connections: "This node connects to: Seljuk Empire via 'conquered'; Silk Road via 'located on'...")

Ayşe is delighted! She can understand the historical connections without seeing the graph. She adds her own comment on discussion about local folklore related to Ani. She feels happier as she can contribute her knowledge digitally and independently.

### TTS Features

**Enabling & Configuration:**

- TTS option clearly labeled and announced by screen readers
- Single-action toggle to enable TTS
- Audio confirmation when enabled
- Settings persist across sessions

**Content Reading:**

- TTS reads node titles, descriptions, and tags
- TTS announces number of connections
- TTS reads all edge relationships
- TTS reads discussion threads
- TTS reads space information (title, description)

**User Experience:**

- Large, high-contrast UI elements for remaining peripheral vision
- Compatible with Android accessibility features
- Responds to both touch and keyboard input
- Clear audio feedback for actions

The flow chart for the Text-to-Speech (TTS) functionality
<img width="1129" height="1215" alt="mermaid-diagram-2025-10-05-115912" src="https://github.com/user-attachments/assets/10c5135f-3de2-4039-9a89-757f8e8f23ab" />


# 2 - Color Blind Accessibility User Story

## User Persona: Jennifer Martinez

**Age:** 28

**Profession:** UX Designer

**Location:** Los Angeles, California

**Condition:** Deuteranomaly (red-green color blindness in moderate level)

**Tech Experience:** Expert, works with design tools daily, advocates for accessibility

Goals: Want to join discussions and contribute to graphs that interests her

**Background Story:**

Jennifer is a UX designer at a tech startup in LA. She was diagnosed with deuteranomaly as a child. Throughout her career, she's encountered countless interfaces that rely solely on color to convey information such as red/green status indicators, color-coded categories, and graphs that are impossible for her to read. This has made her passionate about accessible design.

When she starts using Connect The Dots, she's immediately concerned when she sees the default color scheme uses variants that isn’t distinguishable by color blind people to indicate different types of nodes and connections. She knows from experience that she'll struggle to distinguish between important elements if the platform relies on these colors.

---

## User Story: Jennifer Enables Color Blind Mode

**As** Jennifer, a UX designer with red-green color blindness

**I want to** enable a color blind friendly theme from the settings

**So that** I can easily distinguish between nodes, edges, and UI elements without confusion

### Jennifer's Journey

Jennifer creates an account and joins a space called "Design System Trends in 2025". She immediately notices that node categories are not easy to distinguish.

The problem? Most of the colors look almost identical to her, a muddy brownish color. This is frustrating because understanding component hierarchy is crucial for her work.

She finds "Color Blind Theme" with a simple toggle switch. She turns it on, and instantly the entire interface updates to a color scheme she can distinguish clearly.

The system saves her preference automatically and persists across sessions.

Jennifer can finally see the graph structure clearly and contribute to her team's knowledge base without constantly asking colleagues "What color is this?"

### Acceptance Criteria

**Settings Toggle:**

- Web page has "Color Blind Theme" toggle switch
- Toggle can be turned on/off with single click/tap
- Preference is saved to user profile automatically
- Persists across sessions

**Theme Changes:**

- Color scheme applies immediately when enabled
- Uses colors easily distinguishable for color blind users (avoids red/green combinations)
- Updates all visual elements: nodes, edges, UI components, tags
- High contrast ratios meet WCAG AA standards
- Works on both web and Android platforms

The flow chart for the proposed color blind functionality
<img width="853" height="1311" alt="mermaid-diagram-2025-10-05-115720" src="https://github.com/user-attachments/assets/b86c2441-ab14-46b8-918d-e506f424f7a7" />

