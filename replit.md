# ExecutiveAI Pro - Premium Business AI Assistant Platform

## Overview
ExecutiveAI Pro é uma plataforma SaaS multi-tenant de inteligência de negócios e assistente IA para clientes empresariais. Oferece dashboard premium para gerenciar interações de clientes, agendamento, análise de conversas e integração com Google Calendar, WhatsApp Business e plataformas de reunião, além de workspace integrado estilo Trello/Notion.

## Recent Changes

**October 4, 2025 - Replit Migration COMPLETED**
- ✅ Projeto migrado do Vercel para Replit e totalmente funcional
- ✅ 642 pacotes npm instalados com sucesso
- ✅ Frontend Vite configurado: 0.0.0.0:5000 com allowedHosts: true (aceita todos os domínios Replit)
- ✅ Backend Express: localhost:3001 (dev) / 0.0.0.0:5000 (prod)
- ✅ Workflow "Dev Server": npm run dev (concorrente frontend + backend)
- ✅ Deploy configurado: VM target, npm run build + npm start
- ✅ .gitignore criado com configurações Node.js/TypeScript
- ✅ vite.config.ts permanentemente configurado para Replit (allowedHosts: true)
- ✅ Google Calendar API funcionando (5 eventos sincronizados)
- ✅ Autenticação JWT ativa
- ✅ Dashboard carregando dados dinâmicos do Supabase
- ✅ Workspace Notion-style operacional
- ✅ Automação de detecção de clientes rodando
- ✅ Todas as rotas testadas e funcionais
- ✅ **PRONTO PARA EXPORTAR/IMPORTAR** - configuração permanente para Replit

## User Preferences
- Comunicação em português brasileiro, linguagem simples

## System Architecture

### Frontend
React 18 + TypeScript, Radix UI/shadcn, Tailwind CSS (tema dark premium), React Router, Context API (auth), React Query, Zustand (workspace), React Hook Form + Zod

### Backend  
Express.js + TypeScript, JWT auth + bcrypt, multi-tenancy, rotas modulares

### Data
Supabase (PostgreSQL) para produção, fallback para mock data em dev

### Integration
Google Calendar/Meet, WhatsApp Business (Evolution API), gerenciamento de credenciais por cliente

### Deployment
Replit-ready: dev (client+server concorrente), prod (build estático + API)

## External Dependencies
- React 18, Express.js, TypeScript
- Radix UI, Tailwind CSS, Lucide React
- Supabase, React Query, Zod
- bcryptjs, jsonwebtoken, CORS
- Zustand (workspace), DOMPurify
- Recharts (analytics)
