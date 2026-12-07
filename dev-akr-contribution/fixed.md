# KarigarPay — Bug Fixes & Deliverables Log

## 1. Fixed Bugs

### Fix 1: Missing `prompt_loan_amount` Key & DB Session Leaks (`backend/telegram_bot.py`)
- **Problem:** Sending a natural-language loan request without an amount (e.g., `"I need a loan"` or `"loan"`) triggered `execute_loan_action(..., amount=None)` and raised `KeyError: 'prompt_loan_amount'` because `STRINGS["en"]` and `STRINGS["hi"]` lacked that key. Additionally, several bot handlers called `get_db()` without `try ... finally: db.close()`, leaking SQLAlchemy sessions on early returns or exceptions.
- **Fix Applied:**
  - Added `"prompt_loan_amount"` to `STRINGS["en"]` (`backend/telegram_bot.py` line 74) and `STRINGS["hi"]` (`backend/telegram_bot.py` line 102).
  - Updated `execute_loan_action()` (`backend/telegram_bot.py` lines 373–428) so missing/invalid amounts reply with `prompt_loan_amount` and attach `get_loan_apply_inline(available_limit)`.
  - Wrapped DB access in `try ... finally: db.close()` with `if not db:` guards across `start`, `execute_view_all_loans`, `execute_apply_loan_portal`, `execute_suraksha_savings_portal`, `execute_loan_action`, `execute_sale_action`, `execute_balance_action`, `execute_score_action`, `inline_callback_handler`, and login handling in `handle_text_message`.
  - Rounded `weaver.wallet_balance` in `suraksha_sim_month` (`round(weaver.wallet_balance - 10.0, 2)`).

### Fix 2: Automatic Startup DB Seeding (`backend/main.py`)
- **Problem:** `models.seed_data()` was only called inside `telegram_bot.build_application()` or `POST /api/reset`, causing `404 Weaver profile not found` on fresh local runs or cloud deployments without `TELEGRAM_BOT_TOKEN`.
- **Fix Applied:**
  - Added idempotent `models.seed_data()` inside FastAPI `lifespan(app)` (`backend/main.py` line 73). *(Note: `backend/karigarpay.db` is intentionally excluded from this PR to avoid binary SQLite merge conflicts.)*

### Fix 3: Backend Request Validation (`backend/main.py`)
- **Problem:** `LoanRequest.amount` and `SaleSimulation.amount` accepted `<= 0`, `NaN`, or `Inf`, and `ClaimRequest.type` accepted any arbitrary string.
- **Fix Applied:**
  - Constrained `LoanRequest.amount` (`backend/main.py` line 130) and `SaleSimulation.amount` (`backend/main.py` line 133) with `Field(..., gt=0, allow_inf_nan=False)`.
  - Constrained `ClaimRequest.type` (`backend/main.py` line 140) to `Literal["loom", "health"]`.

### Fix 4: Standalone Prototype Escrow Split Parity (`prototype.html`)
- **Problem:** `simulateSale()` in `prototype.html` only split 15% toward active loan repayments and skipped the 5% Monsoon Reserve auto-sweep implemented in the backend and mobile app.
- **Fix Applied:**
  - Added `monsoonSavings` to `state.wallet` (`prototype.html` line 731), displayed it in the top status strip (`line 783`) and Wallet Hero card (`line 454`), and cleared it inside `resetPrototype()` (`line 1206`).
  - Updated `simulateSale()` (`prototype.html` lines 832–859) to sweep **5%** to `state.wallet.monsoonSavings`, apply up to **15%** to active loan repayment, release the remaining net share to `state.wallet.balance`, log each entry to the ledger, and display the split note.
  - Updated the loan section description (`prototype.html` line 547) to document both the 5% Monsoon Reserve sweep and 15% loan split.

---

## 2. Verification Summary

| Check | Scope | Result |
| --- | --- | --- |
| `python3 -m py_compile` | `database.py`, `models.py`, `lci_engine.py`, `main.py`, `telegram_bot.py` | Passed |
| Python AST check | `STRINGS["en"]["prompt_loan_amount"]` & `STRINGS["hi"]["prompt_loan_amount"]` formatting | Passed |
| Node `vm` check | `prototype.html` JS syntax, `simulateSale()` (₹1,000 no-loan & active-loan cases), `resetPrototype()` | Passed |
| Live FastAPI/PTB runtime | Server/bot execution locally | Not run (`fastapi`, `sqlalchemy`, `pydantic`, `python-telegram-bot`, `python-dotenv` not installed in global `python3`) |
