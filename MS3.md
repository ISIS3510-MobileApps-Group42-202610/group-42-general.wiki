# Micro Sprint 3 – Defining a Solution: Problem, Solution, Empathy Maps, and Personas

[1. Brainstorming Process](MS3-Brainstorming)

## 1. Brainstorming Process

### 1.1 Brainstorming Session Overview
**Date:** January 28, 2026  
**Participants:** All 6 team members  
**Techniques Used:** Silent Brainwriting + Dot Voting + Feasibility vs Impact Matrix

### 1.2 Process Description
1. **Silent Brainwriting (15 min):** Each team member generated 3 ideas per problem (4 problems × 3 ideas = 12 ideas per person).
2. **Idea Sharing & Clustering (20 min):** All ideas were placed on a digital Miro board and grouped by similarity using color-coded sticky notes.
3. **Feasibility vs Impact Analysis (25 min):** Each idea was evaluated based on:
   - **Technical Feasibility:** Can we build it in 3 sprints with Android/Kotlin?
   - **User Impact:** Does it solve a validated pain point from interviews?
   - **Resource Requirements:** Do we need external coordination (vendors, university)?
4. **Final Selection:** Based on voting results and feasibility analysis.

### 1.3 Brainstorming Evidence

**Key Ideas Generated:**
| Problem Area | Top Ideas | Votes | Feasibility Score |
|--------------|-----------|-------|-------------------|
| Food Waste | Surplus food app with QR pickup | 4 | Medium |
| Academic Marketplace | Course-based textbook exchange | 9 | High |
| Used Clothes | Campus clothing swap with ML-5 hub | 7 | High |
| Student Brigade | One-tap emergency reporting | 6 | Medium |

### 1.4 Divergence & Convergence Strategies
- **Divergence Phase:** Used "Yes, and..." technique to build on ideas without criticism.
- **Convergence Phase:** Applied "How Might We" questions to refine ideas:
  - "How might we ensure trust between strangers exchanging items?"
  - "How might we make the app work offline?"
  - "How might we incentivize user participation?"

---



## 2. Problem Description and Decision Process

### 2.1 Problem Analysis
After analyzing all 4 problems through interviews and Design Thinking methods, we identified the following key insights:


**Problem 2 – University Marketplace for Academic Materials** emerged as the most promising for several reasons:

1. **Highest Validation:** All 6 interviews revealed consistent pain points:
   - Students waste money buying new materials each semester
   - Existing solutions (WhatsApp/Facebook) are unreliable
   - Trust deficit in peer-to-peer transactions


2. **Technical Feasibility:** Can be built entirely with student-to-student interaction, no external vendor coordination needed.

3. **Clear Value Proposition:** Direct cost savings for students + environmental benefit.

4. **Alignment with Course Goals:** Perfect for demonstrating:
   - Offline-first design (listings available without internet)
   - Native Android development (Kotlin, Room database)
   - Architecture patterns (MVVM, Repository)

### 2.2 Decision Process
We used a **Weighted Decision Matrix** to objectively select the problem:

| Criteria | Weight | Food Waste | Academic Marketplace | Used Clothes | Student Brigade |
|----------|--------|------------|---------------------|--------------|-----------------|
| User Pain (Interviews) | 30% | 7 | 10 | 8 | 9 |
| Technical Feasibility | 25% | 5 | 10 | 8 | 6 |
| Development Time | 20% | 4 | 9 | 7 | 5 |
| Course Alignment | 15% | 6 | 10 | 8 | 7 |
| Team Passion | 10% | 6 | 9 | 8 | 7 |
| **Total Score** | **100%** | **5.65** | **9.85** | **7.80** | **7.05** |

**Academic Marketplace scored highest (9.85/10)** and was selected as our semester project.

---
## Empathy Maps
##  Individual Contribution: Esteban Hernández
### Interview Analysis & Empathy Map

Interview Conducted: David Zapata (University Student)
Problem Area: Used Clothes and Reuse within University Community
Date: January 30, 2026

