# ExecutiveAI Pro - Replit Project Documentation

## Overview
ExecutiveAI Pro is a full-stack SaaS platform for comprehensive business management, featuring AI-powered tools. It provides an executive dashboard, Google Calendar integration, a Notion-style workspace, billing, and biometric authentication. Optimized for Replit, the platform offers a robust, all-in-one solution with significant market potential. Key capabilities include client management, a complete form builder with WhatsApp integration, and a real-time WhatsApp dashboard.

## User Preferences
- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture
The application uses a modern tech stack: React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter for the frontend with PWA support. The backend is an Express.js and TypeScript API, utilizing PostgreSQL with Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and security middleware. A unified multi-channel notification service (Push, Email, WhatsApp) with intelligent channel selection is implemented. UI/UX features a premium theme with glassmorphism, golden accents, and a customizable color scheme selector. The project structure modularizes frontend, backend, and shared code.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization.
- Notion-style Workspace (pages, databases).
- Formulário Platform: Complete form builder with WhatsApp integration.
- WhatsApp Dashboard: Real-time conversation management with Evolution API.
- Billing with Pluggy.ai integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.
- Unified multi-channel notification system.
- Customizable color scheme selector.

**Technical Implementations:**
- Background job queues for async processing (emails, analytics, notifications, data-processing).
- Rate limiting on API endpoints.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching (with in-memory fallback).
- Standardized desktop page headers.
- Modular platform architecture with dedicated modules in `src/modules/`.

**UI/UX Decisions:**
- Premium theme with glassmorphism and golden accents.
- Customizable color scheme selector.
- Consistent desktop page headers.

**Feature Specifications:**
- **Formulário Platform**: Integrated via `/formulario` route, using React Router for main routing and Wouter internally.
- **WhatsApp Platform**: Independent module at `/whatsapp`, supporting real-time conversation management and Evolution API configuration. It includes a labels system for lead categorization.

## External Dependencies
- **Pluggy.ai:** Open Banking integration.
- **Supabase:** Workspace storage and form submissions.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration (credentials managed via Replit Secrets).
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Security & Configuration
**Evolution API (WhatsApp Integration):**
- Credentials are managed exclusively via Replit Secrets for enhanced security
- Required secrets:
  - `API_KEY_EVOLUTION`: Global API key from Evolution API server
  - `URL_EVOLUTION`: Base URL of Evolution API server
  - `NOME_DA_INSTANCIA`: Instance name for WhatsApp connection
- Benefits: Credentials are encrypted, not exposed in code, and centrally managed
- Migration: System migrated from localStorage/database storage to environment variables (October 2025)