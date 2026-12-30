# DeLinks

[English](README.md) | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | **Español**

Un acortador de enlaces en el que tú eliges el alias. No hace falta cuenta.

**Demo:** https://delink.netlify.app/

## Funciones

- Pega un enlace largo, elige un alias y obtén un enlace corto que redirige a él
- Los alias admiten letras, números, `-` y `_`, hasta 50 caracteres. Los nombres que usan las páginas de la aplicación están reservados
- Solo se aceptan direcciones web
- Los enlaces cortos usan el dominio que sirve la aplicación, así que no hay que configurar ningún host

## Hecho con

Next.js 16, React 19, MongoDB Atlas y Tailwind CSS 3, alojado en Netlify.

## Ejecutarlo en local

```bash
git clone https://github.com/Abudora-0/DeLinks.git
cd DeLinks
npm install
cp .env.example .env.local   # then set MONGODB_URI
npm run dev
```

Después abre http://localhost:3000. La única variable de entorno es `MONGODB_URI`, tu cadena de conexión de MongoDB.

## Mantener activa la base de datos gratuita

Una [GitHub Action programada](.github/workflows/keep-alive.yml) consulta la base de datos una vez por semana para que un clúster gratuito de Atlas no se pause. Necesita un secreto del repositorio llamado `MONGODB_URI`.

## Contribuir y seguridad

Lee [CONTRIBUTING.md](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md) antes de abrir un pull request. Informa de los problemas de seguridad en privado, como se explica en [SECURITY.md](SECURITY.md).

## Licencia

Todos los derechos reservados. El código es público para que se pueda leer, pero no puedes copiarlo, modificarlo, redistribuirlo ni venderlo sin permiso por escrito. Consulta [LICENSE](LICENSE).
