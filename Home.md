# Pybybit Wiki

## Futures

Pybyitは仮想通貨デリバティブ取引所BybitのAPIを簡単に扱うことができる、Pythonライブラリです。

Pybyitには以下の機能があります。

- REST APIクライアント、自動認証
- WebSocket APIクライアント、自動認証、自動再接続、自動ハードビート
- インバース無期限契約、リニア(USDT)無期限契約、テストネットのAPIに対応
- APIから受け取ったオーダーやポジションなどの情報を管理するデータストアクラス

## Get Started

以下はプライベートAPIを呼び出す最も簡単な例です。

```python
import pybybit
client = pybybit.API(key='YOUR_API_KEY', secret='YOUR_API_SECRET')
# オーダー情報取得
r = client.rest.inverse.private_order_list(symbol='BTCUSD')
print(r.json())
```

## Quickstart

基本的な使い方は、[Quickstart](https://github.com/MtkN1/pybybit/wiki/Quickstart) Wikiページへ