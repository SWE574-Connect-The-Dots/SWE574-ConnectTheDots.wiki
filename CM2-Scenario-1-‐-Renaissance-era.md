# Presentation Script: The Renaissance Rivalry
*A narrative-driven demonstration of ConnectTheDots*

## 🎭 The Cast (User Personas)
1.  **Sophie (Presenter/Admin):** The expert historian and space moderator. (Uses Web & Backoffice) username: sophie, password: 12345
2.  **Howl (Collaborator):** An enthusiastic student asking questions via comments. (Uses Web) username: howl, password: 12345
3.  **Sam (Traveler):** A user currently visiting Rome. (Uses Mobile) username: travel_sam, password: 12345

---

## 🏛️ Phase 1: The Pre-Populated Space (20 Nodes)
*Essential Setup: Create these 20 nodes before the presentation starts to ensure a clean, understandable graph.*

### A. The Three Masters & Their Teachers (5 Nodes)
| Entity Name | Wikidata ID | Type | Key Properties to Set |
|-------------|-------------|------|-----------------------|
| **Leonardo da Vinci** | Q762 | Person | `P106` (Occup): Painter, `P569`: 1452 |
| **Michelangelo** | Q5592 | Person | `P106`: Sculptor, `P569`: 1475 |
| **Raphael** | Q5597 | Person | `P106`: Painter, `P569`: 1483 |
| **Andrea del Verrocchio** | Q183459 | Person | `P106`: Sculptor (Teacher of Leo) |
| **Perugino** | Q5568 | Person | `P106`: Painter (Teacher of Raphael) |

### B. The Patrons (3 Nodes)
| Entity Name | Wikidata ID | Type | Key Properties to Set |
|-------------|-------------|------|-----------------------|
| **Pope Julius II** | Q83155 | Person | `P39`: Pope, `P570`: 1513 |
| **Lorenzo de' Medici** | Q191589 | Person | `P106`: Politician, Patron |
| **Medici Family** | Q193582 | Family | `P276` (Location): Florence |

### C. The Masterpieces (7 Nodes)
| Entity Name | Wikidata ID | Type | Key Properties to Set |
|-------------|-------------|------|-----------------------|
| **Mona Lisa** | Q12418 | Artwork | `P571`: 1503, `P276`: Louvre |
| **The Last Supper** | Q8003 | Artwork | `P571`: 1495 |
| **David** | Q41570 | Sculpture | `P571`: 1501, `P276`: Galleria dell'Accademia |
| **Sistine Chapel Ceiling**| Q5593 | Artwork | `P571`: 1508, `P276`: Sistine Chapel |
| **The School of Athens** | Q43444 | Fresco | `P571`: 1509, `P276`: Apostolic Palace |
| **The Creation of Adam** | Q544965 | Fresco | `P170`: Michelangelo |
| **Sistine Madonna** | Q208656 | Painting | `P170`: Raphael |

### D. Locations & Concepts (5 Nodes)
| Entity Name | Wikidata ID | Type | Key Properties to Set |
|-------------|-------------|------|-----------------------|
| **Florence** | Q2044 | City | `P625`: 43.76, 11.25 |
| **Rome** | Q220 | City | `P625`: 41.90, 12.49 |
| **Vatican City** | Q237 | City | `P625`: 41.90, 12.45 |
| **High Renaissance** | Q1474884 | Mvmt | `P580`: 1490, `P582`: 1527 |
| **Alien Technology** | N/A | Spam | (Create manually for reporting) |

### E. Pre-Set Connections (Full Connectivity Map)
*Every node must be connected to avoid "orphan" nodes.*

**1. Connecting the Masters:**
*   **Leonardo da Vinci** → `student of` → **Andrea del Verrocchio**
*   **Raphael** → `student of` → **Perugino**
*   **Leonardo da Vinci** → `rival of` → **Michelangelo**
*   **Michelangelo** → `rival of` → **Raphael**
*   **Leonardo da Vinci** → `influenced` → **Raphael**

**2. Connecting Patrons to Artists:**
*   **Lorenzo de' Medici** → `patron of` → **Michelangelo**
*   **Lorenzo de' Medici** → `patron of` → **Leonardo da Vinci**
*   **Lorenzo de' Medici** → `patron of` → **Andrea del Verrocchio**
*   **Pope Julius II** → `patron of` → **Michelangelo**
*   **Pope Julius II** → `patron of` → **Raphael**

**3. Connecting Context (Families, Locations, Movements):**
*   **Lorenzo de' Medici** → `member of` → **Medici Family**
*   **Medici Family** → `located in` → **Florence**
*   **Vatican City** → `located in` → **Rome**
*   **Leonardo, Michelangelo, Raphael** → `part of` → **High Renaissance**

