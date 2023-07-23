# Pinia アクションの応用

Piniaの基本編では、アプリケーション内で用意されたデータを表示したり変更したりといった処理を行っていたが、通常こういったデータは外部ネットワークから連携されたデータをもとに操作して連携を行う。

まずは、外部データサービスの例として、ブラウザのセッションストレージを利用する。

## ローカルストレージとセッションストレージ
ブラウザにデータを格納できる仕組みとして、

- Local Storage
- Session Storage

がある。
どちらもキーを指定して、文字列を格納できる。違いはブラウザのウィンドウ(タブ)を閉じた時にデータが消去されるかどうか。セッションストレージは消去され、ローカルストレージは残る。このような仕組みのため、個人情報のようにセキュリティ上の問題があるデータは、ローカルストレージに残さないようにする。

__ローカルストレージの利用__
何かのキーデータを格納しておき、そのキーデータを元にサーバサイドのデータと紐付ける。この場合、重要なデータはサーバ側にあるので、ローカルストレージからの漏洩の心配が減る。

__セッションストレージを利用__
一方、同じキーデータでも、そのキーデータがログインを表す値であり、しかもブラウザを閉じた時は自動でログアウトさせる場合などは、セッションストレージを利用することになる。


どちらも格納できるデータはキーに紐づいた文字列だけ。そのため、複雑なデータをブラウザ内で管理するには、__"IndexedDB"__ という別の仕組みがある。

### sessionStorage

#### sessionStorageのメソッド

| メソッド | 内容 |
| -------- | ---- |
|setItem("キー文字列", "値文字列")|データをキー名で格納|
|getItem("キー文字列")|キーに該当するデータを取得|
|removeItem("キー文字列")|キーに該当するデータを削除|



### sessionStorageを利用したアクション
```ts
actions: {
    prepareMemberList(): void {
        // 空のmemberListを用意
        let memberList = new Map<number, Member>();
        // セッションストレージからデータを取得、getItem("キー文字列")
        const memberListJSONStr = sessionStorage.getItem("memberList");
        // セッションストレージのデータが空じゃないなら
        if (memberListJSONStr != undefined) {
            // JSON文字列をJSONオブジェクトに変換
            const memberListJSON = JSON.parse(memberListJSONStr);
            // JSONオブジェクトを元にmemberListを生成
            memberList = new Map<number, Member>(memberListJSON);
        }
        // ステートにmemberListを格納
        this.memberList = memberList;
    }
}
```
現段階ではストアには空のデータしかない。

#### Mapオブジェクトをセッションストレージに格納する
ここから、データを格納して、表示するところまでを行う。

> member.ts の actions にインサートメソッドを作成
```ts
insertMember(member: Member): void {
    this.memberList.set(member.id, member); // ステートの memberList に引数の会員情報を追加
    const memberListJSONStr = JSON.stringify([...this.memberList]); // ステートの memberList をJSON文字列に変換
    // セッションストレージに格納
    sessionStorage.setItem("memberList", memberListJSONStr);
}
```

> Dev Tools でセッションストレージを確認

セッションストレージの削除はchromeのブラウザのウィンドウやタブを閉じれば削除されます。

![Dev Tools でセッションストレージを確認](https://github.com/TTinoueTT/vue3_try_front/raw/main-front/src/assets/img/session_storage_1.mov?raw=true)