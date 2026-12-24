> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Structured Bond Pricing & Hedging (LMM / BMM)

**Assignment 5** · MATLAB · Financial Engineering course, Politecnico di Milano

Pricing and risk management for a **EUR 50M 10-year structured bond** with capped and digital coupons, plus pricing of an exotic cap under the **Bond Market Model**.

## What we covered

- **Caplet spot-volatility stripping**: a 79 × 13 surface built from market flat cap volatilities (1–20y, 13 strikes).
- **Structured bond** with embedded caplets and digitals — fair upfront of 13.18%.
- **Risk**: bucket DV01 across 60 curve instruments, coarse-grained DV01, and total vega (−EUR 142.5k per +1% vol).
- **Hedging**: delta hedge using 2y/6y/10y par swaps, vega hedge using 6y/10y ATM caps.
- **Digital risk**: a call-spread smile correction shifts the upfront by 23 bp.
- **Exotic cap on Libor differences** under the BMM: caplet-by-caplet calibration and spot-measure Monte Carlo over 16 correlated forward bonds.

## Repository structure

| Path | Content |
|---|---|
| `runAssignment5_Group5.m` | Main script |
| `bootstrap/` | Discount-curve bootstrap (depos, futures, swaps) |
| `ex_1/Point a … g/` | Vol stripping, pricing, DV01, vega, delta/vega hedging, digital risk |
| `ex_2/` | Exotic cap under the Bond Market Model |
| `REPORT_Assignment5_FE_Group5.pdf` | Report |

## How to run

Open the folder in MATLAB (R2023b or later) and run `runAssignment5_Group5.m`. The script adds the sub-folders to the path and executes each exercise in order.

## Team

Gabriele Alippi, Elisa Colombo, Simone Colombo, Giacomo Costa

Part of the **Financial Engineering** course (Prof. R. Baviera) — M.Sc. in Mathematical Engineering, Quantitative Finance, Politecnico di Milano, A.Y. 2025/26.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
