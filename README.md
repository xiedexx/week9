# Неделя 9 — депозит и share-токены

Сквозной проект курса Solana Builders: **Liquidity Vault** — программа на Anchor, которая принимает токены пользователей в общий «котёл» и выдаёт взамен share-токены (долю).

## В devnet

| | |
|---|---|
| Программа | [`12FLqpW7…`](https://explorer.solana.com/address/BcLsoNotWG4fGDxi9p2tPFYT7evB1FZVKjCWpTfyaBbQ?cluster=devnet) |
| Тестовый токен | [`BPtqTk1S…`](https://explorer.solana.com/address/DYhSXFzS5WXRjzWcJQzXeyfxrjK4XhLVAihPvWhHhEgA?cluster=devnet) |
| VaultState | [`8nCKizEa…`](https://explorer.solana.com/address/BsGF2P2NhWrNgHUPZcqMnv7nPAA2hjbY8DryDriFjfHx?cluster=devnet) |
| Хранилище токенов | [`GQAtqaE6…`](https://explorer.solana.com/address/7yi9DcJb9bri78PKHFNMdFM1YvgKUPCmh8LXiWPy7Dfe?cluster=devnet) |
| Share-токен | [`4VSb3FjA…`](https://explorer.solana.com/address/D9JPAnhUrWM2i8os3RsC2TaH84GTbbsvocDUq83MiE75?cluster=devnet) |
| Карточка пользователя | [`4Z9z6E1R…`](https://explorer.solana.com/address/F7XjeqBnHQS9va8S9JQP8XWjtTS1cX1omPKSFiE6Tfpz?cluster=devnet) |
| Транзакция `initialize_vault` | [tx](https://explorer.solana.com/tx/UmfbEdzgK4VLf1GFaqaySFXKUyjNSvK9a1ZKVVHZPZMbwrUdHR5XshE9cNHLDYSb7Lfekf5Vqn4MJZt2jGVKchT?cluster=devnet) |
| Транзакция `create_user_card` | [tx](https://explorer.solana.com/tx/4555TP5kK57HBWXLgorP342iSBcy8fzJopMRSBtchfuWuBTPqe3pidAzLk5UkV8wryh5m7acnCBxgcaBPsEFpp83?cluster=devnet) |
| Транзакция `deposit(100)` | [tx](https://explorer.solana.com/tx/34btymzwDzq6fffRz5THLwezYmKTwSiYauzL8eb1wsTDcH7um7LwMfoRYTShcNpy3VdyyqVD8v6kV9bRcAUQtDFe?cluster=devnet) |

## Что сделано

`deposit(amount)` — пользователь вносит токены и получает share-токены. Внутри три шага:

1. Считаем shares: первый депозит **1 : 1**, дальше `shares = amount × total_shares / total_tokens`.
2. CPI `transfer_checked`: токены пользователя → хранилище (подписывает пользователь).
3. CPI `mint_to`: vault выпускает shares на кошелёк пользователя (подписывает **PDA vault** через seeds).

Пример из методички: в vault 1 100 токенов и 1 000 shares, новичок вносит 110 → получает 100 shares. Так пришедший позже не забирает доход тех, кто был раньше (проверено unit-тестом `later_deposit_is_proportional`).

Ошибки: `ZeroAmount`, `SharesTooSmall`, `MathOverflow`; без карточки — `AccountNotInitialized`.

## Схема аккаунтов

```
                 ┌──────────────────────────────┐
  admin ───────► │ VaultState  PDA ["vault", mint] │  admin, token_mint, total_tokens, total_shares
                 └──────┬───────────────┬──────────┘
          authority     │               │   mint authority
                        ▼               ▼
   vault_token_account PDA          share_mint PDA
   ["vault_tokens", mint]           ["share_mint", mint]
   (здесь лежат токены)             (квитанции-доли, 6 знаков)

  user ───────► UserCard PDA ["user_card", vault_state, user]   deposited, shares
```

| Аккаунт | Seeds | Владелец / authority | Что хранит |
|---|---|---|---|
| `VaultState` | `["vault", token_mint]` | программа | admin, токен, адреса хранилища и share-токена, `total_tokens`, `total_shares` |
| `vault_token_account` | `["vault_tokens", token_mint]` | PDA `VaultState` | внесённые токены |
| `share_mint` | `["share_mint", token_mint]` | PDA `VaultState` | share-токен (выпускает только программа) |
| `UserCard` | `["user_card", vault_state, user]` | программа | сколько пользователь внёс и сколько у него shares |

Хранилищем и share-токеном распоряжается PDA, у которого нет приватного ключа. Поэтому ни админ, ни кто-то другой не может забрать токены или напечатать shares в обход программы. Адрес карточки вычисляется из адреса пользователя, так что её всегда можно найти без списка всех пользователей.

## Запуск

```bash
npm install
anchor build
npm test                       # 8 тестов на локальном валидаторе
anchor deploy --provider.cluster devnet
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npm run devnet
```

`npm run devnet` создаёт тестовый токен, проходит весь сценарий недели и печатает ссылки на Explorer.

Файлы ключей (`*-keypair.json`, `id.json`) в репозиторий не попадают: они в `.gitignore`.
