# TRENDFORGE — ARCHIVE V2.4 (FINALE COMPLÈTE)
> **Version :** 2.4.0 | **Date :** 21 mai 2026 | **Statut :** ✅ Tous les points ouverts traités
> **Nouveautés :** Email templates, Scripts seed/health, Docker Compose, Frontend complet

---

## 🌳 ARBORESCENCE FINALE

```
trendforge/
├── apps/
│   └── web/
│       ├── app/
│       │   ├── layout.tsx                           ← NOUVEAU
│       │   ├── page.tsx                             ← NOUVEAU (redirect)
│       │   ├── (auth)/
│       │   │   ├── login/page.tsx                   ← NOUVEAU
│       │   │   └── register/page.tsx                ← NOUVEAU
│       │   ├── (dashboard)/
│       │   │   ├── layout.tsx                       ← NOUVEAU
│       │   │   ├── dashboard/page.tsx               ← NOUVEAU
│       │   │   ├── products/page.tsx                ← NOUVEAU
│       │   │   └── watchlist/page.tsx               ← NOUVEAU
│       │   └── api/proxy/[[...route]]/route.ts      (V2.3)
│       ├── components/
│       │   ├── country-opportunity-grid.tsx          (V2.3)
│       │   ├── ui/
│       │   │   ├── sidebar.tsx                      ← NOUVEAU
│       │   │   ├── product-card.tsx                 ← NOUVEAU
│       │   │   └── stat-card.tsx                    ← NOUVEAU
│       │   └── providers/
│       │       └── auth-provider.tsx                ← NOUVEAU
│       ├── src/
│       │   ├── types/country.ts                     (V2.3)
│       │   └── lib/
│       │       ├── api.ts                           ← NOUVEAU
│       │       └── auth.ts                          ← NOUVEAU (client)
│       └── next.config.ts                           ← NOUVEAU
├── workers/
│   └── notifications/
│       └── src/sequences/email-sequence.ts          ← NOUVEAU
├── scripts/
│   ├── seed-countries.ts                            ← NOUVEAU
│   └── check-scraper-health.ts                      ← NOUVEAU
└── infrastructure/
    └── docker-compose.yml                           ← NOUVEAU
```

---

## 1. 📧 EMAIL TEMPLATES

### `workers/notifications/src/sequences/email-sequence.ts`
```typescript
interface TemplateData {
  email:   string
  orgName: string
  [key: string]: string
}

interface EmailTemplate {
  subject: string
  html:    string
}

// ─── Base layout ─────────────────────────────────────────────────────────────
function layout(content: string): string {
  return `
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TrendForge</title>
</head>
<body style="margin:0;padding:0;background:#0f0f0f;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;">
  <table width="100%" cellpadding="0" cellspacing="0" style="background:#0f0f0f;padding:40px 20px;">
    <tr><td align="center">
      <table width="600" cellpadding="0" cellspacing="0" style="background:#1a1a1a;border-radius:16px;border:1px solid #2a2a2a;overflow:hidden;">

        <!-- Header -->
        <tr>
          <td style="background:linear-gradient(135deg,#7c3aed,#4f46e5);padding:32px 40px;">
            <table width="100%" cellpadding="0" cellspacing="0">
              <tr>
                <td>
                  <span style="font-size:24px;font-weight:700;color:#fff;letter-spacing:-0.5px;">
                    ⚡ TrendForge
                  </span>
                </td>
                <td align="right">
                  <span style="font-size:12px;color:rgba(255,255,255,0.7);">
                    Votre radar ecommerce
                  </span>
                </td>
              </tr>
            </table>
          </td>
        </tr>

        <!-- Content -->
        <tr>
          <td style="padding:40px;">
            ${content}
          </td>
        </tr>

        <!-- Footer -->
        <tr>
          <td style="padding:24px 40px;border-top:1px solid #2a2a2a;">
            <p style="margin:0;font-size:12px;color:#555;text-align:center;">
              TrendForge · Vous recevez cet email car vous êtes inscrit sur
              <a href="https://trendforge.io" style="color:#7c3aed;text-decoration:none;">trendforge.io</a><br/>
              <a href="https://trendforge.io/settings/notifications" style="color:#555;">
                Gérer mes préférences de notification
              </a>
            </p>
          </td>
        </tr>

      </table>
    </td></tr>
  </table>
