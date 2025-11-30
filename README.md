# **The Cost of Living Journey — An Interactive Data Story**
*A scrollytelling + choose-your-own-path experience to help non-technical audiences understand rising living expenses over time*

---

## 1. Overview

This prototype is designed for a civic-tech lab that wants to help the general public make sense of complex economic data. Instead of presenting tables or dense charts, this concept turns **cost-of-living data** into a simple, guided, interactive story.

The goal is not to build a full application, but to demonstrate **how I think**, **how I communicate complex data**, and **how I make product and technical decisions given limited time and resources**.

This exercise took ~3 hours, using synthetic data and lightweight design choices. Brainstormed data with ChatGPT, used Lovable for a quick prototype and discussed with couple of non-technical persons on how they would like to see complex data reports. A lot of them came as less text, interactive explanation and I'm a very visual person too. 

---

## 2. Problem Statement

Research teams often publish detailed economic reports containing dozens of charts, tables, and statistical analyses. While this information is accurate, most people find it overwhelming.

The challenge:

> **Transform part of a cost-of-living dataset into an interactive story that any non-technical person can understand and explore.**

I chose the topic of **monthly household expenses**, focusing on a fictional family and how their budget changed from 2015 → 2025.

---

## 3. Target Audience

- General public  
- Community leaders  
- Students  
- People unfamiliar with economics or data analysis  

**Key design constraint:** Everything must be readable, intuitive, and low-cognitive-load.

---

## 4. The Concept: “The Cost of Living Journey”

A **scrollytelling experience** introduces the user to a fictional family, Ana and Luis, and shows how their essential monthly expenses evolved over 10 years.

Along the way, the user can make small choices that branch the story:

- “What should the family do when rent increases again?”  
- “What happens if childcare costs spike?”  
- “How does the budget change if transportation costs drop?”

This mix of **passive narrative** and **simple interactive decisions** helps non-technical audiences understand complex economic changes without feeling overwhelmed.

---

## 🧩 5. Experience Flow

### **Scene 1 — Introduction**
A simple, warm welcome:

> “Meet Ana and Luis. In 2015, their household earned $3,000/month. They lived comfortably, saving ~25% of their income.”

A small table shows their starting budget.

---

### **Scene 2 — Scrollytelling: What Changed From 2015 → 2025?**

As the user scrolls, each essential category appears with a short explanation:

| Category   | Change | Narrative Explanation |
|-----------|--------|------------------------|
| Rent      | +58%   | “Rent grew much faster than wages.” |
| Groceries | +40%   | “Food inflation hit basic staples hardest.” |
| Childcare | +70%   | “Childcare became one of the biggest household burdens.” |
| Transport | +25%   | “Insurance and fuel rose steadily.” |
| Income    | +18%   | “Salaries didn’t keep pace with essential costs.” |

Each card focuses on one idea to keep cognitive load low.

---

### **Scene 3 — Mini Choose-Your-Own-Adventure**

User is prompted:

> “Next year, expenses increase again. What should Ana & Luis adjust?”

Options:

1. Move to a cheaper apartment  
2. Reduce grocery spending  
3. Switch to public transit  
4. Reduce childcare hours  

Each option leads to a short branch showing the impact on their monthly budget (e.g., updated totals, a one-sentence consequence).

---

### **Scene 4 — Summary**

A plain-language wrap-up:

- Rent grew 3× faster than wages  
- Childcare now absorbs a much larger share of income  
- Savings disappear unless at least one expense is reduced  

The final page avoids charts and focuses on clear, direct language.

---

## 6. Technical Approach (High-Level)

The intention is clarity, not production-level implementation. A prototype could be built using:

### **Frontend Options**
- Simple HTML/CSS + small vanilla JS  
- SvelteKit (excellent for scrollytelling)  
- React + React Spring  
- ObservableHQ notebooks  

### **Scrollytelling Tools (Optional)**
- scrollama.js  
- GSAP ScrollTrigger  
- CSS sticky sections  

### **Branching Logic (Minimal JavaScript)**
```js
function choosePath(option) {
  renderScene(option);
}
```

### **Design Principles**
- One idea per screen  
- Simple visuals (numbers, bars, deltas)  
- Short sentences  
- Large typography  
- Soft transitions  
- No dashboards  
- No technical jargon  

### **AI Usage**
AI tools (ChatGPT, Lovable) were used to:
- Brainstorm concepts  
- Refine narrative text  
- Generate synthetic data  
- Organize the document structure  

