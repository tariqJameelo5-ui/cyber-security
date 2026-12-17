# XSS Attack Practical

A small intentionally vulnerable website that demonstrates Reflected and Stored Cross-Site Scripting (XSS), and how to fix it. Educational use only.

## How to run
Open `index.html` in Chrome, Edge or Firefox. No installation is needed.

## Test payloads
1. `<h1 style="color:red">This page is hacked</h1>`
2. `<img src=x onerror="alert('XSS by Tariq')">`
3. `<img src=x onerror="alert(localStorage.getItem('session_token'))">`
4. `<img src=x onerror="document.body.style.background='#7f1d1d'">` (post as feedback)

Tick **Enable Secure Mode** to see the same payloads blocked.

## Documentation
See `XSS_Documentation.pdf`.

**Author:** Tariq Jameel (Roll No. 2678), BS Computer Science
