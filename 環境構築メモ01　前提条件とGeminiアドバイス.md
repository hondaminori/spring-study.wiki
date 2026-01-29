## 環境構築　前提条件

* VSCode + devcontainerを使う
* Javaのバージョンは17、もしくはそれ以降。  
　→　Java17でJava認定を受ける可能性があるため。
* Springのバージョンはできるだけ最新。
* ビルドツールが必要ならGradleを使う。
* DBはPostgreSQLを使う。

### Gemini アドバイス：  
  
**リポジトリの管理と切り替えについて**  
「リポジトリは別」かつ「VSCodeで切り替えたい」という点については、  
VSCodeの 「Multi-root Workspaces（マルチルートワークスペース）」 機能の利用を強くおすすめします。  
メリット: 2つのリポジトリ（Spring用とJava認定用）を1つのVSCodeウィンドウで同時に開けます。  
  
**DevContainerとの相性:**   
ディレクトリルートに .devcontainer を配置すれば、VSCode側で「このフォルダはコンテナで開く」  
といった制御が可能です。

Java認定試験用環境へのアドバイス
Java 17以降の認定試験（Goldなど）では、**「モジュールシステム」や  
「JShell」**などの理解も問われます。

**JShellの活用:**  
認定試験用の環境では、わざわざ main メソッドを書かなくてもコード断片を試せる JShell が  
コンテナ内で即座に叩けるようにしておくと、学習効率が爆上がりします。  
  
**JUnitの配置:**  
認定試験の「重箱の隅をつつくような仕様」をコードで検証する際、JUnitでアサーションを  
書いておくと、後で見返したときに「なぜこれが正しいのか」が明確な「ネタ帳（実行可能な  
仕様書）」になります。

**要件のブラッシュアップ提案**

① データベース（PostgreSQL）の接続管理  
Spring環境で PostgreSQL を使う場合、.devcontainer/docker-compose.yml を使用して  
「Javaコンテナ」と「DBコンテナ」をセットで起動する構成 にするのが一般的です。
  
提案: DBの中身を永続化するために、Dockerボリュームの設定を忘れずに追加しましょう。  
また、DBの GUI クライアント（DBeaver等）をローカルに入れるか、  
VSCode拡張機能（Database Clientなど）でコンテナ内のDBを覗けるようにしておくと  
デバッグが捗ります。  
  
② Gradleのバージョン管理  
「Springは最新」を目指す場合、Java 17/21 と Gradle のバージョン互換性に注意が必要です。  
  
提案: コンテナ内に直接 Gradle をインストールするのではなく、Gradle Wrapper (gradlew) を  
使用する運用を徹底してください。これにより、Springプロジェクト側で適切な Gradle の  
バージョンが自動で維持されます。  

③ JUnit 5 (Jupiter) の採用  
Java 17以降であれば、JUnit 4ではなく JUnit 5 一択です。  

理由: Spring Boot の最新版も JUnit 5 が標準です。認定試験の学習においても、JUnit 5 の  
@ParameterizedTest などを使うと、複数の試験パターン（境界値など）を一気に検証できるため、  
ネタ帳としての質が高まります。
