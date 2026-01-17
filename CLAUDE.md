# Crossword Tutorial Project

An interactive HTML tutorial teaching intermediate web developers how to build a 5x5 crossword game.

## Project Structure
- `index.html` - Main hub with lesson navigation and progress tracking
- `css/styles.css` - All styles including collapsible components
- `lessons/` - Individual lesson pages (lesson1.html through lesson5.html)
- `lessons/final-project.html` - Complete working crossword game template

## Tutorial Style Guide

### Collapsible Solutions
- All code solutions should be hidden in collapsible `<div class="solution-toggle">` sections
- Solutions are hidden by default - user clicks to reveal
- Use the header format: `<span class="icon">💡</span> Solution: [Description]`

### "Think About It First" Prompts
- Before each solution, include a `<div class="think-first">` prompt
- Encourage the learner to consider the problem before seeing the answer

### Detailed Explanations
- **Concept Boxes** (`<div class="concept-box">`) - Explain the "why" behind concepts
- **Step Breakdowns** (`<div class="step-breakdown">`) - Numbered steps for complex processes
- **Code Explanations** (`<div class="code-explanation">`) - Line-by-line breakdowns after code blocks
  - Each line uses `<div class="code-line">` with `<code>` and `<span class="explanation">`

### Content Approach
- Target audience: Intermediate web developers (comfortable with HTML/CSS/JS basics)
- Focus on crossword-specific game logic, not basic web dev concepts
- Interactive demos in each lesson
- Sandbox areas for experimentation

## Lessons Overview
0. JavaScript Refresher (Optional) - ES6+ syntax for Python/Java developers
1. Grid Structure & Data Model - 2D arrays, puzzle object design
2. Rendering the Interactive Grid - CSS Grid, DOM manipulation
3. Clue System & Navigation - Bidirectional clue-cell connections
4. Input Handling & Validation - Keyboard events, auto-advance
5. Win Condition & Polish - Completion detection, localStorage, confetti

## Tech Stack
- Vanilla HTML, CSS, JavaScript (no frameworks)
- localStorage for progress tracking
- CSS Grid for layout