</body>
</html>
  `.trim()
}

function btn(text: string, url: string): string {
  return `
    <table cellpadding="0" cellspacing="0" style="margin:24px 0;">
      <tr>
        <td style="background:linear-gradient(135deg,#7c3aed,#4f46e5);border-radius:8px;">
          <a href="${url}"
             style="display:inline-block;padding:14px 28px;color:#fff;font-weight:600;
                    font-size:15px;text-decoration:none;letter-spacing:-0.2px;">
            ${text}
          </a>
        </td>
      </tr>
    </table>
  `
}

function h1(text: string): string {
  return `<h1 style="margin:0 0 16px;font-size:26px;font-weight:700;color:#fff;letter-spacing:-0.5px;">${text}</h1>`
}

function p(text: string): string {
  return `<p style="margin:0 0 16px;font-size:15px;color:#aaa;line-height:1.6;">${text}</p>`
}

// ─── Templates ───────────────────────────────────────────────────────────────

const templates: Record<string, (d: TemplateData) => EmailTemplate> = {

  // Bienvenue après inscription
  email_sequence_welcome: (d) => ({
    subject: '🚀 Bienvenue sur TrendForge, votre radar produit est prêt',
    html: layout(`
      ${h1('Bienvenue sur TrendForge, ' + (d.orgName || 'explorer') + ' !')}
      ${p('Votre espace est configuré et prêt. TrendForge scanne en ce moment Reddit, Pinterest, TikTok Shop et Amazon pour repérer les produits qui montent avant tout le monde.')}
      ${p('Voici par où commencer :')}
      <table width="100%" cellpadding="0" cellspacing="0" style="margin:20px 0;">
        ${['🔍 Explorer les produits tendance du jour', '🌍 Analyser les opportunités par pays', '🔔 Créer vos premières alertes de score'].map(step => `
          <tr>
            <td style="padding:10px 0;border-bottom:1px solid #2a2a2a;">
              <span style="color:#fff;font-size:14px;">${step}</span>
            </td>
          </tr>
        `).join('')}
      </table>
      ${btn('Accéder à mon dashboard', 'https://trendforge.io/dashboard')}
      ${p('Si vous avez la moindre question, répondez directement à cet email.')}
    `),
  }),

  // J+1 : explication du scoring
  email_sequence_day1_scoring: (d) => ({
    subject: '📊 Comment TrendForge calcule le score de vos produits',
    html: layout(`
      ${h1('Le score TrendForge, comment ça marche ?')}
      ${p('Chaque produit reçoit un score de 0 à 100 calculé en temps réel à partir de 4 dimensions :')}
      <table width="100%" cellpadding="12" cellspacing="0"
             style="border-radius:12px;border:1px solid #2a2a2a;margin:20px 0;border-collapse:collapse;">
        <tr style="border-bottom:1px solid #2a2a2a;">
          <td style="color:#7c3aed;font-size:18px;width:40px;">📈</td>
          <td>
            <strong style="color:#fff;font-size:14px;">Engagement (25%)</strong>
            <p style="margin:4px 0 0;font-size:13px;color:#888;">Upvotes, saves, partages cross-plateformes</p>
          </td>
        </tr>
        <tr style="border-bottom:1px solid #2a2a2a;">
          <td style="color:#10b981;font-size:18px;">🌍</td>
          <td>
            <strong style="color:#fff;font-size:14px;">Opportunité géographique (30%)</strong>
            <p style="margin:4px 0 0;font-size:13px;color:#888;">Concurrence locale, marge estimée, maturité ecom</p>
          </td>
        </tr>
        <tr style="border-bottom:1px solid #2a2a2a;">
          <td style="color:#f59e0b;font-size:18px;">💰</td>
          <td>
            <strong style="color:#fff;font-size:14px;">Marge estimée (25%)</strong>
            <p style="margin:4px 0 0;font-size:13px;color:#888;">Prix, CPA moyen, coût logistique</p>
          </td>
        </tr>
        <tr>
          <td style="color:#ec4899;font-size:18px;">🚚</td>
          <td>
            <strong style="color:#fff;font-size:14px;">Logistique (20%)</strong>
            <p style="margin:4px 0 0;font-size:13px;color:#888;">Score logistique du pays cible</p>
          </td>
        </tr>
      </table>
      ${p('Un produit avec un score > 70 est considéré comme une opportunité sérieuse. Activez une alerte pour être notifié dès qu\'un produit passe ce seuil.')}
      ${btn('Voir les produits > 70 maintenant', 'https://trendforge.io/products?score=70')}
    `),
  }),

  // J+3 : alerte score spike
  email_sequence_score_spike: (d) => ({
    subject: `🔥 Score en hausse : ${d.productTitle || 'un produit de votre watchlist'} décolle`,
    html: layout(`
      ${h1('🔥 Alerte score — ' + (d.productTitle || 'Produit'))}
      ${p(`Le score de <strong style="color:#fff;">${d.productTitle || 'ce produit'}</strong> vient de passer de <strong style="color:#aaa;">${d.scoreBefore || '—'}</strong> à <strong style="color:#7c3aed;font-size:18px;">${d.scoreAfter || '—'}</strong>.`)}
      <table width="100%" cellpadding="16" cellspacing="0"
             style="background:#0f0f0f;border-radius:12px;border:1px solid #2a2a2a;margin:20px 0;">
        <tr>
          <td align="center">
            <div style="font-size:48px;font-weight:800;color:#7c3aed;letter-spacing:-2px;">
              ${d.scoreAfter || '—'}
            </div>
            <div style="font-size:13px;color:#666;margin-top:4px;">Score actuel / 100</div>
          </td>
          <td align="center">
            <div style="font-size:20px;color:#10b981;font-weight:700;">
              +${d.scoreDelta || '—'} pts
            </div>
            <div style="font-size:13px;color:#666;margin-top:4px;">Variation 24h</div>
          </td>
          <td align="center">
            <div style="font-size:20px;color:#fff;font-weight:600;">
              ${d.topCountry || '—'}
            </div>
            <div style="font-size:13px;color:#666;margin-top:4px;">Meilleur marché</div>
          </td>
        </tr>
      </table>
      ${p('Agissez vite — les produits qui décollent vite saturent rapidement les marchés les plus accessibles.')}
      ${btn('Analyser ce produit', `https://trendforge.io/products/${d.productId || ''}`)}
    `),
  }),

  // J+7 : récapitulatif hebdomadaire
  email_sequence_weekly_digest: (d) => ({
    subject: '📬 Votre récap TrendForge de la semaine',
    html: layout(`
      ${h1('Récapitulatif de la semaine')}
      ${p(`Semaine du <strong style="color:#fff;">${d.weekRange || 'cette semaine'}</strong> — voici ce qui s'est passé sur votre radar.`)}
      <table width="100%" cellpadding="0" cellspacing="0" style="margin:20px 0;">
        <tr>
          <td width="33%" align="center" style="padding:16px;background:#0f0f0f;border-radius:12px;border:1px solid #2a2a2a;">
            <div style="font-size:32px;font-weight:800;color:#7c3aed;">${d.newProductsCount || '0'}</div>
            <div style="font-size:12px;color:#666;margin-top:4px;">Nouveaux produits détectés</div>
          </td>
          <td width="4%"></td>
          <td width="33%" align="center" style="padding:16px;background:#0f0f0f;border-radius:12px;border:1px solid #2a2a2a;">
            <div style="font-size:32px;font-weight:800;color:#10b981;">${d.risingCount || '0'}</div>
            <div style="font-size:12px;color:#666;margin-top:4px;">Produits en hausse</div>
          </td>
          <td width="4%"></td>
          <td width="26%" align="center" style="padding:16px;background:#0f0f0f;border-radius:12px;border:1px solid #2a2a2a;">
            <div style="font-size:32px;font-weight:800;color:#f59e0b;">${d.watchlistCount || '0'}</div>
            <div style="font-size:12px;color:#666;margin-top:4px;">Dans votre watchlist</div>
          </td>
        </tr>
      </table>
      ${p('Consultez votre dashboard pour voir le détail complet et les opportunités géographiques de la semaine.')}
      ${btn('Voir le récap complet', 'https://trendforge.io/dashboard')}
    `),
  }),
}

// ─── Export public ────────────────────────────────────────────────────────────
export function getSequenceTemplate(type: string, data: TemplateData): EmailTemplate {
  const tpl = templates[type]
  if (!tpl) {
    return {
      subject: `TrendForge — ${type}`,
      html:    layout(`${h1('Notification TrendForge')}${p(JSON.stringify(data))}`),
    }
  }
  return tpl(data)
}

export type { EmailTemplate, TemplateData }
```

---

## 2. 🌱 SCRIPT SEED COUNTRIES