---

## 7. Mock Data (Synthetic Dataset)

The full synthetic dataset is available in: [mock_data.json](mock_data.json)

### **Why synthetic data?**
- No real datasets required  
- Easy to adjust  
- Keeps the prototype deterministic  
- Avoids misrepresenting real-world economic trends  

---

## 8. Story Architecture (Flow Diagram)

```
             ┌────────────────────┐
             │  Scene 1: Intro     │
             └─────────┬──────────┘
                       ↓
             ┌────────────────────┐
             │ Scene 2: Scrollytell│
             │ (rent → groceries → │
             │ childcare → income) │
             └─────────┬──────────┘
                       ↓
             ┌────────────────────┐
             │ Scene 3: Choices   │
             │ A | B | C | D      │
             └───────┬─┬─┬────────┘
                 A   B C D
                 ↓   ↓ ↓ ↓
     ┌────────────┐ ┌────────────┐ ┌───────────┐ ┌────────────┐
     │ Branch A    │ │ Branch B    │ │ Branch C   │ │ Branch D    │
     └──────┬─────┘ └──────┬──────┘ └──────┬────┘ └──────┬──────┘
            └──────────────┴───────────────────────────────┘
                              ↓
             ┌─────────────────────────────────────────────┐
             │      Scene 4: Final Summary                  │
             └─────────────────────────────────────────────┘
```

---

## 9. Trade-Off Decisions

### **Chosen**
✔ Scrollytelling for clarity  
✔ Light branching to increase engagement  
✔ Fictional characters for relatability  
✔ Minimal charts  
✔ Synthetic dataset  

### **Deferred**
✘ Forecasting models  
✘ Statistical deep-dives  
✘ Multi-region comparisons  
✘ Heavy UI framework  
✘ Interactive dashboards  

### **Why these choices?**
The instructions emphasize:
- Reasoning over completeness  
- Simplicity over scope  
- Helping the audience understand  
- Working within limited time  

---

## 10. Reasoning & Priorities

I prioritized:
- Reducing cognitive overload  
- Showing only the most relevant variables  
- Presenting one concept at a time  
- Using narrative to carry the user through the data  
- Simplifying complex trends into friendly language  

I intentionally excluded dashboards, tables, or heavy controls because they detract from accessibility and overwhelm non-technical audiences.

---

## 11. How to View the Prototype

You can explore the live interactive prototype here:

**Live Prototype:** https://tale-weaver-interactive.lovable.app  
**Source Code (Lovable-Generated):** https://github.com/kmiloaguilar/story-weaver

If you want to run it locally (more details instructions in the Readme of the prototype):

```bash
git clone https://github.com/kmiloaguilar/story-weaver
npm i
npm run dev
```

If you want to create your own variation, you can also generate a fresh prototype using Lovable by pasting the prompt provided below.

## 12. Prompt for Lovable

**Paste this entire prompt into Lovable:**

---

**PROMPT FOR LOVABLE**

Build a lightweight prototype called **“The Cost of Living Journey”**.

Goals:
- Simple scrollytelling experience  
- Fictional family budget from 2015 to 2025  
- Use the provided mock_data.json  
- Show one category at a time as the user scrolls  
- Add a choose-your-own-path section with 4 buttons:
  - Move to cheaper apartment  
  - Reduce grocery spending  
  - Switch to public transit  
  - Reduce childcare hours  
- When a user clicks a choice, update the budget values and show a one-paragraph narrative  
- End with a final summary page  
- Use clean typography, large text, soft animations  
- No backend, no login  
- No complex charts — numbers or simple bars only  
- Entire experience must feel friendly and intuitive for non-technical users  

Structure:
- `index.html` for flow  
- `styles.css` for layout & scrollytelling  
- `script.js` for branching logic  

Avoid technical jargon. This is a civic storytelling experience, not a dashboard.

---

## 13. Optional Future Improvements

Potential extensions:
- Region comparisons  
- Income percentile analysis  
- Adjustable sliders for scenarios  
- Real datasets (Census, BLS, OECD)  
- Audio narration  
- Multilingual versions  

---

## 14. Final Thoughts

This prototype demonstrates:

- Clear reasoning  
- Thoughtful trade-offs  
- Empathy for non-technical audiences  
- Effective transformation of complex data into an intuitive narrative  
- A balanced mix of storytelling and interactivity  

It fulfills the goal of the Sendas exercise:

> **Turn complex socio-economic data into an accessible, interactive story the public can truly understand.**
