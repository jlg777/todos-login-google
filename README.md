# todos-login-google

<div>
  <p style="text-align:center">
    <img align="center" src="./public/programador.png" alt="JuveYell" width="300px">
  </p>
</div>

<h2 align="center" style="color:#CD5C5C">
  JLG'777'
  <img src="https://github.com/blackcater/blackcater/raw/main/images/Hi.gif" height="22" />
</h2>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&duration=4000&pause=1000&multiline=true&random=false&width=435&lines=Aplicaci%C3%B3n+de+todo+con+Google+login" alt="Typing SVG" />
  </a>
</p>

<hr>

## 📧 Conéctate conmigo

[![GMAIL](https://img.shields.io/badge/Gmail-Gmail?style=white&logo=Gmail&logoColor=white&color=%23EA4335)](mailto:proyectojlg777@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-LinkedIn?style=white&logo=LinkedIn&logoColor=white&color=%230A66C2)](https://linkedin.com/in/)
[![Discord](https://img.shields.io/badge/Discord-Discord?style=white&logo=Discord&logoColor=white&color=%235865F2)](https://discordapp.com/users/jorgeg777#9720)

# todos-login-google

Aplicación de gestión de tareas con autenticación usando Google, construida con Express.js, Passport y SQLite. Permite iniciar sesión con Google, crear y gestionar tareas, y mantener datos en una base local.

## 🚀 Características actuales

- Inicio de sesión con Google mediante OpenID Connect.
- Gestión de tareas pendientes (CRUD básico).
- Sesiones de usuario seguras con `express-session`.
- Almacenamiento local con SQLite.

## 🧰 Tecnologías

- Node.js
- Express.js
- Passport
- passport-google-oidc
- SQLite
- EJS
- express-session
- connect-sqlite3

## ⚙️ Rutas principales

- `/` - Página principal.
- `/login` - Inicio de sesión.
- `/signup` - Registro (si aplica).
- `/auth/google` - Redirección a Google para autenticación.
- `/auth/google/callback` - Callback de Google.

## 🧪 Requisitos y uso

1. Clona el repositorio.
2. Ejecuta `npm install`.
3. Copia el archivo `.env.example` a `.env` y configura tus credenciales de Google.
4. Ejecuta `npm start`.
5. Abre `http://localhost:3000` en el navegador.

## 🚦 Variables de entorno

Duplicar `.env.example` a `.env` y completar valores:

```text
GOOGLE_CLIENT_ID=tu_cliente_id
GOOGLE_CLIENT_SECRET=tu_cliente_secret
SESSION_SECRET=un_valor_secreto
PORT=3000
```

## 📸 Despliegue

Puedes desplegar este proyecto en cualquier plataforma que soporte Node.js, como Heroku, Vercel o un servidor VPS. Solo asegúrate de configurar las variables de entorno y la URL de redirección de Google apropiadamente.

## 📁 Estructura

```text
.
├── app.js
├── bin/
│   └── www
├── public/
│   └── css/
├── routes/
├── views/
├── package.json
└── LICENCE
```

---

## ✒️ Autor

**Jorge Grandía** - [JLG777](https://github.com/jlg777)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver [LICENSE](LICENSE) para más información.

## 🎁 Expresiones de Gratitud

- Comenta a otros sobre este proyecto 📢
- Invita una cerveza 🍺 o un café ☕ a alguien del equipo.
- Da las gracias públicamente 🤓.
- Dona con cripto a esta dirección:
  - (btc) 16ApGFxMXfF8ktysSkmLBzLEJPHubtwKjp
  - (btc-SegWit) bc1q0v8fvv3gvga02h9xspcg7npghjfyny20lavc37
  - (Ethereum) 0x1ee2842c194c95bc54473c6b27d602fc0bfc81a9

---

⌨️ con ❤️ por JLG777 😊

_Copyright (c) 2026 [jlg777]_
