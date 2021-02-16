# Quickstart

## APIクライアントクラスの生成

まずはpybybitの`API`クラスを生成します。そうすることで各種機能を呼び出せるようになります。

引数`key`にはAPIキー、`secret`にはAPIシークレットの文字列を渡します。

```python
import pybybit
client = pybybit.API(key='YOUR_API_KEY', secret='YOUR_API_SECRET')
```

引数`key`、`secret`が空でもAPIを利用できます。その場合はパブリックAPIが利用できますがプライベートAPIは未認証エラーになります。

```python
client = pybybit.API()
```

引数`testnet`を`True`に指定することで、Bybitのテストネット環境を利用できます。

※テストネット環境はAPIキーとシークレットが本番環境とは異なることに注意してください。

```python
client = pybybit.API(key='YOUR_TESTNET_API_KEY', secret='YOUR_TESTNET_API_SECRET', testnet=True)
```

## REST APIの呼び出し

以下のようにしてREST APIを呼び出すことが出来ます。

引数にはAPIのパラメーターを指定します。

```python
# インバース契約 オーダー情報取得
response = client.rest.inverse.private_order_list(symbol='BTCUSD')
print(response.json())
# リニア契約 オーダー情報取得
response = client.rest.linear.private_order_list(symbol='BTCUSDT')
print(response.json())
```

インバース契約のAPIは`client.rest.inverse`、リニア契約のAPIは`client.rest.linear`からというように分かれています。

全APIのリストは、メソッド名⇔エンドポイント名 対応表を記載した [Endpoints](https://github.com/MtkN1/pybybit/wiki/Endpoints) のWikiページをご覧ください。

APIのパラメーターやレスポンスについては [Bybit API Docs](https://bybit-exchange.github.io/docs/inverse) をご覧ください。

パラメーターがPythonの予約語と競合している場合は、引数にアンダーバー(`_`)を付与して指定します。(例: `from_=1234`)

### レスポンスについて

レスポンスは [requests](https://requests-docs-ja.readthedocs.io/en/latest/) のResponseクラスをインターフェースとして使用しています。

APIの結果を辞書形式で受け取る為には、`responce.json()`で取得できるだけ把握できていれば大丈夫です。詳細についてはrequestsの [ドキュメンテーション](print(response.text)) をご覧ください。

```python
data = response.json()
print(data['result'])
```

詳細はrequestsの [ドキュメンテーション](print(response.text)) をご覧ください。

## WebSocket APIの呼び出し

## データストアクラスの使い方