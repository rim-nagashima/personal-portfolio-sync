# PersonalPortfolioSync

A private, single-user utility built on the **cTrader Open API** to synchronize personal trading account metrics, monitor portfolio risk, and execute automated trading orders on my own accounts.

> **Disclaimer:** This project is developed and operated strictly for personal use by the repository owner. It is not a commercial service, multi-user SaaS, copy-trading platform, or signal distribution provider.

## Overview

This application connects to cTrader trading servers via the Spotware Open API (Protobuf / TLS) to automate personal portfolio tracking and algorithmic order execution.

### Key Features
- **Account & Portfolio Synchronization:** Fetches account balances, equity, margin metrics, open positions, and historical deal data for local storage and risk analysis.
- **Automated Order Execution:** Submits and manages market/limit orders and position modifications based on personal quantitative models.
- **Risk Management:** Monitors drawdown, exposure, and position sizing in real time across personal accounts.

## Architecture & Tech Stack

- **Language:** Python 3.11+
- **API Protocol:** cTrader Open API (`ctrader-open-api`, Protocol Buffers over TCP/TLS)
- **Data Processing:** Local storage and analytics pipeline (Polars / SQLite)
- **Authentication:** OAuth 2.0 (Single-account personal authorization; credentials stored locally via environment variables)

## Setup & Configuration

1. Clone the repository:
```bash
git clone https://github.com/rim-nagashima/personal-portfolio-sync.git

cd personal-portfolio-sync
```
2. Install dependencies and configure local credentials:
```bash
pip install -r requirements.txt

cp .env.example .env
```