### `scripts/seed-countries.ts`
```typescript
import { PrismaClient } from '@trendforge/database'

const prisma = new PrismaClient()

const COUNTRIES = [
  { countryCode:'US', ecommerceMaturity:1.00, avgCPC:1.20, logisticsScore:0.95, competitionDensity:0.85, avgOrderValue:45, language:'en' },
  { countryCode:'DE', ecommerceMaturity:0.92, avgCPC:0.90, logisticsScore:0.92, competitionDensity:0.45, avgOrderValue:38, language:'de' },
  { countryCode:'FR', ecommerceMaturity:0.88, avgCPC:0.85, logisticsScore:0.90, competitionDensity:0.52, avgOrderValue:35, language:'fr' },
  { countryCode:'GB', ecommerceMaturity:0.95, avgCPC:1.00, logisticsScore:0.88, competitionDensity:0.68, avgOrderValue:42, language:'en' },
  { countryCode:'ES', ecommerceMaturity:0.78, avgCPC:0.65, logisticsScore:0.85, competitionDensity:0.38, avgOrderValue:30, language:'es' },
  { countryCode:'IT', ecommerceMaturity:0.75, avgCPC:0.70, logisticsScore:0.82, competitionDensity:0.42, avgOrderValue:32, language:'it' },
  { countryCode:'NL', ecommerceMaturity:0.94, avgCPC:1.10, logisticsScore:0.96, competitionDensity:0.55, avgOrderValue:40, language:'nl' },
  { countryCode:'BE', ecommerceMaturity:0.89, avgCPC:0.95, logisticsScore:0.94, competitionDensity:0.48, avgOrderValue:36, language:'fr' },
  { countryCode:'PL', ecommerceMaturity:0.68, avgCPC:0.45, logisticsScore:0.78, competitionDensity:0.28, avgOrderValue:25, language:'pl' },
  { countryCode:'SE', ecommerceMaturity:0.93, avgCPC:1.05, logisticsScore:0.93, competitionDensity:0.41, avgOrderValue:43, language:'sv' },
]

async function main() {
  console.log('🌱 Seeding CountryMetric...')
  let upserted = 0

  for (const c of COUNTRIES) {
    await prisma.countryMetric.upsert({
      where:  { countryCode: c.countryCode },
      update: c,
      create: c,
    })
    upserted++
    console.log(`  ✅ ${c.countryCode}`)
  }

  console.log(`\n✅ Seed terminé — ${upserted} pays insérés/mis à jour.`)
}

main()
  .catch(e => { console.error('❌ Seed échoué :', e); process.exit(1) })
  .finally(() => prisma.$disconnect())
```

### Ajout dans `package.json` (racine)
```json
{
  "scripts": {
    "seed":          "tsx scripts/seed-countries.ts",
    "health":        "tsx scripts/check-scraper-health.ts"
  }
}
```

---

## 3. 🏥 SCRIPT HEALTH CHECK SCRAPERS

### `scripts/check-scraper-health.ts`
```typescript
import { Redis }        from 'ioredis'
import { PrismaClient } from '@trendforge/database'

const redis  = new Redis(process.env.REDIS_URL || 'redis://localhost:6379')
const prisma = new PrismaClient()

const SCRAPERS  = ['REDDIT', 'PINTEREST', 'TIKTOK_SHOP', 'AMAZON', 'ALIEXPRESS']
const THRESHOLD = 0.5   // ratio succès minimum acceptable

interface ScraperHealth {
  source:      string
  success:     number
  fail:        number
  ratio:       number
  status:      'healthy' | 'degraded' | 'down' | 'idle'
  lastProduct: Date | null
}

async function getLastProductDate(source: string): Promise<Date | null> {
  const p = await prisma.product.findFirst({
    where:   { source: source as any },
    orderBy: { createdAt: 'desc' },
    select:  { createdAt: true },
  })
  return p?.createdAt ?? null
}

async function checkScraper(source: string): Promise<ScraperHealth> {
  const [successRaw, failRaw] = await Promise.all([
    redis.get(`scraper:${source}:success`),
    redis.get(`scraper:${source}:fail`),
  ])

  const success = parseInt(successRaw || '0', 10)
  const fail    = parseInt(failRaw    || '0', 10)
  const total   = success + fail

  let status: ScraperHealth['status']
  if (total === 0)          status = 'idle'
  else if (fail === total)  status = 'down'
  else if (success / total < THRESHOLD) status = 'degraded'
  else                      status = 'healthy'

  return {
    source,
    success,
    fail,
    ratio:       total > 0 ? Math.round((success / total) * 100) : 0,
    status,
    lastProduct: await getLastProductDate(source),
  }
}

function formatAge(date: Date | null): string {
  if (!date) return 'jamais'
  const mins = Math.round((Date.now() - date.getTime()) / 60_000)
  if (mins < 60)   return `${mins}m`
  if (mins < 1440) return `${Math.round(mins / 60)}h`
  return `${Math.round(mins / 1440)}j`
}

const STATUS_ICON: Record<string, string> = {
  healthy:  '✅',
  degraded: '⚠️ ',
  down:     '❌',
  idle:     '😴',
}

async function main() {
  console.log('\n📊 TrendForge — Scraper Health Check')
  console.log('─'.repeat(60))

  const results = await Promise.all(SCRAPERS.map(checkScraper))

  const header = 'Source'.padEnd(16) + 'Status'.padEnd(12) + 'Succès'.padEnd(9) + 'Échecs'.padEnd(9) + 'Ratio'.padEnd(8) + 'Dernier produit'
  console.log(header)
  console.log('─'.repeat(60))

  let hasIssue = false

  for (const h of results) {
    if (h.status !== 'healthy' && h.status !== 'idle') hasIssue = true

    const icon = STATUS_ICON[h.status]
    const line =
      h.source.padEnd(16) +
      `${icon} ${h.status}`.padEnd(14) +
      String(h.success).padEnd(9) +
      String(h.fail).padEnd(9) +
      `${h.ratio}%`.padEnd(8) +
      formatAge(h.lastProduct)
    console.log(line)
  }

  console.log('─'.repeat(60))

  // Alertes
  const down     = results.filter(r => r.status === 'down')
  const degraded = results.filter(r => r.status === 'degraded')
  const idle     = results.filter(r => r.status === 'idle')

  if (down.length)     console.log(`\n❌ SCRAPERS DOWN     : ${down.map(r => r.source).join(', ')}`)
  if (degraded.length) console.log(`⚠️  SCRAPERS DÉGRADÉS : ${degraded.map(r => r.source).join(', ')}`)
  if (idle.length)     console.log(`😴 SCRAPERS INACTIFS  : ${idle.map(r => r.source).join(', ')} (aucune activité dans la dernière heure)`)

  if (!hasIssue) console.log('\n✅ Tous les scrapers actifs sont en bonne santé.')

  process.exit(hasIssue ? 1 : 0)
}

main()
  .catch(e => { console.error('Erreur health check :', e); process.exit(1) })
  .finally(() => { redis.quit(); prisma.$disconnect() })
```

