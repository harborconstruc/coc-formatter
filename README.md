# 【非公式】CoCシナリオコンテスト投稿用TXTフォーマッタ

「新クトゥルフ神話TRPG シナリオコンテスト 2026」向けに、原稿を1行26字で整形してTXTに書き出すツールです。KADOKAWAほか権利者とは関係ありません。

制作：築港（@Harborconstruc）／無料・非営利

## 使い方
`index.html` をブラウザで開き、タイトル・名前・概要・本文を入力します。TXT文字コードを選択して「TXTダウンロード」を押します。

- UTF-8（従来形式、BOMなし）
- Shift_JIS（Windows-31J/CP932、BOMなし、CRLF改行）

Shift_JISで元の文字を保持できない異体字・絵文字・一部記号・外字がある場合は、置換せず保存を中止して該当文字と出力位置を表示します。UTF-8に切り替えるか原稿を確認してください。両形式とも改行はCRLFです。公式掲載の参考TXT見本はCP932で正常に読めました。応募要項には文字コードの指定はありません。

## できること
- 26字折り返しと行頭・行末の禁則処理
- 本文800行・概要400字の超過表示
- 見出し（◎●○）の前後の空行を補う

## 注意
- 入力は保存されません。原稿は手元にも残してください。
- 字数の数え方と禁則処理はこのツール独自のもので、公式の判定を保証しません。
- ZIP化と図版の確認はしません。
- 募集要項: https://product.kadokawa.co.jp/cthulhu/news/entry-1647950.html

## 権利表示
本作は、「株式会社アークライト」及び「株式会社KADOKAWA」が権利を有する『クトゥルフ神話TRPG』シリーズの二次創作物です。  
Call of Cthulhu is copyright ©1981, 2015, 2019 by Chaosium Inc. ;all rights reserved. Arranged by Arclight Inc.  
Call of Cthulhu is a registered trademark of Chaosium Inc.  
PUBLISHED BY KADOKAWA CORPORATION　「クトゥルフ神話TRPG」「新クトゥルフ神話TRPG」

## ライセンス
コードはMIT License（権利表示の対象となる名称等は除く）。
