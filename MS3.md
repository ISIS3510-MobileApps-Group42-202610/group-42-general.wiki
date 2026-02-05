# Micro Sprint 3 – Defining a Solution: Problem, Solution, Empathy Maps, and Personas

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


## 3. Solution Description

### 3.1 Solution Overview: UniMarket
**UniMarket** is a campus-exclusive marketplace for buying and selling academic materials (textbooks, lab coats, calculators, lab equipment). It solves the trust and coordination problems of informal channels by providing a verified, structured platform.

### 3.2 Core Features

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


### 3.3 Value Proposition
"For Uniandes students who need affordable academic materials each semester, UniMarket provides a trusted, campus-exclusive marketplace that saves money, reduces waste, and eliminates the frustration of informal resale channels."

---

Individual Contribution: Esteban Hernández
My Interview Analysis & Empathy Map

Interview Conducted: David Zapata (University Student)
Problem Area: Used Clothes and Reuse within University Community
Date: January 30, 2026
Audio/Video Evidence: SharePoint Link - David Zapata Interview

Key Insights from My Interview

Annual Donation with Social Purpose: Donates once a year specifically to help people in need.

Digital Solution Expectations: Prefers a TikTok-like, simple, fast, free interface with minimal text.

Strategic Location Preference: Suggests ML Building 5th floor as exchange point due to visibility and traffic.

Pragmatic Consumption: Buys clothes every 1–2 months with intentionality, not impulsively.

App as Awareness Tool: Sees a campus app as a mechanism to boost student awareness, not only for transactions.

Empathy Map: “The Conscious Donor”
Based on David Zapata Interview
WHO IS THE USER?

David, 21-year-old Social Sciences student who donates clothes annually to help people in need and believes in direct social impact through simple actions.

THINKS & FEELS
Thinks

“My old clothes could really help someone who needs them more than I do.”

“The donation process should be simpler and more visible on campus.”

Feels

Purposeful when donating.

Frustrated by complicated processes.

Socially responsible and eager to create tangible impact.

SEES

Clothes accumulating in his closet each semester.

Lack of clear donation points on campus.

Peers discarding wearable items.

Highly successful, simple digital platforms (e.g., TikTok).

HEARS

Stories about people in need through news and social media.

Friends complaining about not knowing where to donate.

Sustainability initiatives with limited execution.

Praise for efficient digital apps.

DOES

Donates clothes annually with intentional planning.

Researches options but finds them inconvenient.

Shops intentionally every 1–2 months.

Advocates for sustainable practices.

Prefers quick, visual digital interactions.

PAINS

No convenient donation infrastructure on campus.

Transport to off-campus donation sites is time-consuming.

Uncertainty about donation destination.

Overly complex apps.

GAINS

Strong sense of social contribution.

Simple process with visible impact.

Community recognition.

Pleasant, efficient digital experience.

Persona Developed from My Research
PERSONA: “THE CONSCIOUS DONOR” – CARLOS MÉNDEZ

Avatar: https://link-to-avatar-image-here/

DEMOGRAPHICS

Age: 22

Program: Social Sciences / Humanities

Year: 3rd year

Background: Middle-class urban family

Residence: Off-campus apartment

Academic Status: Good standing, active in campus activities

GOALS

Reduce environmental footprint through practical actions.

Support community through direct contributions.

Turn donation into a habitual routine.

Inspire peers to join sustainability efforts.

See immediate results from his actions.

NEEDS & EXPECTATIONS

Visible, convenient donation points in everyday routes.

Transparent process showing where items go.

Under 10-minute total donation workflow.

Feedback or recognition for contributions.

Simple, visual-first digital interface.

DESIRES & MOTIVATIONS

Generate concrete impact in the university community.

Be perceived as a sustainability leader.

Merge digital comfort with real-world good.

Strengthen sustainable campus culture.

Experience immediate gratification.

PAIN POINTS

No on-campus infrastructure.

Difficult to find legitimate external donation options.

Uncertainty about actual impact.

No feedback loop.

Apps with unnecessary friction.

TECHNICAL ABILITY

Comfort Level: High; digital native.

Interface Preference: Minimalist, intuitive, visual-first.

Social Media: Active on Instagram and TikTok.

App Behavior: Avoids time-consuming sign-ups.

Learning Style: Visual learner.

DEVICES

Primary: Smartphone (Android, ~4+ hours/day)

Secondary: Laptop

Tertiary: Tablet

Wearables: Smartwatch

ENVIRONMENT

Campus Presence: 4–5 days/week (9am–6pm)

Preferred Locations: ML Building, Library, Cafeteria

Social Context: Active in student groups, influential among peers

Values: Sustainability, community support, efficiency, transparency

Behavior Pattern: Responds positively to gamification and social proof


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