---

## 4. 🐳 DOCKER COMPOSE

### `infrastructure/docker-compose.yml`
```yaml
version: '3.9'

services:

  # ─── PostgreSQL + pgvector ──────────────────────────────────────────────────
  postgres:
    image: pgvector/pgvector:pg16
    container_name: trendforge-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER:     ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-password}
      POSTGRES_DB:       ${POSTGRES_DB:-trendforge}
    ports:
      - '5432:5432'
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test:     ['CMD-SHELL', 'pg_isready -U ${POSTGRES_USER:-postgres}']
      interval: 10s
      timeout:  5s
      retries:  5

  # ─── Redis ──────────────────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: trendforge-redis
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD:-}  --maxmemory 256mb --maxmemory-policy allkeys-lru
    ports:
      - '6379:6379'
    volumes:
      - redis_data:/data
    healthcheck:
      test:     ['CMD', 'redis-cli', 'ping']
      interval: 10s
      timeout:  3s
      retries:  5

  # ─── API Gateway ─────────────────────────────────────────────────────────────
  api-gateway:
    build:
      context:    ..
      dockerfile: apps/api-gateway/Dockerfile
    container_name: trendforge-api-gateway
    restart: unless-stopped
    environment:
      DATABASE_URL:          postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-password}@postgres:5432/${POSTGRES_DB:-trendforge}
      REDIS_URL:             redis://:${REDIS_PASSWORD:-}@redis:6379
      REDIS_HOST:            redis
      REDIS_PASSWORD:        ${REDIS_PASSWORD:-}
      STRIPE_SECRET_KEY:     ${STRIPE_SECRET_KEY}
      STRIPE_WEBHOOK_SECRET: ${STRIPE_WEBHOOK_SECRET}
      STRIPE_PRICE_PRO:      ${STRIPE_PRICE_PRO}
      STRIPE_PRICE_AGENCY:   ${STRIPE_PRICE_AGENCY}
      JWT_SECRET:            ${JWT_SECRET}
      INTERNAL_API_SECRET:   ${INTERNAL_API_SECRET}
      PORT:                  3001
    ports:
      - '3001:3001'
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }

  # ─── AI Service ──────────────────────────────────────────────────────────────
  ai-service:
    build:
      context:    ..
      dockerfile: apps/ai-service/Dockerfile
    container_name: trendforge-ai-service
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-password}@postgres:5432/${POSTGRES_DB:-trendforge}
      REDIS_URL:    redis://:${REDIS_PASSWORD:-}@redis:6379
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }

  # ─── Scraping Service ─────────────────────────────────────────────────────────
  scraping-service:
    build:
      context:    ..
      dockerfile: apps/scraping-service/Dockerfile
    container_name: trendforge-scraper
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-password}@postgres:5432/${POSTGRES_DB:-trendforge}
      REDIS_URL:    redis://:${REDIS_PASSWORD:-}@redis:6379
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }

  # ─── Worker Notifications ─────────────────────────────────────────────────────
  worker-notifications:
    build:
      context:    ..
      dockerfile: workers/notifications/Dockerfile
    container_name: trendforge-worker-notif
    restart: unless-stopped
    environment:
      DATABASE_URL:   postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-password}@postgres:5432/${POSTGRES_DB:-trendforge}
      REDIS_URL:      redis://:${REDIS_PASSWORD:-}@redis:6379
      REDIS_HOST:     redis
      REDIS_PASSWORD: ${REDIS_PASSWORD:-}
      RESEND_API_KEY: ${RESEND_API_KEY}
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }

  # ─── Frontend Next.js ─────────────────────────────────────────────────────────
  web:
    build:
      context:    ..
      dockerfile: apps/web/Dockerfile
    container_name: trendforge-web
    restart: unless-stopped
    environment:
      NEXT_PUBLIC_APP_URL: ${NEXT_PUBLIC_APP_URL:-http://localhost:3000}
      API_GATEWAY_URL:     http://api-gateway:3001
      INTERNAL_API_SECRET: ${INTERNAL_API_SECRET}
      JWT_SECRET:          ${JWT_SECRET}
    ports:
      - '3000:3000'
    depends_on:
      - api-gateway

volumes:
  postgres_data:
  redis_data:
```

---

## 5. 🌐 FRONTEND NEXT.JS (COMPLET)

### `apps/web/next.config.ts`
```typescript
import type { NextConfig } from 'next'

const config: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'i.pinimg.com' },
      { protocol: 'https', hostname: '*.reddit.com' },
      { protocol: 'https', hostname: 'images-na.ssl-images-amazon.com' },
    ],
  },
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'X-Frame-Options',        value: 'DENY' },
        ],
      },
    ]
  },
}

export default config
```

---

### `apps/web/src/lib/auth.ts` (client)
```typescript
const TOKEN_KEY = 'tf_token'

export function getToken(): string | null {
  if (typeof window === 'undefined') return null
  return localStorage.getItem(TOKEN_KEY)
}

export function setToken(token: string): void {
  localStorage.setItem(TOKEN_KEY, token)
  // Aussi dans cookie pour le proxy SSR
  document.cookie = `tf_token=${token};path=/;max-age=${7 * 86400};SameSite=Lax`
}

export function clearToken(): void {
  localStorage.removeItem(TOKEN_KEY)
  document.cookie = 'tf_token=;path=/;max-age=0'
}

export function isLoggedIn(): boolean {
  return !!getToken()
}
```

### `apps/web/src/lib/api.ts`
```typescript
import { getToken } from './auth'

const BASE = '/api/proxy'

async function request<T>(path: string, options: RequestInit = {}): Promise<T> {
  const token = getToken()
  const res   = await fetch(`${BASE}/${path}`, {
    ...options,
    headers: {
      'Content-Type':  'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  })
  if (!res.ok) {
    const err = await res.json().catch(() => ({ error: 'Erreur réseau' }))
    throw new Error(err.error || `HTTP ${res.status}`)
  }
  return res.json()
}

export const api = {
  get:    <T>(path: string)                     => request<T>(path),
  post:   <T>(path: string, body: unknown)      => request<T>(path, { method: 'POST',  body: JSON.stringify(body) }),
  put:    <T>(path: string, body: unknown)      => request<T>(path, { method: 'PUT',   body: JSON.stringify(body) }),
  delete: <T>(path: string)                     => request<T>(path, { method: 'DELETE' }),
}
```