**4. Connecting Masterpieces:**
*   **Mona Lisa** → `created by` → **Leonardo da Vinci**
*   **The Last Supper** → `created by` → **Leonardo da Vinci**
*   **David** → `created by` → **Michelangelo**
*   **David** → `symbol of` → **Florence**
*   **Sistine Chapel Ceiling** → `commissioned by` → **Pope Julius II**
*   **Sistine Chapel Ceiling** → `location` → **Vatican City**
*   **The School of Athens** → `commissioned by` → **Pope Julius II**
*   **The School of Athens** → `location` → **Vatican City**
*   **The Creation of Adam** → `part of` → **Sistine Chapel Ceiling**
*   **Sistine Madonna** → `created by` → **Raphael**

---

## 🎬 Scene-by-Scene Script

### 1. Discovery (Web)
*   **Context:** Sophie starts on the Home Page.
*   **Visual:** Global Map shows the "High Renaissance" cluster in Italy.
*   **Action:** Activity Stream shows "Alien Technology" added by user 'Troll'.
*   **Dialogue:** "I can see a suspicious addition in the Global Stream."
*   **Transition:** Click on Space to investigate.

### 2. The Investigation (Web)
*   **Space Stream:** Sophie clicks **Activity Stream** tab inside the space.
    *   *Observation:* Confirms 'Troll' added the node 5 minutes ago.
*   **Visual Graph:** Locate **"Alien Technology"** node.
    *   *Edge Check:* Sophie hovers over the edge between **Leonardo** and **Michelangelo**.
    *   *Dialogue:* "You can see the 'rival of' relationship clearly defined here."
*   **Action:** **Report** node -> "Spam".
*   **Discussion:** Open Discussion tab.
    *   *Alex's Comment:* "Raphael and Michelangelo worked in the Vatican at the same time (1508). Who managed the construction?"
    *   *Sophie's Action:* Upvote & Reply: "It was Donato Bramante. Let's verify he's missing."

### 3. Collaborative Building (Web - Live Adds 4 Nodes)
*   **Search:** Sophie types "Bramante" in the space search bar.
    *   *Result:* "No nodes found."
*   **Narrative:** Adding the missing Architect and technical context.

| Node to Add | ID | Why Add? | Edge to Create |
|-------------|----|----------|----------------|
| **Donato Bramante** | Q7793 | The Link | → **Raphael** (`relative`/`mentor`) |
| **St. Peter's Basilica** | Q12504 | The Project | **Bramante** → `architect of` → **St. Peter's**<br>**Julius II** → `commissioned` → **St. Peter's** |
| **Fresco** | Q134194 | Technique | **School of Athens** → `uses technique` → **Fresco**<br>**Sistine Ceiling** → `uses technique` → **Fresco** |
| **Sfumato** | Q207308 | Technique | **Mona Lisa** → `uses technique` → **Sfumato**<br>**Leonardo** → `invented` → **Sfumato** |

*   **Space Analytics:** Sophie clicks **Analytics** tab.
    *   *Observation:* "Total Nodes count has increased by 4."

### 4. Backoffice (Admin)
*   **Action:** Go to Admin Panel.
*   **Task:** Archive "Alien Technology".
*   **Visual:** Show Analytics (graph health).

### 5. Mobile Field Trip (Mobile - Live Adds 3 Nodes)
*   **Narrative:** Sam is at the Vatican.
*   **Action:** Sam taps **"Profile"** to check badges.
*   **Action:** "Add Node at My Location".

| Node to Add | ID | Why Add? | Edge to Create |
|-------------|----|----------|----------------|
| **Cortile del Belvedere** | Q1132626 | Location Add | **Bramante** → `architect of` → **Cortile** |
| **The Transfiguration** | Q182823 | Last work | **Raphael** → `created` → **Transfiguration** |
| **Pope Leo X** | Q49237 | New Patron | → **Raphael** (`patron of`)<br>→ **Medici Family** (`member of`) |

### 6. Closing Graph State (~27 Nodes)
The final graph is clean and story-driven:
1.  **Florence Cluster:** Medici, David, Early Leonardo/Verrocchio.
2.  **Vatican Cluster:** Popes, Bramante, St. Peter's, Sistine Chapel, School of Athens.
3.  **The Techniques:** Fresco and Sfumato bridging the artworks.

---

## 🛠️ Verification Checklist
*   [ ] **Wikidata IDs:** Verified (Q7793 Bramante, Q12504 St. Peter's).
*   [ ] **Bad Data:** Create "Alien Technology" node manually before start.
*   [ ] **Mobile Permissions:** Ensure location permission is allowed for the app.
