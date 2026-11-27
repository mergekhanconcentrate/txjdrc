> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# bitbankutil_rs

[![GitHub Repo stars](https://img.shields.io/github/stars/Harui-i/bitbankutil_rs?style=social)](https://github.com/Harui-i/bitbankutil_rs)
[![dependency status](https://deps.rs/repo/github/Harui-i/bitbankutil_rs/status.svg)](https://deps.rs/repo/github/Harui-i/bitbankutil_rs)
[![crates.io](https://img.shields.io/crates/v/bitbankutil_rs)](https://crates.io/crates/bitbankutil_rs)
[![docs.rs](https://img.shields.io/docsrs/bitbankutil_rs)](https://docs.rs/bitbankutil_rs)

`bitbankutil_rs` is a Rust library crate that supports multiple bitbank API operations. With `bitbankutil_rs`, you can easily do the following.

Prices, quantities, rates, and balances are handled with dedicated fixed-point integer types. See the [Numeric Types Guide](docs/numeric-types.md) for the types, precision, and migration guidance.

See the [Logging Guide](docs/logging.md) for operational log configuration and the list of events. The library does not initialize a subscriber; the caller configures the output destination, format, and filters.

## Examples

### Processing using bitbank's Private API (such as retrieving current balances)

Using `BitbankPrivateApiClient`, defined in `src/bitbank_private.rs`, you can easily run the following.

```rust
    let bitbank_key = env::var("BITBANK_API_KEY").unwrap();
    let bitbank_secret = env::var("BITBANK_API_SECRET").unwrap();

    let bb_client = BitbankPrivateApiClient::new(bitbank_key, bitbank_secret, None);
    let assets = bb_client.get_assets().await;
    println!("{:?}", assets);
```

### Processing using bitbank's Public API (such as retrieving tickers)

Using `BitbankPublicApiClient`, defined in `src/bitbank_public.rs`, you can implement it easily.

```rust
    let public_client = BitbankPublicApiClient::new();
    let res = public_client.get_tickers().await;
    tracing::debug!("{:?}", res);
```

Exchange status and trading pair settings can also be retrieved with the same client without an API key.
Migrate calls to `get_status` to `BitbankPublicApiClient`.

```rust
    let statuses = public_client.get_status().await.unwrap().statuses;
    let pairs = public_client.get_pairs().await.unwrap().pairs;
```

For processing like the above, you need to deserialize the exchange's JSON-formatted API responses so Rust can handle them, for example with `serde_json`; however, that processing is implemented in `src/bitbank_structs.rs`, so it can be used easily.

### Building asynchronous event-driven bots that respond to fills, order book updates, and other events over bitbank WebSocket

For a bot that performs trading, see [`examples/best_mm.rs`](examples/best_mm.rs).
For a program that displays order book information without trading, see [`examples/board_viewer.rs`](examples/board_viewer.rs).

`best_mm` is a sample that keeps placing limit orders at the best price. At startup, you can specify live trading or paper trading (paper).

```sh
# live trading（BITBANK_API_KEY / BITBANK_API_SECRET が必要）
cargo run --example best_mm -- --live mona_jpy 0.001 8000 0.001 0.002

# paper trading（APIキー不要。公開WebSocketのデータを使い、注文・残高はメモリ上で管理）
cargo run --example best_mm -- --paper mona_jpy 0.001 8000 0.001 0.002 0 10000 10000
```

The arguments are the pair, tick size, order update interval (milliseconds), order quantity, and maximum holding quantity.
With `--paper`, you also specify the initial balances for the target currency and JPY, and the wait time (milliseconds) for internal reconstruction.
The library's default wait time is 10 seconds. Paper runs a virtual world delayed from real time by that amount; the internal market processes by occurrence time, and information to the strategy is processed using the original receive time. Backtesting uses the same execution infrastructure.
This assumes that the necessary market information arrives within the wait time, and execution stops if data is missing or the delay upper limit is exceeded.
Order, query, and notification delays can be configured separately. This is an estimate based on a shared FIFO and does not guarantee the true queue position.
See [Fill Model and Clock](docs/paper-execution.md) and [Backtesting](docs/offline-replay.md).
By default, execution recording stores only audit information for funds and orders. For how to select full queue entries, periodic snapshots, diffs, and counters, see [Execution Recording](docs/execution-recording.md#記録量を選ぶ).

Optional observation logs are also available for deriving clock-difference intervals from order
| `GET /{pair}/candlestick/{candle-type}/{date}` | ✅ `1min`、`5min`、`15min`、`30min`、`1hour` は `YYYYMMDD`、`4hour`、`8hour`、`12hour`、`1day`、`1week`、`1month` は `YYYY` を指定 |
| `GET /{pair}/circuit_break_info` | ✅ |

### REST API ([公式仕様](https://github.com/bitbankinc/bitbank-api-docs/blob/master/rest-api_JP.md))

| エンドポイント | 実装状況 |
| --- | --- |
| `GET /user/assets` | ✅ |
| `GET /user/spot/order` | ✅ 発動時刻 `triggered_at` を取得可能 |
| `POST /user/spot/order` | ✅ 現物の指値・成行・逆指値・逆指値指値に対応。信用発注は未対応 ([#95](https://github.com/Harui-i/bitbankutil_rs/issues/95)) |
| `POST /user/spot/cancel_order` | ✅ |
| `POST /user/spot/cancel_orders` | ✅ |
| `POST /user/spot/orders_info` | ✅ |
| `GET /user/spot/active_orders` | ✅ 各注文の発動時刻 `triggered_at` を取得可能 |
| `GET /user/margin/status` | ✅ `BitbankPrivateApiClient::get_margin_status` |
| `GET /user/margin/positions` | ✅ `BitbankPrivateApiClient::get_margin_positions` |
| `GET /user/spot/trade_history` | ✅ |
| `GET /user/deposit_history` | ✅ 資産・件数・期間で絞り込み可能 |
| `GET /user/unconfirmed_deposits` | ✅ |
| `GET /user/deposit_originators` | ✅ |
| `POST /user/confirm_deposits` | ✅ 入金ごとに送付元を登録 |
| `POST /user/confirm_deposits_all` | ✅ 同一の送付元を一括登録 |
| `GET /user/withdrawal_account` | ✅ |
| `POST /user/request_withdrawal` | ✅ |
| `GET /user/withdrawal_history` | ✅ |
| `GET /spot/status` | ✅ `BitbankPublicApiClient::get_status` で API キーなしで取得可能 |
| `GET /spot/pairs` | ✅ `BitbankPublicApiClient::get_pairs` で API キーなしで取得可能 |
| `GET /user/subscribe` | ✅ `get_channel_and_token` で PubNub のチャンネル名とトークンを取得可能 |

### Public Stream API ([公式仕様](https://github.com/bitbankinc/bitbank-api-docs/blob/master/public-stream_JP.md))

| チャンネル | 実装状況 |
| --- | --- |
| `ticker_{pair}` | ✅ |
| `transactions_{pair}` | ✅ |
| `depth_diff_{pair}` | ✅ |
| `depth_whole_{pair}` | ✅ |
| `circuit_break_info_{pair}` | ✅ |

### Private Stream API ([公式仕様](https://github.com/bitbankinc/bitbank-api-docs/blob/master/private-stream_JP.md))

| 機能 | 実装状況 |
| --- | --- |
| PubNub での購読・通知受信 | ✅ `BitbankPrivateStream` |

## 使い方

プロジェクトのディレクトリで以下を実行してください。

```sh
cargo add bitbankutil_rs
```

API通信には、bitbank対応を追加した`crypto-botters`のforkである
[`crypto-botters-bitbank`](https://crates.io/crates/crypto-botters-bitbank)を使用しています。

開発・テスト手順は [開発ガイド](CONTRIBUTING.md) を参照してください。


### Private Stream の購読

`BitbankPrivateApiClient` を使って PubNub の購読を開始します。`next_event` を繰り返し呼び出すと、残高・注文・約定・入出金・信用取引の通知を `BitbankPrivateEvent` として受信できます。

```rust
use bitbankutil_rs::{
    bitbank_private::BitbankPrivateApiClient,
    bitbank_private_stream::{BitbankPrivateEvent, BitbankPrivateStream},
};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = BitbankPrivateApiClient::new(
        std::env::var("BITBANK_API_KEY")?,
        std::env::var("BITBANK_API_SECRET")?,
        None,
    );
    let mut stream = BitbankPrivateStream::connect(&client).await?;
    if let BitbankPrivateEvent::SpotOrder(orders) = stream.next_event().await? {
        // バッチ内の注文更新を処理する。
        println!("更新された注文: {} 件", orders.len());
    }
    stream.close();
    Ok(())
}
```

通信断後は直前の受信位置から再試行します。PubNub がトークンを拒否すると、bitbank から再取得して購読を再開します。通信断中に受信できなかった通知がある場合に備え、ローカルで管理する残高や注文は必要に応じて REST API で照合してください。

live trading・paper trading・backtest の戦略で Private Stream 相当の通知を共通して扱う場合は、`BitbankBotBuilder::with_user_events()`（backtest では `PaperTradingVenue::with_user_events()` / `OwnedPaperExecution::with_user_events()`）を有効にし、`BotEvent::User(UserEvent)` として受け取ります。詳細は [paper trading・backtest ガイド](docs/paper-execution.md) と [オフライン再生ガイド](docs/offline-replay.md) を参照してください。

## ライセンス

本プロジェクトはMITまたはApache-2.0のいずれかを選択して利用できます。

## 連絡先

Twitter: [@Harui_botter](https://twitter.com/Harui_botter)

## 注意

このライブラリクレートやサンプルプログラムの利用によって生じたいかなる損失についても、当プロジェクトの開発者は責任を負いかねます。自己責任でご利用ください。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