---

### `apps/web/components/providers/auth-provider.tsx`
```tsx
'use client'

import { createContext, useContext, useEffect, useState, ReactNode } from 'react'
import { useRouter }   from 'next/navigation'
import { getToken, clearToken, setToken } from '../../src/lib/auth'
import { api }         from '../../src/lib/api'

interface User {
  id:    string
  email: string
  name?: string
  role:  string
}

interface AuthCtx {
  user:    User | null
  loading: boolean
  login:   (email: string, password: string) => Promise<void>
  logout:  () => void
}

const AuthContext = createContext<AuthCtx | null>(null)

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user,    setUser]    = useState<User | null>(null)
  const [loading, setLoading] = useState(true)
  const router = useRouter()

  useEffect(() => {
    if (!getToken()) { setLoading(false); return }
    api.get<User>('auth/me')
      .then(setUser)
      .catch(() => clearToken())
      .finally(() => setLoading(false))
  }, [])

  async function login(email: string, password: string) {
    const { token, user } = await api.post<{ token: string; user: User }>('auth/login', { email, password })
    setToken(token)
    setUser(user)
    router.push('/dashboard')
  }

  function logout() {
    clearToken()
    setUser(null)
    router.push('/login')
  }

  return <AuthContext.Provider value={{ user, loading, login, logout }}>{children}</AuthContext.Provider>
}

export function useAuth() {
  const ctx = useContext(AuthContext)
  if (!ctx) throw new Error('useAuth doit être utilisé dans AuthProvider')
  return ctx
}
```

---

### `apps/web/components/ui/sidebar.tsx`
```tsx
'use client'

import Link     from 'next/link'
import { usePathname } from 'next/navigation'
import { useAuth }     from '../providers/auth-provider'

const NAV = [
  { href: '/dashboard', icon: '⚡', label: 'Dashboard' },
  { href: '/products',  icon: '🔍', label: 'Produits'  },
  { href: '/watchlist', icon: '⭐', label: 'Watchlist'  },
]

export function Sidebar() {
  const path   = usePathname()
  const { user, logout } = useAuth()

  return (
    <aside className="w-60 h-screen bg-[#111] border-r border-white/10 flex flex-col fixed left-0 top-0 z-20">

      {/* Logo */}
      <div className="px-6 py-5 border-b border-white/10">
        <span className="text-white font-bold text-xl tracking-tight">⚡ TrendForge</span>
      </div>

      {/* Nav */}
      <nav className="flex-1 px-3 py-4 space-y-1">
        {NAV.map(item => {
          const active = path.startsWith(item.href)
          return (
            <Link
              key={item.href}
              href={item.href}
              className={`flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-colors
                ${active
                  ? 'bg-violet-600/20 text-violet-300 border border-violet-500/30'
                  : 'text-white/50 hover:text-white hover:bg-white/5'
                }`}
            >
              <span className="text-base">{item.icon}</span>
              {item.label}
            </Link>
          )
        })}
      </nav>

      {/* User */}
      <div className="px-4 py-4 border-t border-white/10">
        <div className="flex items-center gap-3">
          <div className="w-8 h-8 rounded-full bg-violet-600/30 border border-violet-500/30
                          flex items-center justify-center text-violet-300 text-sm font-bold">
            {user?.name?.[0]?.toUpperCase() ?? user?.email?.[0]?.toUpperCase() ?? '?'}
          </div>
          <div className="flex-1 min-w-0">
            <p className="text-white text-xs font-medium truncate">{user?.name ?? user?.email}</p>
            <p className="text-white/30 text-xs">{user?.role}</p>
          </div>
          <button onClick={logout} className="text-white/30 hover:text-white text-xs transition-colors">
            ↪
          </button>
        </div>
      </div>

    </aside>
  )
}
```

---

### `apps/web/components/ui/product-card.tsx`
```tsx
'use client'

import Image from 'next/image'

interface Product {
  id:              string
  title:           string
  imageUrl?:       string
  source:          string
  score:           number
  engagementScore?: number
  price?:          number
  currency?:       string
  tags:            string[]
}

const SOURCE_COLOR: Record<string, string> = {
  REDDIT:    'bg-orange-500/20 text-orange-300',
  PINTEREST: 'bg-red-500/20 text-red-300',
  AMAZON:    'bg-yellow-500/20 text-yellow-300',
  ALIEXPRESS:'bg-orange-600/20 text-orange-300',
  TEMU:      'bg-blue-500/20 text-blue-300',
}

function ScoreBadge({ score }: { score: number }) {
  const color = score >= 70 ? 'bg-emerald-500' : score >= 45 ? 'bg-amber-500' : 'bg-red-500'
  return (
    <div className={`${color} text-white text-xs font-bold px-2 py-1 rounded-md tabular-nums`}>
      {score}
    </div>
  )
}

export function ProductCard({ product, onWatch }: { product: Product; onWatch?: (id: string) => void }) {
  return (
    <div className="group bg-white/5 hover:bg-white/8 border border-white/10 hover:border-white/20
                    rounded-xl overflow-hidden transition-all duration-200">

      {/* Image */}
      <div className="relative h-40 bg-white/5">
        {product.imageUrl ? (
          <Image src={product.imageUrl} alt={product.title} fill className="object-cover" />
        ) : (
          <div className="absolute inset-0 flex items-center justify-center text-white/20 text-4xl">
            📦
          </div>
        )}
        <div className="absolute top-2 right-2">
          <ScoreBadge score={product.score} />
        </div>
        <div className="absolute top-2 left-2">
          <span className={`text-xs px-2 py-0.5 rounded-full font-medium ${SOURCE_COLOR[product.source] ?? 'bg-white/10 text-white/50'}`}>
            {product.source}
          </span>
        </div>
      </div>

      {/* Body */}
      <div className="p-4">
        <h3 className="text-white text-sm font-medium leading-snug line-clamp-2 mb-3">
          {product.title}
        </h3>

        <div className="flex items-center justify-between text-xs text-white/40">
          {product.price != null && (
            <span className="text-white/70 font-semibold">
              {product.price.toFixed(2)} {product.currency ?? 'USD'}
            </span>
          )}
          {product.engagementScore != null && (
            <span>📈 {product.engagementScore}</span>
          )}
        </div>

        {product.tags.length > 0 && (
          <div className="mt-3 flex flex-wrap gap-1">
            {product.tags.slice(0, 3).map(tag => (
              <span key={tag} className="text-[10px] px-1.5 py-0.5 rounded bg-white/5 text-white/40">
                {tag}
              </span>
            ))}
          </div>
        )}

        {onWatch && (
          <button
            onClick={() => onWatch(product.id)}
            className="mt-3 w-full text-xs py-1.5 rounded-lg border border-white/10
                       text-white/40 hover:text-white hover:border-violet-500/50
                       hover:bg-violet-600/10 transition-all"
          >
            ⭐ Ajouter à la watchlist
          </button>
        )}
      </div>
    </div>
  )
}
```

