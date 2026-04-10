# Crypto Intelligence Platform — Technical Spec
## Stack: Next.js 14 + PostgreSQL + Redis

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [Tech Stack & Libraries](#2-tech-stack--libraries)
3. [Database Schema](#3-database-schema)
4. [Redis Strategy](#4-redis-strategy)
5. [API Routes](#5-api-routes)
6. [Background Workers](#6-background-workers)
7. [Hot Score Algorithm](#7-hot-score-algorithm)
8. [Frontend Pages & Components](#8-frontend-pages--components)
9. [Environment Variables](#9-environment-variables)
10. [Deploy Architecture](#10-deploy-architecture)

---

## 1. Project Structure

```
crypto-platform/
├── app/                              # Next.js App Router
│   ├── layout.tsx
│   ├── page.tsx                      # / → Hot Coins Feed
│   ├── coin/
│   │   └── [id]/
│   │       └── page.tsx              # /coin/BTC → Deep Dive
│   ├── whale/
│   │   └── page.tsx                  # /whale → Whale Tracker
│   ├── news/
│   │   └── page.tsx                  # /news → News Feed
│   └── api/
│       ├── hot-coins/
│       │   └── route.ts              # GET /api/hot-coins
│       ├── coin/
│       │   └── [id]/
│       │       └── route.ts          # GET /api/coin/:id
│       ├── stream/
│       │   └── route.ts              # GET /api/stream (SSE)
│       ├── whale/
│       │   └── route.ts              # GET /api/whale
│       ├── news/
│       │   └── route.ts              # GET /api/news
│       └── cron/
│           ├── prices/
│           │   └── route.ts          # GET /api/cron/prices (Vercel Cron)
│           └── scores/
│               └── route.ts          # GET /api/cron/scores
│
├── lib/
│   ├── db.ts                         # Drizzle client
│   ├── redis.ts                      # Upstash/ioredis client
│   ├── queue.ts                      # BullMQ setup
│   ├── hot-score.ts                  # Scoring algorithm
│   ├── binance.ts                    # Binance API helpers
│   └── utils.ts
│
├── workers/                          # Runs on Railway (NOT Vercel)
│   ├── index.ts                      # Worker entry point
│   ├── price-fetcher.ts              # Binance WebSocket
│   ├── news-scraper.ts               # RSS + HTML scraper
│   ├── whale-tracker.ts              # Hyperliquid + Etherscan
│   ├── score-calculator.ts           # Hot score job
│   └── alert-dispatcher.ts          # Telegram / email alerts
│
├── drizzle/
│   ├── schema.ts                     # All table definitions
│   ├── migrations/                   # Auto-generated migrations
│   └── seed.ts                       # Seed coin list
│
├── components/
│   ├── hot-feed/
│   │   ├── HotCoinCard.tsx
│   │   ├── HotFeedList.tsx
│   │   └── ScoreGauge.tsx
│   ├── coin/
│   │   ├── CoinChart.tsx             # TradingView widget
│   │   ├── SignalPanel.tsx
│   │   └── WhaleActivity.tsx
│   ├── whale/
│   │   └── WhaleFeed.tsx
│   └── ui/                           # shadcn/ui components
│
├── drizzle.config.ts
├── vercel.json                        # Cron job schedule
├── docker-compose.yml                 # Local dev Postgres + Redis
└── .env.local
```

---

## 2. Tech Stack & Libraries

### Installation

```bash
# Create project
npx create-next-app@latest crypto-platform --typescript --tailwind --app

cd crypto-platform

# Database — Drizzle ORM + Postgres
npm i drizzle-orm postgres
npm i -D drizzle-kit

# Redis
npm i @upstash/redis          # serverless (Vercel)
npm i ioredis bullmq          # workers (Railway)

# HTTP + scraping
npm i axios cheerio rss-parser
npm i node-cron               # local cron fallback

# Auth
npm i next-auth@beta @auth/drizzle-adapter

# UI
npx shadcn-ui@latest init
npm i lucide-react recharts date-fns

# Validation
npm i zod

# AI
npm i @anthropic-ai/sdk

# Telegram bot
npm i telegraf
```

### Library Roles

| Library | Role |
|---|---|
| `drizzle-orm` | Type-safe ORM cho PostgreSQL |
| `postgres` | Postgres driver (nhẹ hơn pg) |
| `@upstash/redis` | Redis client cho Vercel Edge |
| `ioredis` + `bullmq` | Redis client + job queue cho workers |
| `cheerio` | HTML scraping (parse DOM) |
| `rss-parser` | Parse RSS feeds từ CoinDesk, Decrypt |
| `next-auth` | Authentication (Google, email) |
| `recharts` | Charts nhẹ cho sparklines |
| `telegraf` | Telegram bot alerts |
| `@anthropic-ai/sdk` | Claude API — AI news summary |
| `zod` | Runtime validation cho API responses |

---

## 3. Database Schema

```typescript
// drizzle/schema.ts
import { pgTable, uuid, text, real, integer, boolean,
         timestamp, jsonb, index, pgEnum } from 'drizzle-orm/pg-core'

// ─── Enums ──────────────────────────────────────────────
export const tierEnum = pgEnum('tier', ['blazing', 'hot', 'warming', 'cold'])
export const signalEnum = pgEnum('signal', ['long', 'short', 'neutral'])

// ─── Coins ──────────────────────────────────────────────
export const coins = pgTable('coins', {
  id:        text('id').primaryKey(),          // 'BTC', 'ETH'
  name:      text('name').notNull(),
  symbol:    text('symbol').notNull(),
  logoUrl:   text('logo_url'),
  rank:      integer('rank'),
  isActive:  boolean('is_active').default(true),
  createdAt: timestamp('created_at').defaultNow(),
})

// ─── Price snapshots (time-series) ──────────────────────
export const prices = pgTable('prices', {
  id:        uuid('id').defaultRandom().primaryKey(),
  coinId:    text('coin_id').references(() => coins.id),
  price:     real('price').notNull(),
  volume24h: real('volume_24h'),
  change1h:  real('change_1h'),
  change4h:  real('change_4h'),
  change24h: real('change_24h'),
  marketCap: real('market_cap'),
  timestamp: timestamp('timestamp').defaultNow(),
}, (t) => ({
  coinIdxTime: index('prices_coin_time').on(t.coinId, t.timestamp),
}))

// ─── Hot Scores (time-series) ───────────────────────────
export const hotScores = pgTable('hot_scores', {
  id:              uuid('id').defaultRandom().primaryKey(),
  coinId:          text('coin_id').references(() => coins.id),
  score:           real('score').notNull(),           // 0-100
  tier:            tierEnum('tier').notNull(),
  priceMomentum:   real('price_momentum'),
  volumeSpike:     real('volume_spike'),
  socialBuzz:      real('social_buzz'),
  technicalScore:  real('technical_score'),
  onchainScore:    real('onchain_score'),
  signal:          signalEnum('signal'),
  signalStrength:  real('signal_strength'),          // 0-100
  timestamp:       timestamp('timestamp').defaultNow(),
}, (t) => ({
  coinIdxTime: index('scores_coin_time').on(t.coinId, t.timestamp),
  scoreIdx:    index('scores_score').on(t.score),
}))

// ─── News articles ───────────────────────────────────────
export const news = pgTable('news', {
  id:          uuid('id').defaultRandom().primaryKey(),
  title:       text('title').notNull(),
  url:         text('url').notNull().unique(),
  source:      text('source'),                        // 'coindesk', 'decrypt'
  summary:     text('summary'),                       // AI-generated
  sentiment:   real('sentiment'),                     // -1 to 1
  impactScore: real('impact_score'),                  // 0-100
  coins:       text('coins').array(),                 // ['BTC', 'ETH']
  publishedAt: timestamp('published_at'),
  createdAt:   timestamp('created_at').defaultNow(),
}, (t) => ({
  publishedIdx: index('news_published').on(t.publishedAt),
}))

// ─── Whale transactions ──────────────────────────────────
export const whaleTransactions = pgTable('whale_transactions', {
  id:          uuid('id').defaultRandom().primaryKey(),
  coinId:      text('coin_id').references(() => coins.id),
  type:        text('type'),                          // 'buy', 'sell', 'transfer'
  amount:      real('amount'),
  amountUsd:   real('amount_usd'),
  fromAddress: text('from_address'),
  toAddress:   text('to_address'),
  exchange:    text('exchange'),                      // 'binance', 'unknown'
  txHash:      text('tx_hash').unique(),
  source:      text('source'),                        // 'etherscan', 'hyperliquid'
  timestamp:   timestamp('timestamp').defaultNow(),
}, (t) => ({
  coinTimeIdx: index('whale_coin_time').on(t.coinId, t.timestamp),
  amountIdx:   index('whale_amount').on(t.amountUsd),
}))

// ─── Top traders (Hyperliquid) ───────────────────────────
export const topTraders = pgTable('top_traders', {
  id:          uuid('id').defaultRandom().primaryKey(),
  address:     text('address').notNull(),
  displayName: text('display_name'),
  pnl7d:       real('pnl_7d'),
  pnl30d:      real('pnl_30d'),
  winRate:     real('win_rate'),
  positions:   jsonb('positions'),                    // current open positions
  fetchedAt:   timestamp('fetched_at').defaultNow(),
})

// ─── Users ───────────────────────────────────────────────
export const users = pgTable('users', {
  id:        uuid('id').defaultRandom().primaryKey(),
  email:     text('email').unique(),
  name:      text('name'),
  image:     text('image'),
  plan:      text('plan').default('free'),            // 'free', 'premium'
  telegramId:text('telegram_id'),
  createdAt: timestamp('created_at').defaultNow(),
})

// ─── Alerts ──────────────────────────────────────────────
export const alerts = pgTable('alerts', {
  id:        uuid('id').defaultRandom().primaryKey(),
  userId:    uuid('user_id').references(() => users.id),
  coinId:    text('coin_id').references(() => coins.id),
  condition: text('condition'),                       // 'score_above', 'price_above'
  value:     real('value'),
  channel:   text('channel'),                         // 'telegram', 'email'
  isActive:  boolean('is_active').default(true),
  createdAt: timestamp('created_at').defaultNow(),
})
```

### Migration commands

```bash
# Generate migration
npx drizzle-kit generate

# Run migration
npx drizzle-kit migrate

# Push schema directly (dev only)
npx drizzle-kit push

# Open Drizzle Studio
npx drizzle-kit studio
```

### Recommended indexes (add to Postgres)

```sql
-- Partition prices table by month for performance
CREATE INDEX CONCURRENTLY prices_timestamp_brin
  ON prices USING brin(timestamp);

-- Hot scores: fast lookup for leaderboard
CREATE INDEX CONCURRENTLY scores_latest
  ON hot_scores(coin_id, timestamp DESC);

-- News full-text search
ALTER TABLE news ADD COLUMN search_vec tsvector
  GENERATED ALWAYS AS (to_tsvector('english', title || ' ' || coalesce(summary,''))) STORED;
CREATE INDEX news_search ON news USING GIN(search_vec);
```

---

## 4. Redis Strategy

```typescript
// lib/redis.ts
import { Redis } from '@upstash/redis'

export const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
})

// ─── Cache keys ──────────────────────────────────────────
export const KEYS = {
  hotCoins:       'hot:coins:list',               // TTL 60s
  coinScore:      (id: string) => `hot:score:${id}`,  // TTL 60s
  coinPrice:      (id: string) => `price:${id}`,      // TTL 30s
  whaleFeed:      'whale:feed',                   // TTL 120s
  newsFeed:       'news:feed',                    // TTL 300s
  streamCursor:   'stream:cursor',
} as const

// ─── Hot coins cache ─────────────────────────────────────
export async function getCachedHotCoins() {
  return redis.get<HotCoin[]>(KEYS.hotCoins)
}

export async function setCachedHotCoins(data: HotCoin[]) {
  await redis.set(KEYS.hotCoins, data, { ex: 60 })
}

// ─── Pub/Sub for SSE stream ──────────────────────────────
// Workers publish score updates → API route subscribes → push to clients
// Key: 'pubsub:scores' channel
```

### Redis usage map

| Key | Type | TTL | Set by | Read by |
|---|---|---|---|---|
| `hot:coins:list` | JSON | 60s | score-calculator worker | `/api/hot-coins` |
| `hot:score:{id}` | JSON | 60s | score-calculator worker | `/api/coin/:id` |
| `price:{id}` | JSON | 30s | price-fetcher worker | `/api/hot-coins` |
| `whale:feed` | JSON | 120s | whale-tracker worker | `/api/whale` |
| `news:feed` | JSON | 300s | news-scraper worker | `/api/news` |
| BullMQ queues | Stream | — | cron triggers | workers |

---

## 5. API Routes

### GET /api/hot-coins

```typescript
// app/api/hot-coins/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { redis, KEYS, getCachedHotCoins, setCachedHotCoins } from '@/lib/redis'
import { db } from '@/lib/db'
import { hotScores, coins, prices } from '@/drizzle/schema'
import { desc, gte, eq } from 'drizzle-orm'

export const runtime = 'nodejs'
export const revalidate = 0

export async function GET(req: NextRequest) {
  // 1. Try cache first
  const cached = await getCachedHotCoins()
  if (cached) {
    return NextResponse.json(cached, {
      headers: { 'X-Cache': 'HIT', 'Cache-Control': 'public, max-age=60' }
    })
  }

  // 2. Query Postgres — latest score per coin, last 1h
  const since = new Date(Date.now() - 60 * 60 * 1000)

  const rows = await db
    .select({
      coinId:         hotScores.coinId,
      coinName:       coins.name,
      symbol:         coins.symbol,
      logoUrl:        coins.logoUrl,
      score:          hotScores.score,
      tier:           hotScores.tier,
      signal:         hotScores.signal,
      signalStrength: hotScores.signalStrength,
      price:          prices.price,
      change1h:       prices.change1h,
      change24h:      prices.change24h,
      volume24h:      prices.volume24h,
      timestamp:      hotScores.timestamp,
    })
    .from(hotScores)
    .innerJoin(coins, eq(coins.id, hotScores.coinId))
    .leftJoin(prices, eq(prices.coinId, hotScores.coinId))
    .where(gte(hotScores.timestamp, since))
    .orderBy(desc(hotScores.score))
    .limit(50)

  // 3. Store in cache
  await setCachedHotCoins(rows)

  return NextResponse.json(rows, {
    headers: { 'X-Cache': 'MISS', 'Cache-Control': 'public, max-age=60' }
  })
}
```

### GET /api/stream (Server-Sent Events)

```typescript
// app/api/stream/route.ts
import { NextRequest } from 'next/server'
import { redis } from '@/lib/redis'

export const runtime = 'nodejs'

export async function GET(req: NextRequest) {
  const encoder = new TextEncoder()

  const stream = new ReadableStream({
    async start(controller) {
      // Send initial data
      const hotCoins = await redis.get('hot:coins:list')
      controller.enqueue(encoder.encode(
        `data: ${JSON.stringify({ type: 'hot_coins', data: hotCoins })}\n\n`
      ))

      // Poll Redis every 15s for updates
      const interval = setInterval(async () => {
        try {
          const scores = await redis.get('hot:coins:list')
          controller.enqueue(encoder.encode(
            `data: ${JSON.stringify({ type: 'score_update', data: scores })}\n\n`
          ))
        } catch {
          clearInterval(interval)
          controller.close()
        }
      }, 15_000)

      // Cleanup on disconnect
      req.signal.addEventListener('abort', () => {
        clearInterval(interval)
        controller.close()
      })
    }
  })

  return new Response(stream, {
    headers: {
      'Content-Type':  'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection':    'keep-alive',
    }
  })
}
```

### GET /api/coin/[id]

```typescript
// app/api/coin/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { db } from '@/lib/db'
import { hotScores, prices, news, whaleTransactions } from '@/drizzle/schema'
import { eq, desc, gte } from 'drizzle-orm'
import { redis } from '@/lib/redis'

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const coinId = params.id.toUpperCase()
  const cacheKey = `coin:detail:${coinId}`

  // Cache check
  const cached = await redis.get(cacheKey)
  if (cached) return NextResponse.json(cached)

  const since24h = new Date(Date.now() - 24 * 60 * 60 * 1000)

  const [scoreHistory, priceHistory, relatedNews, whaleActivity] =
    await Promise.all([
      // Score history last 24h
      db.select().from(hotScores)
        .where(eq(hotScores.coinId, coinId))
        .orderBy(desc(hotScores.timestamp))
        .limit(96),  // every 15m = 96 points

      // Price history last 24h
      db.select().from(prices)
        .where(eq(prices.coinId, coinId))
        .orderBy(desc(prices.timestamp))
        .limit(288),  // every 5m = 288 points

      // Related news
      db.select().from(news)
        .where(gte(news.publishedAt, since24h))
        .orderBy(desc(news.publishedAt))
        .limit(10),

      // Whale activity last 24h
      db.select().from(whaleTransactions)
        .where(eq(whaleTransactions.coinId, coinId))
        .orderBy(desc(whaleTransactions.timestamp))
        .limit(20),
    ])

  const result = { coinId, scoreHistory, priceHistory, relatedNews, whaleActivity }
  await redis.set(cacheKey, result, { ex: 60 })

  return NextResponse.json(result)
}
```

### Vercel Cron trigger

```typescript
// app/api/cron/scores/route.ts
// Triggered by Vercel Cron every 15 minutes
import { NextResponse } from 'next/server'
import { queue } from '@/lib/queue'

export async function GET(req: Request) {
  // Verify cron secret
  if (req.headers.get('Authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
    return new NextResponse('Unauthorized', { status: 401 })
  }

  // Enqueue score calculation job for all active coins
  await queue.add('calculate-scores', { timestamp: Date.now() }, {
    attempts: 3,
    backoff: { type: 'exponential', delay: 5000 }
  })

  return NextResponse.json({ queued: true })
}
```

---

## 6. Background Workers

Workers chạy riêng trên Railway — **không phải Vercel**.

```typescript
// workers/index.ts — Entry point
import { Worker } from 'bullmq'
import IORedis from 'ioredis'
import { priceWorker } from './price-fetcher'
import { scoreWorker } from './score-calculator'
import { newsWorker } from './news-scraper'
import { whaleWorker } from './whale-tracker'
import { alertWorker } from './alert-dispatcher'

const connection = new IORedis(process.env.REDIS_URL!, {
  maxRetriesPerRequest: null  // required for BullMQ
})

priceWorker(connection)
scoreWorker(connection)
newsWorker(connection)
whaleWorker(connection)
alertWorker(connection)

console.log('Workers started')
```

### Price Fetcher (Binance WebSocket)

```typescript
// workers/price-fetcher.ts
import WebSocket from 'ws'
import { db } from '@/lib/db'
import { prices } from '@/drizzle/schema'
import { redis } from '@/lib/redis'

const COINS = ['btcusdt', 'ethusdt', 'solusdt', 'bnbusdt', 'xrpusdt']

export function priceWorker() {
  const streams = COINS.map(c => `${c}@ticker`).join('/')
  const ws = new WebSocket(
    `wss://stream.binance.com:9443/stream?streams=${streams}`
  )

  const buffer: Map<string, any> = new Map()

  ws.on('message', async (raw) => {
    const msg = JSON.parse(raw.toString())
    const d = msg.data
    const coinId = d.s.replace('USDT', '')

    buffer.set(coinId, {
      coinId,
      price:     parseFloat(d.c),
      volume24h: parseFloat(d.v) * parseFloat(d.c),
      change1h:  null,   // need separate 1h kline fetch
      change24h: parseFloat(d.P),
      timestamp: new Date(),
    })
  })

  // Flush buffer to Postgres every 1 minute
  setInterval(async () => {
    if (buffer.size === 0) return
    const rows = Array.from(buffer.values())
    buffer.clear()

    await db.insert(prices).values(rows)
      .onConflictDoNothing()

    // Update Redis cache per coin
    for (const row of rows) {
      await redis.set(`price:${row.coinId}`, row, { ex: 30 })
    }
  }, 60_000)

  ws.on('error', (err) => console.error('WS error:', err))
  ws.on('close', () => setTimeout(() => priceWorker(), 5000))  // reconnect
}
```

### Score Calculator

```typescript
// workers/score-calculator.ts
import { Worker, Job } from 'bullmq'
import IORedis from 'ioredis'
import { db } from '@/lib/db'
import { coins, prices, hotScores } from '@/drizzle/schema'
import { eq, desc } from 'drizzle-orm'
import { calculateHotScore } from '@/lib/hot-score'
import { redis } from '@/lib/redis'

export function scoreWorker(connection: IORedis) {
  return new Worker('scores', async (job: Job) => {
    const allCoins = await db.select().from(coins).where(eq(coins.isActive, true))

    const scoreRows = []

    for (const coin of allCoins) {
      // Get latest price
      const [latestPrice] = await db.select().from(prices)
        .where(eq(prices.coinId, coin.id))
        .orderBy(desc(prices.timestamp))
        .limit(1)

      if (!latestPrice) continue

      // Get price 7d ago for volume avg
      const signals = await gatherSignals(coin.id, latestPrice)
      const result = calculateHotScore(signals)

      scoreRows.push({
        coinId:         coin.id,
        score:          result.score,
        tier:           result.tier,
        priceMomentum:  result.breakdown.price,
        volumeSpike:    result.breakdown.volume,
        socialBuzz:     result.breakdown.social,
        technicalScore: result.breakdown.technical,
        onchainScore:   result.breakdown.onchain,
        signal:         result.signal,
        signalStrength: result.signalStrength,
      })

      // Cache individual score
      await redis.set(`hot:score:${coin.id}`, result, { ex: 60 })
    }

    // Bulk insert scores
    if (scoreRows.length > 0) {
      await db.insert(hotScores).values(scoreRows)
    }

    // Update hot coins list cache (sorted by score)
    const sorted = scoreRows.sort((a, b) => b.score - a.score)
    await redis.set('hot:coins:list', sorted, { ex: 60 })

    console.log(`Scored ${scoreRows.length} coins`)
  }, { connection })
}
```

### News Scraper

```typescript
// workers/news-scraper.ts
import Parser from 'rss-parser'
import Anthropic from '@anthropic-ai/sdk'
import { db } from '@/lib/db'
import { news } from '@/drizzle/schema'

const parser = new Parser()
const anthropic = new Anthropic()

const FEEDS = [
  { url: 'https://www.coindesk.com/arc/outboundfeeds/rss/', source: 'coindesk' },
  { url: 'https://decrypt.co/feed',                         source: 'decrypt' },
  { url: 'https://cointelegraph.com/rss',                   source: 'cointelegraph' },
]

export async function runNewsScraper() {
  for (const feed of FEEDS) {
    const result = await parser.parseURL(feed.url)

    for (const item of result.items.slice(0, 20)) {
      if (!item.link || !item.title) continue

      // Check if already exists
      const exists = await db.query.news.findFirst({
        where: (n, { eq }) => eq(n.url, item.link!)
      })
      if (exists) continue

      // AI summary + sentiment
      const { summary, sentiment, coins, impactScore } =
        await analyzeArticle(item.title, item.contentSnippet || '')

      await db.insert(news).values({
        title:       item.title,
        url:         item.link,
        source:      feed.source,
        summary,
        sentiment,
        impactScore,
        coins,
        publishedAt: item.pubDate ? new Date(item.pubDate) : new Date(),
      }).onConflictDoNothing()
    }
  }
}

async function analyzeArticle(title: string, content: string) {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 300,
    messages: [{
      role: 'user',
      content: `Analyze this crypto news. Respond in JSON only:
{
  "summary": "2-3 sentence summary in Vietnamese",
  "sentiment": 0.7,        // -1 (very bearish) to 1 (very bullish)
  "impactScore": 65,       // 0-100 how market-moving
  "coins": ["BTC", "ETH"]  // mentioned coins, max 5
}

Title: ${title}
Content: ${content.slice(0, 500)}`
    }]
  })

  try {
    const text = response.content[0].type === 'text' ? response.content[0].text : '{}'
    return JSON.parse(text)
  } catch {
    return { summary: title, sentiment: 0, impactScore: 30, coins: [] }
  }
}
```

---

## 7. Hot Score Algorithm

```typescript
// lib/hot-score.ts

interface Signals {
  priceChange1h:  number   // %
  priceChange4h:  number   // %
  volume24h:      number   // USD
  volumeAvg7d:    number   // USD
  socialMentions: number   // 0-100 normalized
  sentimentScore: number   // 0-100 normalized
  rsi:            number   // 0-100
  macdCross:      'bullish' | 'bearish' | 'none'
  whaleActivity:  number   // 0-100 normalized
  hoursSinceSignal: number
}

interface ScoreResult {
  score:          number
  tier:           'blazing' | 'hot' | 'warming' | 'cold'
  signal:         'long' | 'short' | 'neutral'
  signalStrength: number
  breakdown: {
    price:     number
    volume:    number
    social:    number
    technical: number
    onchain:   number
  }
}

const WEIGHTS = {
  price:     0.25,
  volume:    0.25,
  social:    0.20,
  technical: 0.20,
  onchain:   0.10,
}

export function calculateHotScore(s: Signals): ScoreResult {
  // 1. Normalize each signal to 0-100
  const price     = normalizePriceChange(s.priceChange1h, s.priceChange4h)
  const volume    = normalizeVolumeSpike(s.volume24h, s.volumeAvg7d)
  const social    = s.socialMentions * 0.5 + s.sentimentScore * 0.5
  const technical = normalizeTechnical(s.rsi, s.macdCross)
  const onchain   = s.whaleActivity

  // 2. Weighted sum
  const raw =
    price     * WEIGHTS.price     +
    volume    * WEIGHTS.volume    +
    social    * WEIGHTS.social    +
    technical * WEIGHTS.technical +
    onchain   * WEIGHTS.onchain

  // 3. Time decay: e^(-0.08 * hours)
  const decay = Math.exp(-0.08 * s.hoursSinceSignal)
  const score = Math.round(Math.min(100, Math.max(0, raw * decay)))

  // 4. Tier
  const tier =
    score >= 80 ? 'blazing' :
    score >= 60 ? 'hot'     :
    score >= 40 ? 'warming' : 'cold'

  // 5. Trading signal
  const { signal, signalStrength } = deriveSignal(s)

  return {
    score,
    tier,
    signal,
    signalStrength,
    breakdown: {
      price:     Math.round(price),
      volume:    Math.round(volume),
      social:    Math.round(social),
      technical: Math.round(technical),
      onchain:   Math.round(onchain),
    }
  }
}

function normalizePriceChange(change1h: number, change4h: number): number {
  // Weight recent more: 60% 1h, 40% 4h
  const combined = change1h * 0.6 + change4h * 0.4
  // Map -10% to +10% → 0 to 100
  return Math.min(100, Math.max(0, (combined + 10) / 20 * 100))
}

function normalizeVolumeSpike(current: number, avg7d: number): number {
  if (avg7d === 0) return 50
  const ratio = current / avg7d   // 1x = normal, 3x = very high
  // Map 0.2x - 5x → 0 - 100
  return Math.min(100, Math.max(0, (ratio - 0.2) / 4.8 * 100))
}

function normalizeTechnical(rsi: number, macd: string): number {
  // RSI: oversold (bullish) = high score
  let rsiScore =
    rsi < 30 ? 80 :
    rsi < 45 ? 65 :
    rsi < 60 ? 55 :
    rsi < 70 ? 40 : 20

  const macdBonus = macd === 'bullish' ? 15 : macd === 'bearish' ? -15 : 0

  return Math.min(100, Math.max(0, rsiScore + macdBonus))
}

function deriveSignal(s: Signals): { signal: 'long' | 'short' | 'neutral', signalStrength: number } {
  let longScore  = 0
  let shortScore = 0

  if (s.priceChange1h > 2)   longScore  += 20
  if (s.priceChange1h < -2)  shortScore += 20
  if (s.rsi < 35)            longScore  += 25
  if (s.rsi > 65)            shortScore += 25
  if (s.macdCross === 'bullish') longScore  += 20
  if (s.macdCross === 'bearish') shortScore += 20
  if (s.sentimentScore > 65) longScore  += 15
  if (s.sentimentScore < 35) shortScore += 15
  if (s.whaleActivity > 60)  longScore  += 20

  if (longScore > shortScore + 20) {
    return { signal: 'long',  signalStrength: Math.min(100, longScore) }
  }
  if (shortScore > longScore + 20) {
    return { signal: 'short', signalStrength: Math.min(100, shortScore) }
  }
  return { signal: 'neutral', signalStrength: 50 }
}
```

---

## 8. Frontend Pages & Components

### Hot Feed Page

```typescript
// app/page.tsx
import { HotFeedList } from '@/components/hot-feed/HotFeedList'
import { getCachedHotCoins } from '@/lib/redis'

// Server Component — renders on server, no client JS for initial load
export default async function HomePage() {
  const hotCoins = await getCachedHotCoins() ?? []

  return (
    <main className="max-w-6xl mx-auto px-4 py-6">
      <div className="flex items-center justify-between mb-6">
        <h1 className="text-2xl font-medium">Hot Coins</h1>
        <span className="text-sm text-muted-foreground">
          Updates every 15 minutes
        </span>
      </div>
      <HotFeedList initialData={hotCoins} />
    </main>
  )
}
```

### Hot Feed List (Client — SSE)

```typescript
// components/hot-feed/HotFeedList.tsx
'use client'
import { useEffect, useState } from 'react'
import { HotCoinCard } from './HotCoinCard'

export function HotFeedList({ initialData }: { initialData: HotCoin[] }) {
  const [coins, setCoins] = useState(initialData)

  useEffect(() => {
    const es = new EventSource('/api/stream')

    es.onmessage = (e) => {
      const msg = JSON.parse(e.data)
      if (msg.type === 'score_update' && msg.data) {
        setCoins(msg.data)
      }
    }

    return () => es.close()
  }, [])

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      {coins.map(coin => (
        <HotCoinCard key={coin.coinId} coin={coin} />
      ))}
    </div>
  )
}
```

### Score Gauge Component

```typescript
// components/hot-feed/ScoreGauge.tsx
export function ScoreGauge({ score, tier }: { score: number, tier: string }) {
  const color =
    tier === 'blazing' ? 'bg-red-500'    :
    tier === 'hot'     ? 'bg-orange-400' :
    tier === 'warming' ? 'bg-yellow-400' : 'bg-gray-300'

  return (
    <div className="flex items-center gap-2">
      <div className="flex-1 h-2 bg-secondary rounded-full overflow-hidden">
        <div
          className={`h-full rounded-full transition-all duration-500 ${color}`}
          style={{ width: `${score}%` }}
        />
      </div>
      <span className="text-sm font-medium tabular-nums w-8">{score}</span>
    </div>
  )
}
```

---

## 9. Environment Variables

```bash
# .env.local

# Database
DATABASE_URL="postgresql://user:password@localhost:5432/crypto_platform"

# Redis — Upstash (Vercel) or local
UPSTASH_REDIS_REST_URL="https://xxx.upstash.io"
UPSTASH_REDIS_REST_TOKEN="xxx"
REDIS_URL="redis://localhost:6379"          # workers (Railway)

# APIs
BINANCE_API_KEY=""                          # optional, public endpoints free
BINANCE_SECRET=""
ETHERSCAN_API_KEY="xxx"                     # free tier: 5 req/s
COINGLASS_API_KEY="xxx"                     # free tier

# AI
ANTHROPIC_API_KEY="sk-ant-xxx"

# Telegram bot
TELEGRAM_BOT_TOKEN="xxx"

# Auth
NEXTAUTH_SECRET="xxx"
NEXTAUTH_URL="http://localhost:3000"
GOOGLE_CLIENT_ID="xxx"
GOOGLE_CLIENT_SECRET="xxx"

# Cron security
CRON_SECRET="xxx"                           # random string

# App
NEXT_PUBLIC_APP_URL="https://yourapp.com"
```

---

## 10. Deploy Architecture

### vercel.json (Cron Jobs)

```json
{
  "crons": [
    {
      "path": "/api/cron/prices",
      "schedule": "* * * * *"
    },
    {
      "path": "/api/cron/scores",
      "schedule": "*/15 * * * *"
    },
    {
      "path": "/api/cron/news",
      "schedule": "*/30 * * * *"
    }
  ]
}
```

> Note: Vercel Cron chỉ có trên Pro plan ($20/tháng). Free alternative: dùng Railway cron hoặc GitHub Actions schedule.

### docker-compose.yml (Local dev)

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: crypto_platform
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes

volumes:
  postgres_data:
```

### Deploy summary

| Service | Platform | Cost |
|---|---|---|
| Next.js app | Vercel | Free (Hobby) |
| PostgreSQL | Railway | ~$5/mo (starter) |
| Redis | Upstash | Free (10k req/day) |
| Workers (Node) | Railway | ~$5/mo |
| Domain | Cloudflare | ~$10/yr |
| **Total MVP** | | **~$10–15/mo** |

### Deployment steps

```bash
# 1. Push to GitHub

# 2. Connect Vercel to repo
# → Add all env vars in Vercel dashboard

# 3. Deploy Postgres on Railway
railway init
railway add postgresql
# Copy DATABASE_URL to Vercel env vars

# 4. Run migrations
npx drizzle-kit migrate

# 5. Deploy workers on Railway (separate service)
railway add
# Set REDIS_URL, DATABASE_URL, ANTHROPIC_API_KEY
# Start command: npx tsx workers/index.ts

# 6. Deploy Upstash Redis
# → upstash.com → Create database → Copy REST URL + TOKEN

# 7. Seed coin list
npx tsx drizzle/seed.ts
```

---

## Quick Start (Local Dev)

```bash
# Clone & install
git clone https://github.com/yourname/crypto-platform
cd crypto-platform
npm install

# Start Postgres + Redis
docker-compose up -d

# Setup DB
cp .env.example .env.local
# Fill in env vars
npx drizzle-kit push
npx tsx drizzle/seed.ts

# Start Next.js
npm run dev

# Start workers (separate terminal)
npx tsx workers/index.ts
```

---

> Disclaimer: Tất cả tín hiệu và dự đoán chỉ mang tính tham khảo dựa trên dữ liệu lịch sử. Không phải tư vấn đầu tư tài chính.
