#Reflection
1. What accessibility enhancements were the most challenging to implement, and why?
The most challenging enhancement was choosing the right semantic HTML elements. For example, using a native <button> instead of a styled <div> makes the page more accessible by default. It required extra attention to select elements that carry meaning and improve usability without adding unnecessary complexity.

2. How do ARIA attributes improve the experience for users relying on assistive technologies?
ARIA attribute provide additional context and information that not be avaliable from native HTML alone. it add semantic meanings. For example, aria-label can give a descriptive name to button that otherwise lack visible text. These attributes help screen readers better understand the purpose and reduce confusion.

3. What tools did you use to check color contrast, and how did they help?
I used tools like WebAIM Contrast Checker to test color contrast, which ensured text remained readable for all users. These tools allowed me to enter foreground and background colors and quickly see if they met WCAG AA or AAA standards,They helped ensure that text remained readable for users with low vision or color vision deficiencies, preventing accessibility barriers caused by poor contrast.