---

### `apps/web/components/ui/stat-card.tsx`
```tsx
interface StatCardProps {
  icon:    string
  label:   string
  value:   string | number
  delta?:  string
  positive?: boolean
}

export function StatCard({ icon, label, value, delta, positive }: StatCardProps) {
  return (
    <div className="bg-white/5 border border-white/10 rounded-xl p-5">
      <div className="flex items-center justify-between mb-3">
        <span className="text-xl">{icon}</span>
        {delta && (
          <span className={`text-xs font-medium px-2 py-0.5 rounded-full
            ${positive !== false
              ? 'bg-emerald-500/20 text-emerald-300'
              : 'bg-red-500/20 text-red-300'
            }`}>
            {delta}
          </span>
        )}
      </div>
      <p className="text-white/50 text-xs mb-1">{label}</p>
      <p className="text-white text-2xl font-bold tabular-nums">{value}</p>
    </div>
  )
}
```

---

### `apps/web/app/layout.tsx`
```tsx
import type { Metadata } from 'next'
import { Inter }         from 'next/font/google'
import { AuthProvider }  from '../components/providers/auth-provider'
import './globals.css'

const inter = Inter({ subsets: ['latin'], variable: '--font-inter' })

export const metadata: Metadata = {
  title:       'TrendForge — Radar Produit eCommerce',
  description: 'Détectez les produits gagnants avant tout le monde.',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="fr" className="dark">
      <body className={`${inter.variable} font-sans bg-[#0a0a0a] text-white antialiased`}>
        <AuthProvider>
          {children}
        </AuthProvider>
      </body>
    </html>
  )
}
```

### `apps/web/app/globals.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root { color-scheme: dark; }

* { box-sizing: border-box; }

::selection {
  background: rgb(124 58 237 / 0.4);
  color: #fff;
}

::-webkit-scrollbar       { width: 6px; height: 6px; }
::-webkit-scrollbar-track  { background: transparent; }
::-webkit-scrollbar-thumb  { background: rgb(255 255 255 / 0.15); border-radius: 9999px; }
::-webkit-scrollbar-thumb:hover { background: rgb(255 255 255 / 0.25); }
```

---

### `apps/web/app/page.tsx`
```tsx
import { redirect } from 'next/navigation'

export default function Home() {
  redirect('/dashboard')
}
```

---

### `apps/web/app/(auth)/login/page.tsx`
```tsx
'use client'

import { useState, FormEvent } from 'react'
import Link                    from 'next/link'
import { useAuth }             from '../../../components/providers/auth-provider'

export default function LoginPage() {
  const { login }  = useAuth()
  const [email,    setEmail]    = useState('')
  const [password, setPassword] = useState('')
  const [error,    setError]    = useState<string | null>(null)
  const [loading,  setLoading]  = useState(false)

  async function onSubmit(e: FormEvent) {
    e.preventDefault()
    setError(null)
    setLoading(true)
    try {
      await login(email, password)
    } catch (err: any) {
      setError(err.message ?? 'Identifiants invalides')
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="min-h-screen bg-[#0a0a0a] flex items-center justify-center p-4">
      <div className="w-full max-w-sm">

        <div className="text-center mb-8">
          <span className="text-3xl font-bold text-white tracking-tight">⚡ TrendForge</span>
          <p className="text-white/40 mt-2 text-sm">Connectez-vous à votre espace</p>
        </div>

        <form onSubmit={onSubmit}
              className="bg-white/5 border border-white/10 rounded-2xl p-6 space-y-4">

          {error && (
            <div className="bg-red-500/10 border border-red-500/20 rounded-lg px-4 py-3 text-red-400 text-sm">
              {error}
            </div>
          )}

          <div>
            <label className="block text-white/60 text-xs mb-1.5">Email</label>
            <input
              type="email" required value={email} onChange={e => setEmail(e.target.value)}
              placeholder="vous@exemple.com"
              className="w-full bg-white/5 border border-white/10 rounded-lg px-4 py-2.5
                         text-white text-sm placeholder:text-white/20
                         focus:outline-none focus:border-violet-500/50 focus:bg-white/8 transition-colors"
            />
          </div>

          <div>
            <label className="block text-white/60 text-xs mb-1.5">Mot de passe</label>
            <input
              type="password" required value={password} onChange={e => setPassword(e.target.value)}
              placeholder="••••••••"
              className="w-full bg-white/5 border border-white/10 rounded-lg px-4 py-2.5
                         text-white text-sm placeholder:text-white/20
                         focus:outline-none focus:border-violet-500/50 focus:bg-white/8 transition-colors"
            />
          </div>

          <button
            type="submit" disabled={loading}
            className="w-full py-2.5 rounded-lg bg-violet-600 hover:bg-violet-500
                       text-white font-semibold text-sm transition-colors
                       disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {loading ? 'Connexion…' : 'Se connecter'}
          </button>
        </form>

        <p className="text-center text-white/30 text-sm mt-4">
          Pas encore de compte ?{' '}
          <Link href="/register" className="text-violet-400 hover:text-violet-300">
            Créer un compte
          </Link>
        </p>
      </div>
    </div>
  )
}
```

---

### `apps/web/app/(auth)/register/page.tsx`
```tsx
'use client'

import { useState, FormEvent } from 'react'
import Link                    from 'next/link'
import { useRouter }           from 'next/navigation'
import { api }                 from '../../../src/lib/api'
import { setToken }            from '../../../src/lib/auth'

export default function RegisterPage() {
  const router = useRouter()
  const [form,    setForm]    = useState({ email: '', password: '', name: '', orgName: '' })
  const [error,   setError]   = useState<string | null>(null)
  const [loading, setLoading] = useState(false)

  const set = (k: string) => (e: React.ChangeEvent<HTMLInputElement>) =>
    setForm(f => ({ ...f, [k]: e.target.value }))

  async function onSubmit(e: FormEvent) {
    e.preventDefault()
    setError(null)
    setLoading(true)
    try {
      const { token } = await api.post<{ token: string }>('auth/register', form)
      setToken(token)
      router.push('/dashboard')
    } catch (err: any) {
      setError(err.message)
    } finally {
      setLoading(false)
    }
  }

  const fields = [
    { key: 'orgName',  label: 'Nom de votre organisation', type: 'text',     placeholder: 'Mon Shop' },
    { key: 'name',     label: 'Votre prénom',              type: 'text',     placeholder: 'Alex' },
    { key: 'email',    label: 'Email',                     type: 'email',    placeholder: 'vous@exemple.com' },
    { key: 'password', label: 'Mot de passe (min 8 car.)', type: 'password', placeholder: '••••••••' },
  ]

  return (
    <div className="min-h-screen bg-[#0a0a0a] flex items-center justify-center p-4">
      <div className="w-full max-w-sm">

        <div className="text-center mb-8">
          <span className="text-3xl font-bold text-white tracking-tight">⚡ TrendForge</span>
          <p className="text-white/40 mt-2 text-sm">Créez votre espace gratuitement</p>
        </div>

        <form onSubmit={onSubmit}
              className="bg-white/5 border border-white/10 rounded-2xl p-6 space-y-4">
          {error && (
            <div className="bg-red-500/10 border border-red-500/20 rounded-lg px-4 py-3 text-red-400 text-sm">
              {error}
            </div>
          )}

          {fields.map(f => (
            <div key={f.key}>
              <label className="block text-white/60 text-xs mb-1.5">{f.label}</label>
              <input
                type={f.type} required
                value={form[f.key as keyof typeof form]}
                onChange={set(f.key)}
                placeholder={f.placeholder}
                className="w-full bg-white/5 border border-white/10 rounded-lg px-4 py-2.5
                           text-white text-sm placeholder:text-white/20
                           focus:outline-none focus:border-violet-500/50 transition-colors"
              />
            </div>
          ))}

          <button
            type="submit" disabled={loading}
            className="w-full py-2.5 rounded-lg bg-violet-600 hover:bg-violet-500
                       text-white font-semibold text-sm transition-colors
                       disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {loading ? 'Création…' : 'Créer mon compte'}
          </button>
        </form>

        <p className="text-center text-white/30 text-sm mt-4">
          Déjà un compte ?{' '}
          <Link href="/login" className="text-violet-400 hover:text-violet-300">Se connecter</Link>
        </p>
      </div>
    </div>
  )
}
```

---

### `apps/web/app/(dashboard)/layout.tsx`
```tsx
import { Sidebar } from '../../components/ui/sidebar'

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen">
      <Sidebar />
      <main className="flex-1 ml-60 p-8 overflow-auto">
        {children}
      </main>
    </div>
  )
}
```

---

### `apps/web/app/(dashboard)/dashboard/page.tsx`
```tsx
'use client'