#### Key Insights from My Interview:
1. **Annual Donation with Social Purpose:** David donates clothes once a year with clear altruistic intent to assist people in need.
2. **Digital Solution Expectations:** Explicitly requested a "TikTok-like" interface—simple, fast, free, and minimal text.
3. **Strategic Location Preference:** Proposed ML Building 5th floor as the ideal exchange point due to high visibility and traffic.
4. **Pragmatic Consumption Pattern:** Buys new clothes every 1–2 months based on specific needs, suggesting intentional rather than impulsive shopping.
5. **App as Community Awareness Tool:** Views a campus app not just as a transactional platform but as a means to increase collective student awareness about sustainable consumption.

## Empathy Map: The Conscious Donor
### Based on David Zapata Interview
#### WHO IS THE USER?
David, 21-year-old Social Sciences student who donates clothes annually to help people in need. Believes in direct social impact through simple, tangible actions.

### LINK: 
https://app.mural.co/t/estebanterms4560/m/estebanterms4560/1770300264272/facf1cc50548758dab72e9fcac7e820b767f2138?sender=u08d175c5cbed5e66dda49873
<img width="531" height="742" alt="image" src="https://github.com/user-attachments/assets/69dc9dc9-56bc-40d2-9a92-f2d2cbcd5765" />

#### THINKS & FEELS:
- **Thinks:** "My old clothes could really help someone who needs them more than I do."
- **Thinks:** "The donation process should be simpler and more visible on campus."
- **Feels:** Purposeful and socially responsible when donating.
- **Feels:** Frustrated when donation processes are unnecessarily complicated.

#### SEES:
- Clothes accumulating in his closet each semester without convenient disposal options.
- Lack of clear, visible donation points on campus.
- Peers discarding wearable items instead of donating them.
- Successful digital platforms (like TikTok) with simple, engaging interfaces.

#### HEARS:
- News and social media stories about people in need.
- Friends complaining about "not knowing where to donate things."
- University announcements about sustainability initiatives with little visible action.
- Praise for digital experiences that are fast, intuitive, and visually engaging.

#### DOES:
- Plans and executes clothing donations once per year (intentional, not impulsive).
- Researches donation options but often finds them inconvenient or time-consuming.
- Shops for new clothes intentionally every 1–2 months based on specific needs.
- Advocates for sustainable practices within his social circle.
- Prefers digital interactions that are quick, visual, and require minimal reading.

#### PAINS:
- No convenient on-campus donation infrastructure.
- Significant time investment required to transport items to off-campus locations.
- Uncertainty about where donations actually go and who benefits.
- Overly complex digital platforms with excessive text and complicated navigation.

#### GAINS:
- Strong sense of social contribution and personal purpose.
- Simplified donation process with transparent impact tracking.
- Community recognition for sustainable behavior.
- Efficient, enjoyable digital experiences that respect his time.


## Persona Esteban Hernandez
### Persona: THE CONSCIOUS DONOR – CARLOS MÉNDEZ

### LINK: 
https://preview--share-the-campus.lovable.app/
<img width="857" height="894" alt="image" src="https://github.com/user-attachments/assets/9ef76af9-7e3c-4645-a4b4-340a96dd4ccc" />


### DEMOGRAPHICS
   - Age: 22
   - Program: Social Sciences / Humanities
   - Year: 3rd year
   - Background: Middle-class
   - Residence: Off-campus
   - Academic Status: Good standing

#### GOALS:
- Reduce personal environmental footprint through actionable, measurable steps.
- Support the local community through direct, tangible contributions.
- Simplify the donation process to make sustainable behavior habitual rather than exceptional.
- Inspire peers to participate in campus sustainability initiatives.
- Experience immediate, visible results from socially conscious actions.

#### NEEDS & EXPECTATIONS:
- Visible, convenient donation points integrated into daily campus routes.
- Complete transparency about where donations go and who benefits.
- Minimal time investment—any process should take under 10 minutes.
- Social recognition or feedback mechanism for contributions.
- Digital interfaces as simple and engaging as preferred social media apps.

#### DESIRES & MOTIVATIONS:
- Create tangible social impact within his immediate university community.
- Be recognized as a sustainability leader among his social circle.
- Combine digital convenience with real-world positive action.
- Actively participate in building a more sustainable campus culture.
- Experience immediate gratification from doing good.

#### PAIN POINTS:
- Complete absence of clear on-campus donation infrastructure.
- Time-consuming research required to find legitimate off-campus options.
- Uncertainty about donation destinations and actual social impact.
- Lack of immediate feedback or recognition in current donation processes.
- Overly complex digital platforms that require significant cognitive effort.

