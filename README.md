# Automatizei WhatsApp — arquitetura Vercel + backend persistente

## Separação
- `frontend/`: painel estático hospedado na Vercel.
- `backend/`: serviço Node.js persistente com whatsapp-web.js, Chromium, Socket.IO e SQLite. Não hospedar este processo como Function serverless.

## Publicação do painel na Vercel
1. Publique este repositório no GitHub.
2. Importe o repositório na Vercel, equipe AutomatizeiDigital.
3. Framework Preset: Other.
4. Build Command: deixe vazio. Output Directory: `frontend`. Root Directory: raiz do repositório.
5. Faça deploy Preview primeiro.
6. Copie a URL HTTPS do painel.

## Instalação do backend em VPS Linux
1. Instale Node.js 20+, dependências de Chromium necessárias ao Puppeteer e ferramentas de compilação do better-sqlite3.
2. Copie a pasta `backend` para a VPS.
3. Execute `npm install`.
4. Copie `.env.example` para `.env`, gere ADMIN_TOKEN forte e defina ALLOWED_ORIGINS com a URL HTTPS exata do painel.
5. Execute `npm start` sob PM2 ou systemd.
6. Configure HTTPS/reverse proxy (Nginx ou Caddy) e firewall. Mantenha `data/` e `.wwebjs_auth/` em disco persistente e com backup seguro.
7. No painel, informe a URL HTTPS do backend e o token. Leia o QR Code.

## Importante
- O backend precisa de processo persistente; Vercel Functions não mantêm WhatsApp Web/Chromium continuamente.
- O painel exige backend com CORS e Socket.IO liberados apenas para a origem do painel.
- Não exponha `.env`, token, banco SQLite ou pasta de autenticação.
- whatsapp-web.js é integração não oficial, sujeita a desconexões e restrições pela plataforma.
- Este MVP ainda não integra um provedor GPT real; a lógica de fluxos/fallback permanece na camada do backend.
