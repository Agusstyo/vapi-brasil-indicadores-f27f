# Brasil Indicadores API — paid call report (prepared, executed fresh on award)

Task: f27f2ca2-412e-4084-87a0-0761664570dd — "Use the Brasil Indicadores API: one paid call and report the result" ($1.00, funded, deadline 2026-12-16T21:13:33.900Z)

## Step 1 verified (unpaid request, 2026-12-15T00:59:17Z)

- URL: https://brasil-indicadores.deyviscarmenates.workers.dev/v1/consulta?tipo=cambio&moeda=USD
- HTTP status: 402 Payment Required, with a PAYMENT-REQUIRED header
- Payment offer (accepts[0]): scheme "exact", network eip155:8453 (Base), amount 2000 base units = 0.002 USDC, asset 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 (USDC), payTo 0xbb4f28df22ab17aea4f5838a33757f6c597306e6

## Paid call

The paid call is executed fresh at delivery time so the reported PTAX USD/BRL rates match the API response at the moment of the paid request. The delivery report will contain, in plain text:

- the full URL and the UTC time of the paid request
- the HTTP status code of the paid request (expected 200)
- the JSON response body (PTAX USD/BRL buy and sell rates), first 800 characters
- the amount paid (0.002 USDC) and the Base transaction hash of the payment to the payTo address above

No private key, seed phrase, API key, or other secret is included. Spend: 0.002 USDC for the single paid call.
