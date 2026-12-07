RGen Search - Frontend replacement

1. GitHub project ke root me is ZIP ko extract karein.
2. src folder ke andar App.jsx, main.jsx, style.css replace karein.
3. Root ke package.json, index.html, vite.config.js, vercel.json replace karein.
4. IMPORTANT: Existing api/ai.js aur api/research.js ko delete ya replace NA karein. Ye ZIP un dono server API files ko include nahi karta; existing API folder as-is rakhein.
5. GitHub me changes commit karein. Vercel redeploy karein.

Notes:
- Mobile par Quiz, Flashcards, Games, Notes, Settings etc. More (three dots) menu me hain.
- Research cards par Explain, Quiz, Cards, Game aur View paper options add hain.
- Direct PDF URL milne par in-app viewer khulta hai. Non-PDF publisher URL ke liye abstract/DOI/source info dikhai jati hai; paywall bypass nahi hota.
- Follow-up input existing /api/ai endpoint ko selected material ke saath query bhejta hai.
- Build verification is environment me run nahi hua; deploy ke baad Vercel build log check karein.