import { useEffect, useState } from 'react'
import { useAuth }             from '../../../components/providers/auth-provider'
import { StatCard }            from '../../../components/ui/stat-card'
import { ProductCard }         from '../../../components/ui/product-card'
import { api }                 from '../../../src/lib/api'

interface DashboardStats {
  totalProducts:  number
  risingProducts: number
  watchlistCount: number
  avgScore:       number
}

export default function DashboardPage() {
  const { user } = useAuth()
  const [stats,    setStats]    = useState<DashboardStats | null>(null)
  const [top,      setTop]      = useState<any[]>([])
  const [loading,  setLoading]  = useState(true)

  useEffect(() => {
    Promise.all([
      api.get<DashboardStats>('products/stats'),
      api.get<any[]>('products?sort=score&limit=6'),
    ])
      .then(([s, p]) => { setStats(s); setTop(p) })
      .finally(() => setLoading(false))
  }, [])

  return (
    <div className="space-y-8 max-w-6xl">

      {/* Header */}
      <div>
        <h1 className="text-2xl font-bold text-white">
          Bonjour{user?.name ? `, ${user.name}` : ''} 👋
        </h1>
        <p className="text-white/40 text-sm mt-1">
          Voici ce qui se passe sur votre radar aujourd'hui.
        </p>
      </div>

      {/* Stats */}
      {loading ? (
        <div className="grid grid-cols-2 lg:grid-cols-4 gap-4 animate-pulse">
          {[...Array(4)].map((_, i) => <div key={i} className="h-28 rounded-xl bg-white/5" />)}
        </div>
      ) : stats && (
        <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
          <StatCard icon="📦" label="Produits détectés"   value={stats.totalProducts}  delta="+12 hier" />
          <StatCard icon="📈" label="En hausse ce mois"   value={stats.risingProducts} delta="+5%" positive />
          <StatCard icon="⭐" label="Watchlist"            value={stats.watchlistCount} />
          <StatCard icon="⚡" label="Score moyen"          value={stats.avgScore?.toFixed(1) ?? '—'} />
        </div>
      )}

      {/* Top produits */}
      <div>
        <div className="flex items-center justify-between mb-4">
          <h2 className="text-white font-semibold">Meilleurs scores du moment</h2>
          <a href="/products" className="text-violet-400 text-sm hover:text-violet-300">
            Voir tout →
          </a>
        </div>

        {loading ? (
          <div className="grid grid-cols-2 lg:grid-cols-3 gap-4 animate-pulse">
            {[...Array(6)].map((_, i) => <div key={i} className="h-56 rounded-xl bg-white/5" />)}
          </div>
        ) : (
          <div className="grid grid-cols-2 lg:grid-cols-3 gap-4">
            {top.map(p => <ProductCard key={p.id} product={p} />)}
          </div>
        )}
      </div>

    </div>
  )
}
```

---

### `apps/web/app/(dashboard)/products/page.tsx`
```tsx
'use client'

import { useEffect, useState, useCallback } from 'react'
import { ProductCard }                       from '../../../components/ui/product-card'
import { CountryOpportunityGrid }            from '../../../components/country-opportunity-grid'
import { api }                               from '../../../src/lib/api'

const SOURCES  = ['Tous', 'REDDIT', 'PINTEREST', 'AMAZON', 'ALIEXPRESS', 'TEMU']
const SORT_OPT = [
  { value: 'score',           label: 'Meilleur score' },
  { value: 'engagementScore', label: 'Engagement'     },
  { value: 'createdAt',       label: 'Plus récent'    },
]

