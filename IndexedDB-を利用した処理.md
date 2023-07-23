# 非同期処理の基本

## IndexedDBを利用する
IndexedDBとはブラウザにあらかじめ備わっているDBの一種。セッションストレージや、ローカルストレージはキーも値も文字列しか利用できないため、値にオブジェクトを保存するときは、JSON文字列にする必要がありました。

しかし、IndexedDBを利用すれば、キーに対応する値として、オブジェクトを格納することもできます。

### IndexedDBを使う手順
1. データベースオブジェクトを取得する
2. 1 のデータベースオブジェクトを通じて、データ処理を行う

さらに細かい手順が分かれていますが、これらは全て非同期処理として行う必要があります。

### async と Promise

async で定義された関数は非同期処理となり、この関数の戻り値は必ず、Promiseオブジェクトとなる。

```ts
async function 関数名(): Promise<戻り値の型> {
  const promise = new Promise<戻り値の型>(
    (resolve, reject): void => {
      // 非同期処理
      
      if(処理成功) {
        resolve(戻り値);
      } else {
        reject(new Error("エラーメッセージ"));
      }
    }
  );
  // 何らかの処理
  return promise;
}
```