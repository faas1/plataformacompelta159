# ExecutiveAI Pro - Replit Project Documentation

## Overview
ExecutiveAI Pro is a full-stack SaaS platform designed for comprehensive business management, offering AI-powered features. It includes an executive dashboard, Google Calendar integration, a Notion-style workspace, billing integration, and biometric authentication. The platform is production-ready and optimized for Replit deployment, aiming to provide a robust, all-in-one business management solution with significant market potential.

## User Preferences
- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture
The application is built with a modern tech stack, featuring a React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter frontend with PWA support. The backend is an Express.js and TypeScript API, utilizing PostgreSQL with Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and robust security middleware. The system supports a unified multi-channel notification service (Push, Email, WhatsApp) with intelligent channel selection. UI/UX emphasizes a premium theme with glassmorphism, golden accents, and a customizable color scheme selector. The project structure separates frontend, backend, and shared code for modularity.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization with manual event creation.
- Notion-style Workspace with pages and databases.
- **Formulário Platform** - Complete form builder with WhatsApp integration.
- **WhatsApp Dashboard** - Real-time conversation management with Evolution API integration.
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
- Customizable color scheme selector for personalization.
- Consistent desktop page headers.

**Platform Modules:**
- **Executive Dashboard** (`src/platforms/`) - Main business intelligence platform.
- **Formulário Platform** (`src/modules/formulario/`) - Complete form builder, integrated via `/formulario` route, using React Router for main routing and Wouter internally.
- **WhatsApp Platform** (October 2025) - Independent WhatsApp management platform:
  - Migrated from `/formulario/whatsapp` to `/whatsapp` as standalone feature
  - Independent navigation button in main header (MessageCircle icon)
  - Routes: `/whatsapp` (conversations dashboard), `/whatsapp/settings` (Evolution API configuration)
  - Preserves 100% of WhatsApp functionality and UI
  - Uses `WhatsAppContainer` component with `SupabaseConfigProvider` wrapper
  - Code located in `src/modules/formulario/whatsapp/` (shared with Formulário module)

## External Dependencies
- **Pluggy.ai:** Open Banking integration.
- **Supabase:** Workspace storage and form submissions.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Recent Changes

### Replit Import Setup (October 29, 2025)
- Successfully imported project from GitHub
- Installed all npm dependencies (852 packages)
- Created and configured PostgreSQL database with Drizzle ORM
- Pushed database schema successfully (37 tables)
- Configured Dev Server workflow on port 5000
- Application running successfully with:
  - Unified Express + Vite server on port 5000
  - PostgreSQL database connected
  - Frontend with HMR (Hot Module Replacement)
  - Service Worker and PWA features active
  - Mock data mode for optional integrations (Supabase, Redis, Resend, Sentry)
- Configured production deployment:
  - Type: VM (persistent server)
  - Build: `npm run build`
  - Run: Production Express server with tsx

### WhatsApp and Evolution API Setup (October 29, 2025)
- ✅ Created WhatsApp labels system (7 default labels):
  - Aprovado (Verde) - Lead aprovado no formulário
  - Não Aprovado (Cinza) - Lead não aprovado
  - Em Análise (Azul) - Aguardando análise
  - Incompleto (Laranja) - Formulário incompleto
  - Visualizou (Amarelo) - Abriu mas não começou
  - Aguardando (Amarelo claro) - Link enviado
  - Não fez (Cinza claro) - Sem registro
- ✅ Inserted demonstration configuration in database
- ✅ Created 5 sample leads with different statuses
- ✅ System ready for Evolution API configuration via UI

### Configuration Status
- ✅ Database: PostgreSQL connected with 37 tables
- ✅ Server: Running on port 5000 with Vite dev middleware
- ✅ Frontend: React + Vite with HMR enabled
- ✅ WhatsApp: Labels and demo data configured
- ⚠️ Optional services in mock mode (configure via UI):
  - **Evolution API** - Configure at `/whatsapp/settings` (REQUIRED for WhatsApp integration)
  - **Supabase** - Configure for form storage and synchronization
  - Redis (using in-memory cache)
  - Resend (email service)
  - Sentry (monitoring)
  - Pluggy.ai, Google Calendar, N8N

## How to Configure Evolution API

### Option 1: Via Web Interface (Recommended)
1. Access the application login page
2. Login with: `daviemericko@gmail.com` (password in `start.sh`)
3. Navigate to `/whatsapp/settings` or click the WhatsApp icon in header
4. Click on "Settings" (gear icon)
5. Fill in the Evolution API credentials:
   - **API URL**: Your Evolution API URL (e.g., `http://103.199.187.145:8080`)
   - **API Key**: Your Evolution API key
   - **Instance**: Your WhatsApp instance name (e.g., `nexus intelligence`)
6. Click "Save" to store in database
7. Click "Test Connection" to verify

### Option 2: Via Database
```sql
UPDATE configurations_whatsapp 
SET 
  api_url_whatsapp = 'YOUR_EVOLUTION_API_URL',
  api_key_whatsapp = 'YOUR_API_KEY',
  instance_whatsapp = 'YOUR_INSTANCE_NAME',
  updated_at_whatsapp = NOW()
WHERE id = 1;
```

## Important Notes

### Evolution API Integration
- The system is configured to work with Evolution API for WhatsApp Business
- Configuration is stored in the `configurations_whatsapp` table
- Settings can be managed via the UI at `/whatsapp/settings`
- The system supports multiple features:
  - Send/receive text messages
  - Send/receive audio, images, and videos
  - Real-time label synchronization
  - Automatic polling every 10 seconds
  - QR Code generation for connection

### Database Tables
Key tables for WhatsApp integration:
- `configurations_whatsapp` - Evolution API credentials
- `leads` - Contact/lead information with form status
- `whatsapp_labels` - Custom labels for lead categorization
- `formulario_sessoes` - Form session tracking
- `lead_historico` - Lead activity history

### Documentation References
- **Setup Guide**: `SETUP_INICIAL.md`
- **WhatsApp Integration**: `GUIA_EVOLUTION_API_MIDIA.md`
- **Label System**: `SISTEMA_ETIQUETAS_WHATSAPP.md`
- **Troubleshooting**: `DIAGNOSTICO_ERRO_EVOLUTION_API.md`
- **Complete Guide**: `README.md`

## Login Credentials
Default user configured in `start.sh`:
- Email: `daviemericko@gmail.com`
- Password: See `CLIENT_LOGIN_PASSWORD_HASH` in `start.sh`
- Company: "Sua Empresa"
- Plan: Pro

## Next Steps
1. Configure Evolution API credentials via `/whatsapp/settings`
2. (Optional) Configure Supabase for form storage
3. Create forms via `/formulario`
4. Monitor leads and conversations via `/whatsapp`
5. Configure other integrations as needed