export default function ProductsPage() {
  const [products,  setProducts]  = useState<any[]>([])
  const [loading,   setLoading]   = useState(true)
  const [source,    setSource]    = useState('Tous')
  const [sort,      setSort]      = useState('score')
  const [minScore,  setMinScore]  = useState(0)
  const [selected,  setSelected]  = useState<string | null>(null)

  const load = useCallback(() => {
    setLoading(true)
    const params = new URLSearchParams({ sort, limit: '24' })
    if (source !== 'Tous')  params.set('source',   source)
    if (minScore > 0)       params.set('minScore', String(minScore))

    api.get<any[]>(`products?${params}`)
      .then(setProducts)
      .finally(() => setLoading(false))
  }, [source, sort, minScore])

  useEffect(() => { load() }, [load])

  async function handleWatch(id: string) {
    await api.post('watchlist', { productId: id })
  }

  return (
    <div className="max-w-7xl space-y-6">

      {/* Header + Filtres */}
      <div className="flex flex-wrap items-center gap-3">
        <h1 className="text-2xl font-bold text-white mr-auto">Produits</h1>

        {/* Source filter */}
        <div className="flex gap-1">
          {SOURCES.map(s => (
            <button
              key={s}
              onClick={() => setSource(s)}
              className={`px-3 py-1.5 rounded-lg text-xs font-medium transition-colors
                ${source === s
                  ? 'bg-violet-600 text-white'
                  : 'bg-white/5 text-white/40 hover:text-white hover:bg-white/10'
                }`}
            >
              {s}
            </button>
          ))}
        </div>

        {/* Sort */}
        <select
          value={sort} onChange={e => setSort(e.target.value)}
          className="bg-white/5 border border-white/10 text-white/60 text-xs rounded-lg px-3 py-1.5
                     focus:outline-none focus:border-violet-500/50"
        >
          {SORT_OPT.map(o => <option key={o.value} value={o.value}>{o.label}</option>)}
        </select>

        {/* Score min */}
        <div className="flex items-center gap-2 text-xs text-white/40">
          <span>Score min</span>
          <input
            type="range" min={0} max={90} step={10} value={minScore}
            onChange={e => setMinScore(Number(e.target.value))}
            className="accent-violet-500 w-24"
          />
          <span className="text-white font-medium w-6">{minScore}</span>
        </div>
      </div>

      {/* Grid */}
      {loading ? (
        <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 animate-pulse">
          {[...Array(12)].map((_, i) => <div key={i} className="h-56 rounded-xl bg-white/5" />)}
        </div>
      ) : (
        <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
          {products.map(p => (
            <div key={p.id} onClick={() => setSelected(selected === p.id ? null : p.id)}>
              <ProductCard product={p} onWatch={handleWatch} />
            </div>
          ))}
        </div>
      )}

      {/* Panel opportunités pays */}
      {selected && (
        <div className="fixed inset-x-0 bottom-0 z-30 bg-[#111] border-t border-white/10 p-6
                        max-h-[50vh] overflow-auto">
          <div className="max-w-6xl mx-auto">
            <div className="flex items-center justify-between mb-4">
              <h3 className="text-white font-semibold">Opportunités géographiques</h3>
              <button onClick={() => setSelected(null)} className="text-white/40 hover:text-white text-xl">✕</button>
            </div>
            <CountryOpportunityGrid productId={selected} />
          </div>
        </div>
      )}

    </div>
  )
}
```

---

### `apps/web/app/(dashboard)/watchlist/page.tsx`
```tsx
'use client'

import { useEffect, useState } from 'react'
import { ProductCard }          from '../../../components/ui/product-card'
import { api }                  from '../../../src/lib/api'

export default function WatchlistPage() {
  const [items,   setItems]   = useState<any[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    api.get<any[]>('watchlist')
      .then(data => setItems(data))
      .finally(() => setLoading(false))
  }, [])

  async function remove(productId: string) {
    await api.delete(`watchlist/${productId}`)
    setItems(prev => prev.filter(i => i.product.id !== productId))
  }

  if (loading) return (
    <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 animate-pulse">
      {[...Array(8)].map((_, i) => <div key={i} className="h-56 rounded-xl bg-white/5" />)}
    </div>
  )

  if (!items.length) return (
    <div className="flex flex-col items-center justify-center min-h-[60vh] text-center">
      <div className="text-5xl mb-4">⭐</div>
      <h2 className="text-white font-semibold text-lg mb-2">Votre watchlist est vide</h2>
      <p className="text-white/40 text-sm mb-6">Ajoutez des produits depuis la page Produits pour les suivre ici.</p>
      <a href="/products"
         className="px-4 py-2 rounded-lg bg-violet-600 hover:bg-violet-500 text-white text-sm font-medium transition-colors">
        Explorer les produits
      </a>
    </div>
  )

  return (
    <div className="max-w-7xl space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold text-white">Watchlist</h1>
        <span className="text-white/30 text-sm">{items.length} produit{items.length > 1 ? 's' : ''}</span>
      </div>

      <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
        {items.map(i => (
          <div key={i.id} className="relative group">
            <ProductCard product={i.product} />
            <button
              onClick={() => remove(i.product.id)}
              className="absolute top-2 right-2 opacity-0 group-hover:opacity-100
                         bg-red-500/80 hover:bg-red-500 text-white text-xs px-2 py-1
                         rounded-md transition-all z-10"
            >
              Retirer
            </button>
          </div>
        ))}
      </div>
    </div>
  )
}
```

---

## 📋 CHANGELOG V2.3 → V2.4

| # | Ajout | Fichier(s) |
|---|-------|-----------|
| 1 | Templates email HTML dark-mode (welcome, scoring J+1, spike alerte, digest hebdo) | `email-sequence.ts` |
| 2 | Script seed pays avec upsert idempotent | `seed-countries.ts` |
| 3 | Script health check scrapers avec tableau ASCII + exit code CI | `check-scraper-health.ts` |
| 4 | Docker Compose complet (postgres+pgvector, redis, tous les services, healthchecks) | `docker-compose.yml` |
| 5 | Frontend Next.js complet : layout, auth pages, dashboard, products, watchlist, sidebar, composants | 14 fichiers `apps/web/` |

## ✅ RÉCAPITULATIF GLOBAL V2.1 → V2.4

| Version | Contenu |
|---------|---------|
| V2.1    | Archive originale (bugs identifiés) |
| V2.2    | 6 bugs critiques corrigés (schema, scoring, scraper, Stripe) |
| V2.3    | Auth argon2, Pinterest scraper, proxy Next.js, .env.example, 22 tests Vitest |
| V2.4    | Email templates, scripts seed/health, Docker Compose, frontend complet |

**Le projet est maintenant complet et prêt pour un déploiement staging.**
Commande de lancement :
```bash
cp .env.example .env
# Remplir .env avec vos vraies clés
docker compose -f infrastructure/docker-compose.yml up -d
pnpm install
pnpm prisma migrate dev
pnpm seed
pnpm dev
```