#### TECHNICAL ABILITY:
- **Comfort Level:** High—digital native completely comfortable with mobile technology.
- **Interface Preference:** Minimalist, intuitive, visual-first interfaces.
- **Social Media Usage:** Active on Instagram and TikTok (strong preference for short-form content).
- **App Behavior:** Immediately skeptical of apps requiring lengthy sign-ups or complex navigation.
- **Learning Style:** Visual learner who prefers demonstrations over written instructions.

#### DEVICES:
- **Primary:** Smartphone (Android, uses daily for 4+ hours).
- **Secondary:** Laptop for academic work and research.
- **Tertiary:** Tablet for media consumption and entertainment.
- **Wearables:** Smartwatch for notifications and health tracking.

#### ENVIRONMENT:
- **Campus Presence:** 4-5 days per week, primarily between 9am-6pm.
- **Preferred Locations:** ML Building (social hub), Main Library, Central Cafeteria.
- **Social Context:** Active in 2 student groups, influential within his immediate friend circle.
- **Core Values:** Sustainability, community support, efficiency, transparency.
- **Behavior Patterns:** Responds positively to gamification and social proof elements.

## Empathy Map - Natalia Lopez


**Interviewer:** Adrian Velasquez

[Link to the Empathy Map](https://app.mural.co/t/adrian6476/m/adrian6476/1770320657519/7395dc670fb5e03b860f34e0190f71c94077e0a8?sender=u10f8cc65c983d1273a8c3276)

### Pains and Gains

**Pains:**
- Being ignored after hanging out
- Fear of wasting time waiting for responses
- Lack of reliability or commitment from others
- Emotional discomfort around initiating or following up
- No clear signal of whether a transaction will happen

**Gains:**
- Saves money by buying used materials
- Recovers money by selling items she no longer needs
- Proof that the system can work (she has sold some items in the past)
- Growing confidence with each completed transaction
- Desire for smoother, more reliable exchanges


## Empathy Map – Danna Lowenstein

**Interviewer:** Juan Sebastián Sánchez

[Link to the Empathy Map](https://app.mural.co/t/empathymap7942/m/empathymap7942/1770336923973/c7439c2d87cb0550103722dbd14280a9466299a4)

### Pains and Gains
**Pains:**
- Wasting time waiting for replies that arrive late or never arrive  
- Stress when academic deadlines are close and she can’t get what she needs  
- Distrust toward sellers who seem unreliable  
- Frustration from having to search across multiple WhatsApp groups  
- Confusion caused by repeated listings with unclear status  
- Discomfort with negotiating prices or maintaining long conversations  

**Gains:**
- Quickly obtains academic supplies when transactions go smoothly  
- Saves money by purchasing used items  
- Feeling of relief when exchanges are fast and straightforward  
- Increased confidence when dealing with sellers who respond quickly  
- Preference for face-to-face exchanges on campus for added security  
- Motivation to find a centralized platform that everyone uses  

### Empathy Map – First-Year Student (Marketplace)

**Interviewer:** Luis Sebastián Contreras Díaz

**Empathy Map Link (Mural):**
[Empathy map](https://app.mural.co/t/moviles6274/m/moviles6274/1770259791419/db232952955817c7795c9ee8ac46ed8bb86634be?sender=uec688d07b455055dbba25619)

**Empathy Map Image:**  


<img width="600" alt="Empathy Map First Year" src="https://github.com/user-attachments/assets/2779e49c-f23a-4973-bbcf-92c32ef48db1" />


**User Profile:**  
- Name: Laura Gómez  
- Age: 18  
- Role: First-year undergraduate student  
- University: Universidad de los Andes  

#### THINKS
- “I don’t want to make a mistake in my first semester.”
- “Everyone else seems to know how this works.”
- “What if I get scammed?”
- “I need this material fast or I’ll fall behind.”
- “Buying new feels safer, but it’s too expensive.”

#### SEES
- WhatsApp groups full of messages and noise.
- Instagram posts with missing or unclear information.
- Older students navigating resale confidently.
- High prices in official bookstores.
- Classmates already having materials.

#### FEELS
- Anxiety about starting university.
- Overwhelmed by information overload.
- Insecure contacting unknown sellers.
- Pressure due to deadlines.
- Relief when receiving clear guidance.

#### DOES
- Joins multiple WhatsApp and Facebook groups.
- Asks classmates where to buy materials.
- Sends messages but hesitates to follow up.
- Waits long periods for responses.
- Ends up buying new materials due to urgency.

#### PAINS
- Academic materials are expensive when bought new.
- Informal channels are disorganized.
- Difficulty trusting unknown sellers.
- Fear of buying the wrong edition.
- Coordination takes too much time.
- No official university-endorsed marketplace.

#### GAINS
- Saves money when exchanges work well.
- Gains confidence after successful transactions.
- Values centralized, trusted platforms.
---
## Persona Profiles:
### Persona Profile – First-Year Student (Marketplace)
By: Luis Sebastián Contreras Diaz.
**Persona Diagram (draw.io):**  
https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&layers=1&nav=1&dark=auto#G1qTJf2_NLbfphaxTCsWsD2TkBi9PDHtf0

**Persona Image:**  
<img width="600" alt="Persona_ First-Year Student drawio" src="https://github.com/user-attachments/assets/cb3451d7-ecb2-480c-be0e-630de81601be" />


**Name:** Laura Gómez  
**Age:** 18  
**Gender:** Female  
**Role:** First-year undergraduate student  
**University:** Universidad de los Andes  

---

### Persona Goals  


- **Goal 1**  
Get mandatory academic materials on time and at an affordable price.

- **Goal 2**  
Adapt smoothly to university life without unnecessary stress or confusion.

---

### Needs & Expectations

**From Goal 1**
- Find required textbooks, calculators, lab coats, and materials quickly.
- Access affordable alternatives to buying new materials.
- Trust that materials are correct and approved for her courses.

**From Goal 2**
- Feel guided and supported as a new student.
- Avoid wasting time with unreliable systems.
- Use simple, intuitive, beginner-friendly tools.

---

### Desires & Motivations
- Save money and avoid unnecessary expenses.
- Feel independent managing academic responsibilities.
- Avoid feeling lost compared to older students.
- Feel confident making smart academic decisions.

---

### Why?
- Facing many changes at once (new environment, responsibilities, demands).
- Lacks experience with informal resale systems.
- Wants to avoid mistakes that affect performance.
- Values clarity and certainty over risk.

---

### Pain Points
- High cost of new academic materials.
- Disorganized WhatsApp and Facebook groups.
- Difficulty trusting unknown sellers.
- Fear of wrong editions or incorrect materials.
- Time-consuming coordination.
- No official, university-endorsed marketplace.

---

### Environment

**Social**
- Mostly interacts with first-year students.
- Relies on classmates and orientation groups.
- Limited access to senior student networks.

**Physical**
- Campus classrooms, library, study areas.
- Lives at home or in shared student housing.

---

### Technical Ability
- Comfortable using mobile apps.
- Familiar with Instagram, WhatsApp, TikTok.
- Expects fast and simple interfaces.
- Low tolerance for complex workflows.

---

### Devices
- Smartphone (primary).
- Laptop for academic work.

---

### Contribution Summary
- Developed the First-Year Student empathy map.
- Synthesized interview insights into actionable design inputs.
- Aligned persona needs with UniMarket features.

---

## Persona Profile – Marketplace Student (Early Childhood Education)

**By:** Sebastian Martinez

[Link to Persona](https://app.mural.co/t/moviles5998/m/moviles5998/1770355317230/7c7ce8075c98f6c678a3f82bb8d713027fa92b74)

---


![Persona_page-0001](https://github.com/user-attachments/assets/98370f98-366f-4fa8-bb9e-3fb5c832ec10)

### Persona Overview
Camila Vélez is an undergraduate student in **Early Childhood Education** who needs to buy and resell academic materials every semester. She is cost-conscious, values clarity and trust, and prefers simple digital solutions that help her save time and money.

---

### Basic Information
- **Name:** Camila Vélez  
- **Age:** 19  
- **Gender:** Female  
- **Role:** Undergraduate Student  
- **Program:** Licenciatura en Primera Infancia  
- **University:** Universidad de los Andes  
- **Location:** Bogotá, Colombia  
- **Living Situation:** Lives alone  

---

### Persona Goals

**Goal 1**
Easily find required academic materials for her courses.

**Goal 2**
Save money by buying secondhand materials.

---

### Needs & Expectations

**From Goal 1**
- Find textbooks and academic materials quickly.
- Ensure materials are correct and approved for her courses.
- Avoid delays at the beginning of the semester.

**From Goal 2**
- Access affordable alternatives to buying new materials.
- Sell or donate materials after the semester ends.
- Use a reliable and easy-to-use platform.

---

### Desires & Motivations
- Save money and avoid unnecessary expenses.
- Reduce stress related to buying materials.
- Avoid wasting unused books and materials.
- Feel confident when buying or selling to other students.

---

### Why?

**Why does she use a marketplace?**
Academic materials are expensive and usually needed for only one semester. A marketplace helps her save money and access materials faster.

**Why does she want a campus-based solution?**
External platforms feel unsafe and disorganized. A campus-based marketplace feels more trustworthy and easier to use.

---

### Persona Pain Points
- Academic materials are expensive and required urgently.
- Information in WhatsApp or Facebook groups is disorganized.
- Difficult to know if sellers are trustworthy.
- Fear of meeting unknown people off campus.
- Reselling materials feels time-consuming and not worth the effort.

---

### Persona Environment

**Technical Ability**
- Comfortable using mobile apps.
- Prefers simple, clear, and visual interfaces.
- Easily frustrated by cluttered or confusing platforms.

**Devices**
- **Smartphone:** Primary device  
- **Laptop / PC:** Secondary device for academic use  

---

## 5. Solution Description

### 5.1 Solution Overview: UniMarket
**UniMarket** is a campus-exclusive marketplace for buying and selling academic materials (textbooks, lab coats, calculators, lab equipment). It solves the trust and coordination problems of informal channels by providing a verified, structured platform.

### 5.2 Core Features

#### **For Buyers:**
1. **Course-Based Browsing:** Filter listings by specific courses (MATE-1203, QVTM-1101)
2. **Verified Sellers:** All users verified with Uniandes email (@uniandes.edu.co)
3. **Safe Messaging:** In-app chat without sharing personal contact
4. **Campus Pickup Points:** Designated safe exchange locations (ML, SD, W buildings)
5. **Ratings & Reviews:** Build trust through transaction history

#### **For Sellers:**
1. **Easy Listing:** Photo + course + price + description
2. **Profile Management:** View all posted items with edit/delete options
3. **Automatic Reposting:** Option to relist items each semester
4. **Transaction History:** Track all sales and communications

#### **Platform Features:**
1. **Offline-First Design:** Browse listings without internet connection
2. **Push Notifications:** Alerts for new messages, price drops
3. **Search & Filters:** Find specific materials quickly
4. **Safety Badges:** University-backed verification system


### 5.3 Value Proposition
"For Uniandes students who need affordable academic materials each semester, UniMarket provides a trusted, campus-exclusive marketplace that saves money, reduces waste, and eliminates the frustration of informal resale channels."

##  Design Thinking Process Reflection

### Process Stages Applied
1. **Empathize:** Conducted 6 in-depth interviews, created journey maps, analyzed situations
2. **Define:** Synthesized insights into clear problem statements and user pain points
3. **Ideate:** Brainstormed multiple solutions, used creative thinking techniques
4. **Prototype:** Created low-fidelity sketches of key user flows
5. **Test:** Will validate with users in upcoming sprints

###  Key Learnings
- **Interview Insights Are Critical:** Without David's interview about clothing exchange, we wouldn't have understood the importance of physical location strategy
- **Feasibility Matters:** The most innovative ideas (food waste app) failed on practical implementation constraints
- **User Segmentation Is Essential:** Different personas have vastly different needs despite facing the same core problem

### Next Steps 
1. **High-Fidelity Prototypes:** Convert sketches to interactive Figma designs
2. **Technical Architecture:** Define database schema, API endpoints, class structure
3. **Development Setup:** Initialize Android project with proper architecture
4. **User Testing:** Validate personas and empathy maps with additional interviews
5. **Feature Prioritization:** Create product backlog for Sprint development

---



## Team Contribution
- **Esteban Hernández:** Interview 3 (Used Clothes), brainstorming facilitation, persona development
- **Laura Guiza:** 
- **Sebastián Martínez:** 
- **Adrián Velásquez:** 
- **Luis Contreras:** 
- **Juan Sebastián:** 
