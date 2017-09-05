## 前提条件
* LINEアプリ。機能的には参照系のみでバックエンドのシステムと連携する
  * LINEでログインしてからバックエンドにログインさせてアカウントをひもづける？
  * バックエンドはOAuthでrest？
* テーブルは少ないがログみたいなレコードをたくさん持つDBっぽい？NoSQLにした方がいいかも？
* 開発はSpringBoot
  * springからさらに設定を省略（アノテーションで自動解釈）して書ける
  * 組込tomcatで起動可能
* 環境はAWS？

## 検討事項
### １．SpirinBootでrestAPI構築する際の環境構成要素は？
* ミドル
  * Apache＋TomcatにSpringBootで作成したwarを設置するのが一般的？
  * Nginx＋jar(組み込みTomcat)で動かすパターンではあまり本番運用されてなさそう？
    * tomcatの設定をアプリ内のファイルに記述できるので環境ごとのファイルを用意しておけば環境依存問題が減りそうな気がする
    * APIのバージョン管理も楽になりそうな？
    * 逆に本番情報がGitLab上で見えてしまうのが問題かも
      * その辺りのポリシー次第？
  * OpenJDKとOracleJDK
    * Oracleの方が良いというかOpenJDKは訳わからない嵌り方するという噂がある、というか前のチームメンバーが力説していた
* スケール
  * APはセッション使わないのでELB配下にインスタンス並べるだけでスケールするはず
  * DBはデータ要件見えてから考える
  * 他に気にするところは？
* CI/CD
  * よく使われるもの
    * 解析: FindBugs and/or PMD
    * 規約チェック: Checkstyle
    * メトリクス: [SourceMonitor](http://srz-zumix.blogspot.jp/2013/07/jenkins-sourcemonitor-plugin.html) or [SonarQube](http://qiita.com/yo1000/items/0af36c8bc5e944c1e42a)  
    あたり？
  * docker
    * 「タグ作成をトリガにjenkinsでイメージを自動作成」「作成したイメージをdocker registryにpush」というメモが
      * jenkinsのタスクで、Dockerfileからビルドして起動、ソースコードpullしてmavenでビルドして、その状態のイメージをpushという流れ？
    * 「リリースはdocker registryから環境にイメージ配ってdocker run」というメモが
      * dockerで本番？稼動するのでAWSならECS使うべき？
        * EC2にdockerでwordpress起動させてたらいつのまにか落ちてることがあったが、ECSはその辺をフォローしてくれる？
    * dockerコンテナは web+AP+db の組み合わせをcomposeで作る？

### ２．SpiringBootでrestAPI実装する際のツール構成要素は？
* ビルドツール： Maven or Gradle。ほんの触りだけ見た感じだとGradleの方が取っ付きやすそうな気がしたけど、Mavenの方がシェアが多い？
  * 計画資料にmaven3とメモが
* Rest対応： @RestControllerを使って、@RequestMapping(value="/hey", method=RequestMethod.POST) とかやればルーティングされる。リクエスト値：@RequestParam もしくは Map型、リクエストヘッダ：@RequestHeader、リクエストボディ：@RequestBodyは引数で受け取る。
* DBアクセス： InsertとSelectメインでJOINもなさそうなのでORMのJPA(実装はHibernate)でいいのでは？Doma(select系はSQL必要)というのもある
  * ORMに慣れてない人ならMybatisあたりでSQLベースで取得する
* バリデーション： Bean Validation(実装はHibernate Validator)、Spring Validation。[使い分けの例](http://terasolunaorg.github.io/guideline/5.3.0.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/Validation.html)
* ログ： SLF4J（実装はLogback）
* 認証・認可：Spring-Securityとか、Spring Security OAuthとか？
  * [SpringBootとSpring Security OAuth2で自作OAuthサーバと認証する](http://qiita.com/AkihiroTakamura/items/d430d2b7e19777e996be)
* ビュー： 不要。使うならThymeleaf

### 参考メモ
* [Apacheとnginxどちらを採用すべきかメリット・デメリット比較](http://qiita.com/pink/items/7709218310b5cf11eabe)
* ★[Spring Boot 使い方メモ](http://qiita.com/opengl-8080/items/05d9490d6f0544e2351a)
* ★[SpringBootとSpring Security OAuth2で自作OAuthサーバと認証する](http://qiita.com/AkihiroTakamura/items/d430d2b7e19777e996be)
* [TERASOLUNA Server Framework for Java (5.x) Development Guideline](http://terasolunaorg.github.io/guideline/5.3.0.RELEASE/ja/)