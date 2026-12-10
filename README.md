# How to Check GitHub Sponsors Payments (and Catch the Fee-Swap Bug)

> A step-by-step guide to auditing your GitHub Sponsors payouts, with a free tool to detect the December 2026 fee-swap bug.

## 📋 Step-by-step: Check your GitHub Sponsors payments

### Step 1: Export your transactions

1. Go to [GitHub Sponsors](https://github.com/sponsors)
2. Click **Your activity**
3. Click **Export** (CSV)

### Step 2: Audit with sponsor-guard

```bash
git clone https://github.com/ricky8848/sponsor-guard.git
cd sponsor-guard
node bin/sponsor-guard.js your-transactions.csv
```

### Step 3: Look for these red flags

| Code | What it means |
|---|---|
| FEE_SWAP | Donation settled as only the fee (the Dec-2026 bug) |
| ZERO_PAYOUT | No payout recorded |
| MISSING_PAYOUT | Payout missing from export |
| FEE_OVERRUN | Fees exceed expected rate |

### Step 4: If affected

1. Note the affected line numbers
2. Open a [GitHub Support ticket](https://support.github.com)
3. Cross-check against your bank statements
4. Do NOT accept payouts as final until reconciled

## ⚠️ The December 2026 Bug

GitHub Sponsors had been paying out only ~6% of one-time donations for 2+ years, silently booking the donation as "processing fees." One project lost $5,400+.

## 🔗 Tools & Resources

- [sponsor-guard](https://github.com/ricky8848/sponsor-guard) — Free audit tool
- [Fee-bug tracker](https://github.com/ricky8848/github-sponsors-fee-bug)
- [Awesome GitHub Sponsors](https://github.com/ricky8848/awesome-github-sponsors)

## License

MIT © ricky8848

---

**Keywords**: how to check github sponsors payments, github sponsors payout, github sponsors bug, github sponsors fee, audit github sponsors, github sponsors money


## 💝 支持这个项目 (Support This Project)

如果这个项目帮到了你，欢迎扫码支持开发者：

**支付宝 (Alipay):**
![支付宝收款码](payment-qrcodes/alipay.png)

**微信支付 (WeChat Pay):**
![微信收款码](payment-qrcodes/wechat.png)

*0% 平台手续费 - 直接支持开源开发者*
