# PyBybit Wiki

## Feature

PyByitは仮想通貨デリバティブ取引所BybitのAPIを簡単に扱うことができるPythonライブラリです。

PyByitには以下の機能があります。

- REST APIクライアント、自動認証
- WebSocket APIクライアント、自動認証、自動再接続、自動ハードビート
- インバース無期限、リニア(USDT)無期限、インバース先物、テストネットのAPIに対応
- **[WIP]** APIから受け取ったオーダーやポジションなどの情報を管理するデータストアクラス

## Installation

New

```shell
pip install git+https://github.com/MtkN1/pybybit.git
```

Upgrade

```shell
pip install -U git+https://github.com/MtkN1/pybybit.git
```

## Get Started

以下はプライベートAPI(ポジション情報)を取得して表示する最も簡単な例です。

```python
import pybybit
client = pybybit.API(key='YOUR_API_KEY', secret='YOUR_API_SECRET')
r = client.rest.inverse.private_position_list(symbol='BTCUSD')
print(r.json())
```

## Quickstart

基本的な使い方は、[Quickstart](https://github.com/MtkN1/pybybit/wiki/Quickstart) Wikiページへ

## Samples

PyBybitを利用したbotのサンプルコードは [Samples](https://github.com/MtkN1/pybybit/wiki/Samples) Wikiページへ