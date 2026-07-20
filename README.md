# Matthius Douglas — Coding Portfolio

Founder & CEO, Titan Markets LLC | Chicago, IL

A record of the technical projects built for Titan Markets LLC, spanning trading systems, internal platforms, and firm-facing web presence.


1. Titan Markets LLC — Firm Website

Stack: Custom HTML/CSS/JavaScript (migrated from Squarespace) · Vercel


Silver/dark theme with a Spartan warrior logo and a custom crosshair cursor
Seven original market analysis articles integrated as content
Deployed as Vercel project titan-markets-llc
Best fit for hosting: Vercel (already in use) or Netlify — both give free static hosting with a custom domain and instant redeploys from a GitHub repo.



2. Liquidity Profile Scanner (SLPS Core Engine)

Stack: HTML/JS · TradingView Charting Library (live chart integration)


Interactive dashboard visualizing order blocks, Fair Value Gaps (FVGs), breaker blocks, and TFBS signal overlays
Core engine of the broader Session-Based Liquidity Profiling System (SLPS)
Best fit for hosting: Vercel or Render (for anything with a backend component) — GitHub for version control regardless of where it's deployed.



3. SLPS — Session-Based Liquidity Profiling System (Full Platform)

Stack: Multi-phase build, specified across 49 tickets in Notion · targeting Oct 1, 2026 go-live


7-phase affiliate commission management platform
Includes the Liquidity Profile Scanner as its analytical core
Best fit for hosting: Render or Vercel for the app; Supabase for the database layer (already your pattern in project #5 below); GitHub as the source of truth.



4. Affiliate UTM Compliance Monitoring Dashboard

Stack: Web dashboard (HTML/JS)


Tracks and audits affiliate UTM parameters for compliance monitoring across marketing campaigns
Best fit for hosting: Vercel or Netlify for a lightweight static/serverless dashboard.



5. Custom AI Integration System — Employee & Client Portals

Stack: Deployed to Render · Supabase (database) · Clerk (authentication)


Two-portal architecture: an internal Employee Portal and an external-facing Client Portal
Full auth and data layer already production-configured
Best fit for hosting: Render (already in use) — good choice for anything with persistent backend processes; Supabase remains your database/auth-adjacent layer.



6. Promotional Video Content Pipeline

Stack: HTML reel generator + Python (MoviePy) for MP4 rendering


Programmatic video rendering pipeline for firm promotional/social content
Best fit for hosting: This one doesn't need web hosting — GitHub for the code, and the rendered MP4s can live in Google Drive, YouTube (unlisted), or Vercel's static file hosting if you want shareable links.



7. TFBS Backtest Engine

Stack: Python/Excel-based backtesting


Comprehensive backtest of the Titan Formation Breakout System across 7 instruments and 4 timeframes (May 2020–May 2026)
Output delivered as both a PDF report and an Excel workbook
Best fit for hosting: GitHub for the backtest scripts/notebooks; the workbook and PDF are better suited to Notion or Google Drive than a live web host.
