# Responsive Dashboard App - Technical Documentation

## Student Information
- **Name:** Yashrani Kumar
- **Student ID:** N01714110
- **Date Submitted:** Oct 16, 2025
- **Lab:** CPAN 213 - Lab 4

---

## Responsive Design Implementation

### Breakpoint Strategy
The responsive dashboard uses predefined breakpoints based on common device width ranges to ensure optimal layout and readability across screen sizes.  
These breakpoints were determined after testing on multiple emulated devices, including small phones, large phones, and tablets.

**Breakpoints Defined:**
- Small phones: `< 350px` width – **1 column layout**
- Medium phones: `350–400px` – **2 column layout**
- Large phones: `400–500px` – **2 column layout**
- Tablets: `500–768px` – **3 column layout**
- Large tablets: `> 768px` – **4 column layout**

**Design Decisions:**  
The goal was to maintain balance between visibility and spacing. Smaller screens prioritize vertical stacking for clarity, while larger devices use multi-column layouts to utilize horizontal space efficiently. This ensures visual hierarchy and usability are consistent regardless of device orientation.

---

### Grid System Implementation
The grid system dynamically adjusts the number of columns using the `getGridColumns()` function inside `responsive.js`. It reads the current screen width via the Dimensions API and returns a column count based on the defined breakpoints.

**Column Calculation Logic:**  
```javascript
if (width < 350) return 1;
else if (width < 500) return 2;
else if (width < 768) return 3;
return 4;


Reflection
What I Learned

Through this lab, I learned how to implement responsive layouts in React Native using Flexbox, breakpoints, and orientation listeners. I gained a deeper understanding of how mobile interfaces adapt to various screen sizes and how to maintain consistent UI behavior across platforms. The project also helped me practice performance tuning, modular component design, and platform-aware styling.

Skills Gained

Responsive mobile design principles

Advanced Flexbox layout structuring

Platform-specific styling for iOS and Android

Performance optimization and FPS testing

Debugging orientation and scaling issues

Areas for Improvement

I want to improve on handling asynchronous layout updates during rotation and experiment more with adaptive typography using relative units for accessibility.

Application to Future Projects

These skills will help me build scalable, cross-platform React Native apps with smooth user experiences. I plan to use similar responsive techniques for real-world projects that require adaptive dashboards or media-heavy interfaces.