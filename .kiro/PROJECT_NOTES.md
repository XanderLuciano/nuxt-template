# Project Notes

**Created**: YYYY-MM-DD  
**Last Updated**: YYYY-MM-DD

## Project Overview

A Nuxt 4 web application with NuxtUI 4.

## Tech Stack

- **Framework**: Nuxt 4 / Vue
- **UI Library**: Nuxt UI 4
- **Language**: TypeScript
- **Testing**: Vitest
- **Linting**: ESLint

## Development Commands

```bash
npm install        # Install dependencies
npm run dev        # Start development server
npm run build      # Build for production
npm run preview    # Preview production build
npm run lint       # Run linter
npm run typecheck  # Type checking
npm run test       # Run tests
```

## Deployment

```bash
npm run build
docker build -t my-app .
docker-compose up -d
```

Or use the deploy script: `./deploy.sh` (configure server details first).

## Kiro Powers

### nuxtui-components
Complete reference guide for NuxtUI 4.3.0 components with props, variants, and usage examples.

## Resources

- [Nuxt Documentation](https://nuxt.com/)
- [Nuxt UI Documentation](https://ui.nuxt.com/)

---

**Project Status**: Getting Started
