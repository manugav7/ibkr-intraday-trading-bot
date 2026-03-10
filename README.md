# IBKR Intraday Trading Bot

Python script for intraday signal generation and automated order execution using the Interactive Brokers API (`ib_insync`).

## Overview

This project is a prototype trading automation script that retrieves market data, generates trading signals based on simple technical conditions, and executes orders through the Interactive Brokers platform.

The goal of the project was to explore broker API integration, signal generation logic, and basic risk management in a live trading environment.

## Strategy Logic

The script monitors intraday market data and looks for potential entry signals based on:

- Relative volume spikes
- Candlestick pattern detection (doji, hammer, engulfing)
- Trend filter using a daily EMA
- Time-based cooldown between trades

## Risk Management

Basic risk controls are implemented:

- Fixed dollar risk per trade
- Position sizing based on stop distance
- Simple trailing logic for profit protection
- Waiting period between trades

## Tech Stack

- Python
- `ib_insync`
- `pandas`
- Interactive Brokers API

## Notes

This project was created for educational and research purposes to experiment with trading automation, broker APIs, and signal logic.
