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

##  Individual Contribution: Esteban Hernández
### Interview Analysis & Empathy Map

Interview Conducted: David Zapata (University Student)
Problem Area: Used Clothes and Reuse within University Community
Date: January 30, 2026


### Key Insights from My Interview

### Annual Donation with Social Purpose:
     David dona ropa una vez al año con intención de ayudar.

### Digital Solution Expectations:
     Quiere una interfaz tipo TikTok: rápida, gratuita, poco texto.

### Strategic Location Preference:
     Piso 5 del ML.

### Pragmatic Consumption:
     Compra ropa cada 1–2 meses.

### App as Awareness Tool:
     La ve como herramienta de consciencia colectiva.


## Empathy Map: The Conscious Donor
### Based on David Zapata Interview
### WHO IS THE USER?

### LINK: 
https://app.mural.co/t/estebanterms4560/m/estebanterms4560/1770300264272/facf1cc50548758dab72e9fcac7e820b767f2138?sender=u08d175c5cbed5e66dda49873



David, 21 años, Ciencias Sociales, donante anual.

### THINKS & FEELS

### Thinks:

   - “Mi ropa usada podría ayudar a alguien.”

   - “La donación debería ser simple y visible.”

### Feels:

   - Propósito al donar.

   - Frustración por procesos complejos.

   - Responsabilidad social.


### SEES

   - Ropa acumulada.

   - Falta de puntos de donación.

   - Desperdicio de ropa útil.

   - Interfaz simple como TikTok.

### HEARS

   - Noticias sobre necesidad.

   - Amigos sin saber dónde donar.

   - Iniciativas sostenibles sin acción.

   - Elogios a experiencias simples.

### DOES

   - Dona anualmente.

   - Investiga pero se le complica.

   - Compra cada 1–2 meses.

   - Promueve sostenibilidad.

   - Prefiere interacción visual.

### PAINS

   - No hay infraestructura en campus.

   - Llevar ropa toma tiempo.

   - No sabe a dónde va la donación.

   - Apps complejas.

### GAINS

   - Contribución social.

   - Proceso claro y simple.

   - Reconocimiento comunitario.

   - Experiencia digital buena.



## Persona Developed from My Research
### Persona: THE CONSCIOUS DONOR – CARLOS MÉNDEZ

### LINK: 


### DEMOGRAPHICS

   - Age: 22

   - Program: Social Sciences / Humanities

   - Year: 3rd year

   - Background: Middle-class

   - Residence: Off-campus

   - Academic Status: Good standing

### GOALS

   - Reducir huella ambiental.

   - Apoyar comunidad.

   - Simplificar donación.

   - Inspirar pares.

   - Ver impacto inmediato.

### NEEDS & EXPECTATIONS

   - Puntos visibles.

   - Transparencia.

   - Proceso <10 minutos.

   - Reconocimiento.

   - Interfaz simple.

### DESIRES & MOTIVATIONS

   - Impacto social.

   - Reconocimiento.

   - Comodidad digital.

   - Campus sostenible.

   - Gratificación inmediata.

### PAIN POINTS

   - Falta de puntos.

   - Investigación lenta.

   - Dudas sobre destino.

   - Sin retroalimentación.

   - Apps difíciles.

### TECHNICAL ABILITY

   - Comfort Level: Alto

   - Interface Preference: Minimalista

   - Social Media: Instagram, TikTok

   - Behavior: Evita registros largos

   - Learning Style: Visual

### DEVICES

   - Primary: Smartphone

   - Secondary: Laptop

   - Tertiary: Tablet

   - Wearables: Smartwatch

### ENVIRONMENT

   - Campus 4–5 días/semana

   - ML, Biblioteca, Cafetería

   - 2 grupos estudiantiles

   - Valores: sostenibilidad

   - Responde a gamificación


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
