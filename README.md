# WorkDesk – Employee Management & IT Service Portal

React + Vite + JavaScript frontend. No backend: all data is mock data kept in the browser (localStorage).

## Run it
```bash
npm install
npm run dev
```
Open http://localhost:5173

## Demo logins (mock authentication, demo only)
| Role             | Email                 | Password    |
|------------------|-----------------------|-------------|
| Employee         | employee@workdesk.com | employee123 |
| HR Manager       | hr@workdesk.com       | hr123       |
| IT Administrator | admin@workdesk.com    | admin123    |

## Logo
`src/assets/workdesk-logo.png` is your original file. It is imported in ONE place only
(`src/components/Logo.jsx`) and every page uses that component.

## Reset the demo data
Profile menu (top right) -> "Reset demo data".
